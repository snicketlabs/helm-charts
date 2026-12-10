# secrets-configuration / eso-support (GCP)

ESO-based secrets configuration for GCP — the counterpart to `../ascp-support`
(AWS). Syncs GCP Secret Manager secrets into native Kubernetes Secrets via
[External Secrets Operator](https://external-secrets.io/), authenticated with
GKE Workload Identity. Produces the **same Kubernetes Secrets** (names + keys) as
`ascp-support`, so the platform deployment is identical on AWS and GCP.

## Prerequisites

1. **ESO operator installed** in the cluster — done separately via the
   `tf-dt-external-secrets` Terraform module, not this chart.
2. **Workload Identity GSA** with `roles/secretmanager.secretAccessor`, bound to
   this chart's ServiceAccount — done in Terraform via `tf-dt-workload-identity`
   with `use_existing_k8s_sa = true` against `serviceAccount.name`. Set the
   GSA email in `serviceAccount.gcpServiceAccount` for the KSA annotation.
3. **The source secrets exist** in GCP Secret Manager:
   - Cloud SQL (`tf-dt-cloud-sql`) writes its own.
   - API + owning-user secrets: `tf-dt-application-secrets`.
   - `snicketlabs-docker-secret` + `snicketlabs-honeybadger-secret`: created manually (below).

## Prerequisites: manually created secrets (GCP)

The GCP equivalents of the AWS manually-created secrets. GCP Secret Manager
stores plain string values (no per-secret regions/replication flags like AWS).

1. **Docker registry credentials** — the dockerconfigjson, stored as `snicketlabs-docker-secret`:

   ```bash
   # $SECRET_JSON is your docker config json (a single-line JSON string)
   printf '%s' "$SECRET_JSON" | gcloud secrets create snicketlabs-docker-secret \
     --project "$PROJECT_ID" --data-file=-
   ```

   > **Not needed for a deployment managed by Distr.** The agent injects its own
   > pull secret (`sh.distr.agent.v1.<release>.pull`) covering the registry, so the
   > chart has nothing to add. Set `docker.enabled: false` and skip this secret;
   > leaving it on without creating the secret leaves a `dockerconfig`
   > ExternalSecret that never syncs.
   >
   > Do **not** set `imagePullSecrets` on the platform chart either: its
   > `distr/base-values.yaml` keeps that an empty list specifically so the agent can
   > inject into it, and Helm replaces lists rather than merging them.

2. **Honeybadger API token** (provided securely by Snicket Labs), stored as `snicketlabs-honeybadger-secret`:

   ```bash
   printf '%s' "$HONEYBADGER_API_KEY" | gcloud secrets create snicketlabs-honeybadger-secret \
     --project "$PROJECT_ID" --data-file=-
   ```

   > **Only needed for error tracking.** The platform chart reads the
   > `honeybadger-api-key` Secret only when `honeybadger.environment` is set.
   > Without error tracking, set `honeybadger.enabled: false` in this chart and
   > skip this secret; leaving it on without creating the secret leaves a
   > `honeybadger-api-key` ExternalSecret that never syncs.

   (To rotate either later: `gcloud secrets versions add <name> --project "$PROJECT_ID" --data-file=-`.)

The ESO GSA's `roles/secretmanager.secretAccessor` (granted by `tf-dt-workload-identity`)
covers reading these alongside the Terraform-created secrets.

## What it creates

- A namespaced **`SecretStore`** (`gcpsm` provider + Workload Identity auth).
- A **`ServiceAccount`** carrying the `iam.gke.io/gcp-service-account` annotation.
- **`ExternalSecret`s** producing: `postgres-credentials`, `api-secrets`,
  `owning-user-credentials`, `s3-credentials` (GCS S3-interop HMAC), and
  optionally `dockerconfig` (`docker.enabled`, default on),
  `honeybadger-api-key` (`honeybadger.enabled`, default on) and `smtp-secrets`.

## Open reconciliation points (flagged in templates)

- **Cloud SQL `db_name`:** GCP secret key is `dbname`; remapped to the app's `db_name`.

Replace the placeholder values in `values.yaml` (project, cluster, secret names,
GSA email) before installing.
