# GCP Set-up Guide

Step-by-step provisioning for the ooyok API on GCP. Architecture and reasoning: [architecture-infra-guide.md](architecture-infra-guide.md).

- **Region:** `asia-east1` (Taiwan). Every regional resource uses the same region; change it via the Terraform `region` variable, never in code.
- **Projects:** `ooyok-staging` now, `ooyok-prod` **at launch**. Project IDs are globally unique, so replace `<staging-project-id>` / `<prod-project-id>` with the real IDs.
- **Repo:** `ooyok/ooyok-api` on GitHub.

> Sections 0–5 are one-time manual bootstrap (things that must exist before Terraform can run). Everything after is Terraform or CI.

## Contents
0. [Prerequisites](#0-prerequisites)
1. [Create the project](#1-create-the-project)
2. [Billing budget](#2-billing-budget)
3. [Enable APIs](#3-enable-apis)
4. [Terraform state bucket](#4-terraform-state-bucket)
5. [GitHub Actions access (Workload Identity Federation)](#5-github-actions-access-workload-identity-federation)
6. [Firebase Authentication](#6-firebase-authentication)
7. [Provision with Terraform](#7-provision-with-terraform)
8. [First deploy](#8-first-deploy)
9. [Connect the front end](#9-connect-the-front-end)
10. [Launch settings (pre-launch → public release)](#launch-settings-pre-launch--public-release)
11. [Day-2 operations](#11-day-2-operations)

---

## 0. Prerequisites

Install locally: `gcloud` CLI and Docker now; Terraform ≥ 1.9 before section 7; the Firebase CLI before section 6 (M1).

Use a dedicated gcloud configuration so ooyok commands never run against another project on the same machine. Creating a configuration also makes it the active one:

```bash
gcloud config configurations create ooyok
gcloud auth login <your-google-account>        # skip if `gcloud auth list` already shows it
gcloud config set account <your-google-account>
# Switch later with: gcloud config configurations activate ooyok   (or `default` for other work)
```

Set these variables in the terminal you run the commands from. They last only for that terminal session, so set them again in a new one:

```bash
PROJECT_ID=<staging-project-id>
BILLING_ACCOUNT_ID=<billing-account-id>        # gcloud billing accounts list
REGION=asia-east1
GITHUB_REPO=ooyok/ooyok-api
```

Every command below also passes `--project` explicitly. Terraform's credentials (`gcloud auth application-default login`) are set up in section 7.

## 1. Create the project

```bash
gcloud projects create "$PROJECT_ID" --name="ooyok staging"

gcloud billing projects link "$PROJECT_ID" --billing-account="$BILLING_ACCOUNT_ID"

# Uses the existing local Application Default Credentials (ADC), to update the quota_project_id field in the local ADC JSON file.
# Specifies which Google Cloud project accounts for applicable API quota consumption and billing.
gcloud auth application-default set-quota-project "$PROJECT_ID"

gcloud config set project "$PROJECT_ID"
```

If the ID is taken, `projects create` fails: pick another ID, set `PROJECT_ID` again, and rerun. A project ID can never be changed or reused after deletion; the display name can.

Repeat for `<prod-project-id>` **only at launch**.

## 2. Billing budget

Create the budget in the console: **Billing → Budgets & alerts → Create budget**.

- **Name:** `ooyok monthly`
- **Scope → Projects:** the ooyok project(s) only. If the billing account also pays for other projects, an unscoped budget would count their spending too.
- **Amount:** 100 USD per month (or the equivalent in the billing account's currency)
- **Alert thresholds:** 50%, 90%, 100% of actual spend, emailed to billing admins

A budget only alerts; it does not stop spending. Add the prod project to the same budget at launch.

## 3. Enable APIs

Enable only what the bootstrap itself needs. Terraform enables each service's API in the step that first uses it (Cloud Run and Artifact Registry in M0, Cloud SQL, Pub/Sub, and the rest in M1), so the list of enabled APIs stays in code.

- serviceusage: The API for turning other APIs on and off
- cloudresourcemanager: Reads and changes projects and their IAM policies
- storage: cloud storage (e.g., for terraform state ucket)
- iam: auth
- sts: 
  - Security Token Service
  - exchanges an outside token for a Google one
  - When GitHub Actions signs in, STS swaps GitHub's OIDC token for a temporary Google token
- iamcredentials
  - Issues short-lived credentials for a service account
  - the temporary token is used to act as github-deployer

```bash
gcloud services enable \
  serviceusage.googleapis.com \
  cloudresourcemanager.googleapis.com \
  storage.googleapis.com \
  iam.googleapis.com \
  iamcredentials.googleapis.com \
  sts.googleapis.com \
  --project="$PROJECT_ID"
```

Don't enable `compute.googleapis.com` by hand: it creates the default Compute Engine service account with the broad Editor role. Terraform enables it in M1 for the Redis VM, with that default account's roles removed.

## 4. Terraform state bucket

One bucket per project. Versioning keeps old state versions so a bad apply can be recovered; public access prevention blocks any public sharing, because state can contain secrets.

- `gs://$PROJECT_ID-tfstate`: bucket name
- `--uniform-bucket-level-access`: Using IAM instead of legacy ACL
  - IAM offers role based authentication and authorization
    1. Grant bucket access to a specific role
    2. Assign the role to one or more principals
```bash
# Create an bucket for storing teraform state
gcloud storage buckets create "gs://$PROJECT_ID-tfstate" \
  --project="$PROJECT_ID" --location="$REGION" \
  --uniform-bucket-level-access --public-access-prevention
# Keeps older versions when the teragform state file is replaced or deleted -> setting: Object versioning On
gcloud storage buckets update "gs://$PROJECT_ID-tfstate" --versioning
```

Section 7 references it in `infra/terraform/envs/staging/backend.tf`:

```hcl
terraform {
  backend "gcs" {
    bucket = "<staging-project-id>-tfstate"
    prefix = "ooyok-api"
  }
}
```

## 5. GitHub Actions access (Workload Identity Federation)

No service-account JSON keys. A GitHub workflow gets a signed OIDC token from GitHub; GCP checks the token's claims against the provider's condition and exchanges it for short-lived credentials of the deployer service account.

The condition matches the repository by its **numeric ID**, not its name: if the `ooyok` org or repo were ever renamed or deleted, someone else could create a repo with the same name, but never one with the same ID. It also allows only the `main` branch, so only the deploy workflow on `main` can get credentials.

- pass json object from github api to jq command
  - `.id`: current object and then id field
- workload identity pool
  - The container contains external identities i.e., my github repo
  ```
    repository: ooyok/ooyok-api
    repository_id: 123456789
    branch: main
  ```


```bash
PROJECT_NUMBER=$(gcloud projects describe "$PROJECT_ID" --format='value(projectNumber)')
GITHUB_REPO_ID=$(curl -s "https://api.github.com/repos/$GITHUB_REPO" | jq -r .id)
echo "$PROJECT_NUMBER $GITHUB_REPO_ID"          # both must be numbers before continuing

# Deployer service account (no roles yet; see below)
gcloud iam service-accounts create github-deployer \
  --display-name="GitHub Actions deployer" --project="$PROJECT_ID"

# Pool + provider, restricted to this repo's main branch
gcloud iam workload-identity-pools create github \
  --location=global --display-name="GitHub Actions" --project="$PROJECT_ID"

# Trust OIDC tokens issued by GitHub Actions, but only accept tokens from this specific repository and its main branch.
gcloud iam workload-identity-pools providers create-oidc github-oidc \
  --location=global --workload-identity-pool=github --project="$PROJECT_ID" \
  --issuer-uri="https://token.actions.githubusercontent.com" \
  --attribute-mapping="google.subject=assertion.sub,attribute.repository=assertion.repository,attribute.repository_id=assertion.repository_id,attribute.ref=assertion.ref" \
  --attribute-condition="assertion.repository_id=='$GITHUB_REPO_ID' && assertion.ref=='refs/heads/main'"

# Let workflows from this repo act as the deployer
gcloud iam service-accounts add-iam-policy-binding \
  "github-deployer@$PROJECT_ID.iam.gserviceaccount.com" \
  --role=roles/iam.workloadIdentityUser \
  --member="principalSet://iam.googleapis.com/projects/$PROJECT_NUMBER/locations/global/workloadIdentityPools/github/attribute.repository_id/$GITHUB_REPO_ID" \
  --project="$PROJECT_ID"

# The deploy workflow (section 8) needs these two values
echo "provider: projects/$PROJECT_NUMBER/locations/global/workloadIdentityPools/github/providers/github-oidc"
echo "service account: github-deployer@$PROJECT_ID.iam.gserviceaccount.com"
```

The deployer gets its roles in Terraform (section 7), not here, so they are in code from the start: `roles/run.admin`, `roles/artifactregistry.writer` on the `ooyok` repository, `roles/iam.serviceAccountUser` on the runtime service account only (which Terraform creates), and later `roles/cloudsql.client` for the migration job (M1).

For prod, also require a GitHub Environment approval on `promote.yml`.

## 6. Firebase Authentication

> **Deferred to M1**, when authentication lands. The M0 walking skeleton (`/health`) has no auth.

1. Firebase console → **Add project** → select the existing `<staging-project-id>` (Firebase attaches to the GCP project).
2. **Authentication → Sign-in method:** enable **Email/Password** and **Google**.
3. **Authentication → Settings → Authorized domains:** add the staging front-end domain (later the prod domain).
4. Register a **Web app** to get the front-end config (`apiKey`, `authDomain`, `projectId`). These values are public by design.
5. The API needs only the project ID (`FIREBASE_PROJECT_ID`). On Cloud Run, firebase-admin authenticates with the runtime service account; no key file.

## 7. Provision with Terraform

```bash
cd infra/terraform/envs/staging
terraform init
terraform plan -out=tfplan
terraform apply tfplan
```

Terraform manages:

| Module | Resources |
|---|---|
| `network` | VPC `ooyok`, subnet in `asia-east1`, firewall: 6379 from the Cloud Run subnet → Redis VM only |
| `artifact_registry` | Docker repo `ooyok` (cleanup policy: keep last 20 images) |
| `cloud_sql` | Postgres 17, `db-f1-micro`, database `ooyok`, IAM database auth, backups on, deletion protection on |
| `redis_vm` | COS VM (`e2-micro`), no external IP, cloud-init running pinned `redis:<ver>-alpine`, `requirepass` from Secret Manager |
| `secrets` | `database-url`, `redis-url`, `redis-password` (values set out of band, never in tfvars) |
| `service_accounts` | `api-runtime`, `worker-runtime`, `pubsub-pusher`, `scheduler-invoker`; least-privilege bindings |
| `cloud_run_service` | `api` and `worker`, Direct VPC egress, Cloud SQL connection, secrets as env vars, `--cpu-boost` |
| `cloud_run_job` | `migrate` (Alembic), `outbox-relay` |
| `pubsub` | topic `domain-events`, push subscription → worker (OIDC), dead-letter topic after 5 attempts |
| `scheduler` | `outbox-relay` every minute, `idempotency-cleanup` daily |
| `monitoring` | uptime check, alert policies, dashboard |
| `load_balancer` | **only when `enable_lb = true`**: global external Application LB, serverless NEG, Google-managed certificate, Cloud Armor policy when `enable_cloud_armor = true` |

Set secret values once (example):

```bash
printf '%s' "<value>" | gcloud secrets versions add redis-password --data-file=-
```

## 8. First deploy

Pushing to `main` runs `deploy.yml`:

1. Build the image (tag = git SHA), push to `asia-east1-docker.pkg.dev/<project>/ooyok/api:<sha>`.
2. `gcloud run jobs execute migrate --wait`.
3. Deploy the `api` revision with `--no-traffic --tag=candidate`.
4. Smoke-test the candidate URL.
5. `gcloud run services update-traffic api --to-latest`.

Verify:

```bash
curl https://<api-service-url>/health
```

## 9. Connect the front end

The front end only knows **`NEXT_PUBLIC_API_BASE_URL`**. Pre-launch it points at the Cloud Run URL (or domain mapping). At launch you change this one value; no code changes.

API side, set `CORS_ALLOWED_ORIGINS` to the front-end origin(s).

---

## Launch settings (pre-launch → public release)

Everything that changes when you open to the public, in one place. Most items are Terraform variables in `infra/terraform/envs/<env>/terraform.tfvars`.

### Ingress options pre-launch (pick one)

| Option | Cost | Notes |
|---|---|---|
| Default `https://api-xxxx.a.run.app` | $0 | Simplest; no custom domain |
| Cloud Run **domain mapping** (`api-staging.<domain>` → Cloud Run) | $0 | Preview feature, not recommended by Google for production traffic. **Verify `asia-east1` is a supported region** before relying on it. The CNAME in the Cloudflare zone is **DNS-only (grey cloud)**, like every API record |
| Firebase Hosting rewrite → Cloud Run | ~$0 | Custom domain + CDN; fallback if domain mapping isn't available in the region |

### Settings table

| Setting | Where | Pre-launch | At launch | Why |
|---|---|---|---|---|
| Prod project exists | manual sections 1–6 + `envs/prod` | not created | created | biggest cost saver |
| `enable_lb` | `envs/prod/terraform.tfvars` | `false` | `true` | creates global external Application LB + serverless NEG + managed cert (~$18/mo) |
| `api_domain` | tfvars | `""` | `api.<domain>` | LB certificate + host |
| `cloud_run_ingress` | tfvars | `all` | `internal-and-cloud-load-balancing` | block direct `*.run.app` access so all traffic passes the LB + Cloud Armor |
| `api_min_instances` | tfvars | `0` | `1` | removes cold starts for real users |
| `api_max_instances` | tfvars | `3` | sized so `max × pool_size < DB max_connections` | protects the DB |
| `cloud_sql_tier` | tfvars | `db-f1-micro` | `db-g1-small` or a dedicated-core tier | shared-core has no SLA |
| `cloud_sql_availability_type` | tfvars | `ZONAL` | `ZONAL` (→ `REGIONAL` when justified; ~2× DB cost) | HA failover |
| `cloud_sql_pitr_enabled` | tfvars | `false` (staging) | `true` | point-in-time recovery |
| `cloud_sql_deletion_protection` | tfvars | `true` | `true` | — |
| `redis_machine_type` | tfvars | `e2-micro` | `e2-small` | headroom for cache + rate limiting |
| `enable_uptime_alerts` | tfvars | `false` | `true` | avoid alert noise before launch |
| DNS for `api.<domain>` | Cloudflare dashboard (the domain's zone) | absent, or DNS-only CNAME for domain mapping | **DNS-only (grey)** A record → LB IP. Never proxied | the API is not behind Cloudflare; the Google-managed certificate validates and renews against the LB IP |
| `enable_cloud_armor` | tfvars | `false` | `true` | attaches the Cloud Armor security policy to the LB backend service |
| `cloud_armor_rate_limit` | tfvars | — | e.g. 100 req/min per IP on `/v1/*`; ban 10 min on repeated abuse | per-IP abuse protection |
| `cloud_armor_waf_preview` | tfvars | — | `true` for the first days, then `false` | preconfigured OWASP rules (sqli, xss, lfi, rce) log-only first, then enforce, to avoid blocking real users |
| `NEXT_PUBLIC_API_BASE_URL` | front-end env | Cloud Run URL | `https://api.<domain>` | single switch on the client |
| `CORS_ALLOWED_ORIGINS` | API env / tfvars | staging front-end origin | prod front-end origin(s) | — |
| `DOCS_ENABLED` | API env | `true` | `false` | hide `/docs` in prod |
| Firebase authorized domains | Firebase console | staging domain | + prod domain | login redirects |
| GitHub Environment `prod` | GitHub repo settings | — | required reviewer on `promote.yml` | gated prod deploys |
| Budget | Billing | $100 | revisit with real traffic | — |

### Launch-day order
1. Create the prod project (sections 1–6).
2. `terraform apply` in `envs/prod` with `enable_lb = false`, `cloud_run_ingress = all`.
3. Promote the current staging image to prod; smoke-test the `*.run.app` URL.
4. Set `enable_lb = true`, `api_domain`, `enable_cloud_armor = true`, `cloud_armor_waf_preview = true`; apply.
5. Cloudflare: add an A record `api.<domain>` → LB IP, **DNS-only (grey)**.
6. Wait for the Google-managed certificate to become ACTIVE (can take up to ~1 h after DNS resolves to the LB IP).
7. Set `cloud_run_ingress = internal-and-cloud-load-balancing`, `api_min_instances = 1`, apply.
8. Switch the front end's `NEXT_PUBLIC_API_BASE_URL`; enable alerts; verify a restore drill was done.
9. After a few days, review Cloud Armor preview logs for false positives, then set `cloud_armor_waf_preview = false`.

---

## 11. Day-2 operations

| Task | How |
|---|---|
| Stop the staging DB when idle | `gcloud sql instances patch <instance> --activation-policy=NEVER` (start: `ALWAYS`) |
| Roll back a bad deploy | `gcloud run services update-traffic api --to-revisions=<previous-revision>=100` |
| Upgrade Redis | bump `redis_image_tag` in tfvars → `terraform apply` (VM recreated, ~1 min of cache misses; app fails open) |
| Resize Redis | change `redis_machine_type` → `terraform apply` |
| Redis OS patches | automatic on COS; applied on reboot |
| Check Redis health | Cloud Monitoring dashboard: memory, evictions, connections |
| Rotate a secret | add a new version in Secret Manager → redeploy (or reference `latest`) |
| Run a migration manually | `gcloud run jobs execute migrate --region=asia-east1 --wait` |
| Inspect the outbox backlog | alert "outbox lag"; `SELECT count(*) FROM outbox WHERE published_at IS NULL` |
| Review Cloud Armor blocks | Logs Explorer → load balancer request logs, filter on `jsonPayload.enforcedSecurityPolicy` |
| Move Redis to Memorystore | create the instance, update the `redis-url` secret, redeploy, delete the VM |
