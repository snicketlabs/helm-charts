<!---
title: Platform Self Hosted Helm Chart
folder: "Technical Documentation"
status: 2
-->
<!-- AUTO-GENERATED — do not edit. Source: docs/README.md + README-generated.md.gotmpl. Regenerate with: make docs -->

![Version: 3.2.0](https://img.shields.io/badge/Version-3.2.0-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 5.0.0](https://img.shields.io/badge/AppVersion-5.0.0-informational?style=flat-square)

Snicket Labs Platform Self Hosted

**Homepage:** <https://snicketlabs.io>

# Platform self-hosted Helm chart

## Upgrading

See [UPGRADING.md](UPGRADING.md) for version-specific upgrade instructions.

## Overview

This chart installs a self-hosted Platform service.

Installing the chart directly on your cluster is a **fully self-managed**
installation: you are responsible for keeping the system up to date. We
recommend an [Assisted self-managed deployment](https://portal.snicketlabs.io/docs/platform/distr)
instead.

We strongly recommend running this chart on a Kubernetes cluster dedicated to
the platform. For AWS, use our
[reference architecture](https://github.com/snicketlabs/reference-architecture).

This page takes you through one install, start to finish. These pages cover the
rest:

- [Reference architecture (AWS)](REFERENCE-ARCHITECTURE.md): steps before you install on the AWS reference architecture.
- [Storage](STORAGE.md): S3-compatible object stores, bucket CORS, and scratch space.
- [Scaling](SCALING.md): KEDA autoscaling and sizing the workloads.
- [Monitoring](MONITORING.md): Prometheus, Grafana, Loki, dashboards and alerts.
- [Troubleshooting](TROUBLESHOOTING.md): install problems and upgrade conflicts.

For sizing recommendations, production configuration or help with a deployment,
contact Snicket Labs technical services.

## Prerequisites

| Requirement | Detail |
|---|---|
| Kubernetes | 1.32 or later. |
| Helm | 3.16 or later, or Helm 4. Both are tested. |
| KEDA | v2.x, installed before Platform, with its metrics enabled. See [Installing KEDA](#installing-keda). |
| Postgres | Your own database. The chart does not provision one. See [Postgres database](#postgres-database). |
| Object storage | A primary bucket in AWS S3 or an S3-compatible store. See [Storage](#storage). |
| Ingress and DNS | An ingress controller that terminates TLS, and a DNS name for Platform. See [Ingress and domain](#ingress-and-domain). |
| Registry access | An access token for `registry.snicketlabs.io`. See [Image pull secrets](#image-pull-secrets). |
| Node disk | Up to 4Gi of scratch for each fingerprinting job running on a node. See [Scratch space](#scratch-space). |
| Network access | Outbound HTTPS to `registry.snicketlabs.io`, and inbound HTTPS to your Platform domain. See [Network access requirements](#network-access-requirements). |

### Installing KEDA

KEDA is a hard requirement, not an option. Every worker in this chart is a KEDA
ScaledObject or ScaledJob; there is no static Deployment fallback. Install it
before the first deploy:

```bash
helm repo add kedacore https://kedacore.github.io/charts
helm repo update
helm install keda kedacore/keda --namespace keda --create-namespace \
  --set prometheus.operator.enabled=true \
  --set prometheus.operator.serviceMonitor.enabled=true
```

Already running KEDA? Add the same two values with an upgrade:

```bash
helm upgrade keda kedacore/keda -n keda --reuse-values \
  --set prometheus.operator.enabled=true \
  --set prometheus.operator.serviceMonitor.enabled=true
```

The two `prometheus.operator` values expose KEDA's metrics, the chart's only
source of queue depth. For why both are needed, see
[Installing KEDA](SCALING.md#installing-keda).

## Install steps

Work through these in order. The [install checklist](#install-checklist) at the
end sums them up.

1. [Reference architecture](#reference-architecture-aws-before-you-install) (AWS reference architecture users only)
2. [Image pull secrets](#image-pull-secrets)
3. [Postgres database](#postgres-database)
4. [Storage](#storage)
5. [Ingress and domain](#ingress-and-domain)
6. [Initial user](#initial-user-configuration)
7. Optional: [Application errors](#application-errors) and [SMTP email](#smtp-email-configuration)
8. [Installing the chart](#installing-the-chart)

## Reference architecture (AWS): before you install

If you use the AWS
[reference architecture](https://github.com/snicketlabs/reference-architecture),
first work through [Reference architecture (AWS)](REFERENCE-ARCHITECTURE.md): deploy the
Terraform, create the two Secrets Manager secrets it does not create, and sync
the secrets into the cluster. Everyone else can skip this step.

## Image pull secrets

Platform images and the Helm chart are hosted on the Snicketlabs registry at
`registry.snicketlabs.io`. Access is controlled by a personal access token
generated at **https://deploy.snicketlabs.io/settings/access-tokens**.

Log in to the registry with your token (required before pulling the Helm chart):

```bash
helm registry login registry.snicketlabs.io \
  --username ignored \
  --password <your-access-token>
```

**Using the reference architecture?** Its secret sync can create a pull secret
named `dockerconfig` for you, but the AWS example turns that off by default,
because the deployment agent brings its own credentials. To install without the
agent, turn it back on first: see
[Installing without the deployment agent](https://github.com/snicketlabs/reference-architecture/blob/main/README-aws.md#installing-without-the-deployment-agent).
Then skip the `kubectl` step below and set `imagePullSecrets` to `dockerconfig`.

Otherwise, create a Kubernetes image pull secret in the namespace you are
deploying to:

```bash
kubectl -n snicketlabs create secret docker-registry dockercredentials \
  --docker-server=registry.snicketlabs.io \
  --docker-password=<your-access-token>
```

Then reference the secret in your values file:

```yaml
imagePullSecrets:
  - name: "dockercredentials"
```

> We recommend using a secret management solution such as AWS Secrets Manager
> CSI Driver, External Secrets Operator, or Vault to manage this credential in
> production.

## Postgres database

**The chart does not provision a database.** Supply your own — a managed service
such as AWS RDS, an in-cluster operator such as CloudNativePG, or any Postgres
the cluster can reach. Backups and high availability are yours to configure.

A host is required. Rendering fails with a named error if neither
`postgres.primaryHost` nor `postgres.dbPrimaryHostSecret` is set.

```yaml
postgres:
  primaryHost: my-external-database.example.internal
  port: 5432
  auth:
    username: platform
    database: platform
  passwordSecret:
    name: postgres-password # The name of the secret that contains the Postgres password.
    key: password # The key in the secret that contains the Postgres password.
```

### Providing the database password

The password must exist as a Kubernetes Secret before you install.

- **Using the reference architecture?** The secret sync has already created
  `postgres-credentials`, holding the whole connection. Point the chart at it as
  shown in [Reading the rest of the connection from a Secret](#reading-the-rest-of-the-connection-from-a-secret).
- **Otherwise**, create it yourself:

  ```bash
  kubectl create secret generic postgres-password \
    --namespace snicketlabs \
    --from-literal=password='YOUR_DATABASE_PASSWORD'
  ```

  The pods also read `api-secrets` and the other Secrets listed under
  `secretKeys` in `values.yaml`. All of them must exist before you install, or
  the pods fail to start with `CreateContainerConfigError`.

### Reading the rest of the connection from a Secret

The password, username, database name, host and port can each come from a Secret
instead of a plain value. Use as many as suit how your credentials are stored.
On the reference architecture, use all of them, as shown here: they match the
`postgres-credentials` Secret the secret sync creates.

```yaml
postgres:
  passwordSecret:
    name: postgres-credentials
    key: password
  userNameSecret:
    name: postgres-credentials
    key: username
  dbNameSecret:
    name: postgres-credentials
    key: db_name
  dbPrimaryHostSecret:
    name: postgres-credentials
    key: host
  dbPortSecret:
    name: postgres-credentials
    key: port
kedaAutoScaling:
  postgres:
    host: <your-database-host>   # required with dbPrimaryHostSecret
```

`dbPrimaryHostSecret` hides the host from the chart at render time, and KEDA
needs a literal one, so set `kedaAutoScaling.postgres.host` as well when you use
it.

## Database roles this chart creates

The chart creates two **read-only** Postgres roles. Neither can write, and neither
is the application's own database user. If you are reviewing what this chart does
to your database, this is the whole list.

| Role | Used by | `SELECT` on | Turn off with |
|---|---|---|---|
| `db_keda_ro` | KEDA's scalers, to read queue depth | `good_jobs`, `good_job_processes` | `kedaAutoScaling.postgres.autoCreateRole: false` |
| `db_grafana_ro` | Grafana's Postgres datasource | the above plus `jobs`, `ingest_masters`, `materials` | `monitoring.postgresDashboards.autoCreateRole: false` |

Both are created and converged by the database preparation Job on every install
and upgrade, each with its own generated password held in its own Secret. Rename
either with the matching `roleName`.

They are separate because each needs a different set of tables.

Neither is granted `pg_read_all_data`, `pg_monitor` or anything else broad. A
table the chart cannot grant on never fails your install — KEDA's role is the one
exception, because without `good_jobs` it cannot scale at all and silently not
scaling is worse than failing.

Setting either to `false` leaves that role to you; the `GRANT` statements are in
[Scaling](SCALING.md#postgres-connection-configuration) for KEDA's role and
[Monitoring](MONITORING.md#the-grafana-database-role) for Grafana's.
Nothing else in the chart touches database permissions.

## Storage

Platform uses two kinds of S3 bucket:

- **Primary bucket:** where the application stores what it generates, such as
  thumbnails and proxy videos.
- **Content buckets:** where the source media you want to ingest lives.

`s3.primaryBucket` and `s3.region` are both required and have no defaults.
Install fails with the offending value named if either is missing:

```yaml
s3:
  primaryBucket: my-primary-bucket
  region: eu-west-2          # the region the bucket and cluster are in
```

Set `s3.region` to the region your primary bucket is actually in. It also
selects the regional STS endpoint used for IRSA credentials, so a value that
does not match the bucket is not limited to S3: requests pay an extra redirect
and credentials are vended from the wrong region.

On AWS, Platform reaches S3 with IAM Roles for Service Accounts (IRSA). Annotate
its service account with the role to use:

```yaml
serviceAccount:
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::111122223333:role/your-service-account-role
```

The reference architecture creates this role, with the S3 permissions the
application needs. The same role also lets Platform read content from AWS S3
buckets it has access to. For how to set up IRSA yourself, see the
[AWS
documentation](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html).

Running outside AWS, on Ceph, MinIO, GCS or another S3-compatible store? See
[S3-compatible primary storage](STORAGE.md#s3-compatible-primary-storage-non-aws).

### Bucket CORS

Browsers upload files straight to the primary bucket through presigned URLs, so
the bucket needs a CORS policy that allows your Platform `domain`. Without one,
uploads fail with a 403 CORS error. On AWS, set it through the reference
architecture's Terraform. Otherwise, see
[Bucket CORS configuration](STORAGE.md#bucket-cors-configuration).

### Scratch space

Pods have a read-only root filesystem and write only to `/tmp`, a disk-backed
`emptyDir` on the node. You do not need hundreds of gigabytes:

- Each fingerprinting job requests 1Gi of `ephemeral-storage` and is capped at
  4Gi, which covers sources up to about 10 hours long.
- When sizing node root volumes, allow 4Gi for each fingerprinting job that can
  run on the node at once, plus images, logs and some headroom.
- Do not set `storage.tmpStorage.enabled: false` or mount your own volume over
  `/tmp`. The chart still installs, but every pod then fails at runtime.

An S3-compatible store that cannot issue HTTPS presigned URLs makes the
application download each source, so scratch then scales with content size. For
that, and for the scratch settings, see
[Scratch storage](STORAGE.md#scratch-storage-tmp).

## Ingress and domain

To allow access to Platform's user interface and API an Ingress must be
configured, the ingress should provide TLS termination with certificates trusted
by any clients you wish to connect to the interface.

This is an example ingress configuration using the AWS Load Balancer Controller.

```yaml
ingress:
  enabled: true
  className: "alb"
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:us-east-1:123123123:certificate/a11111-11111-11111-1111-1111
    alb.ingress.kubernetes.io/ssl-redirect: "443"
    alb.ingress.kubernetes.io/backend-protocol: HTTP
    alb.ingress.kubernetes.io/healthcheck-path: /up
    alb.ingress.kubernetes.io/healthcheck-interval-seconds: "5"
    alb.ingress.kubernetes.io/healthcheck-timeout-seconds: "4"
    alb.ingress.kubernetes.io/healthy-threshold-count: "2"
    alb.ingress.kubernetes.io/unhealthy-threshold-count: "2"
    alb.ingress.kubernetes.io/success-codes: "200"
    # Platform performs long-running comparison requests. The ALB default idle
    # timeout of 60s may cause 504 timeout errors on these requests. Increase to
    # at least 300s (5 minutes) to allow comparisons to complete.
    alb.ingress.kubernetes.io/load-balancer-attributes: idle_timeout.timeout_seconds=300

  hosts:
    - host: snicketlabs.company.example.com
      paths:
        - path: /
          pathType: Prefix
```

The application domain must be configured the same as the Ingress.

```yaml
domain: snicketlabs.company.example.com
```

### EKS Auto Mode

Reference architecture clusters run EKS Auto Mode, so use this example there.

On clusters running EKS Auto Mode the built-in `eks.amazonaws.com/alb`
controller is used instead of the standalone AWS Load Balancer Controller. In
this mode, ALB annotations such as
`alb.ingress.kubernetes.io/load-balancer-attributes` are **not supported** —
they are silently ignored.

Use `ingress.ingressClassParams` to create an `IngressClassParams` resource
instead, if your cluster does not already have one configured.

```yaml
ingress:
  enabled: true
  className: "snicketlabs-alb"
  annotations:
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:us-east-1:123123123:certificate/a11111-11111-11111-1111-1111
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80}, {"HTTPS": 443}]'
    alb.ingress.kubernetes.io/ssl-redirect: "443"
    alb.ingress.kubernetes.io/backend-protocol: HTTP
    alb.ingress.kubernetes.io/healthcheck-path: /up
    alb.ingress.kubernetes.io/healthcheck-interval-seconds: "5"
    alb.ingress.kubernetes.io/healthcheck-timeout-seconds: "4"
    alb.ingress.kubernetes.io/healthy-threshold-count: "2"
    alb.ingress.kubernetes.io/unhealthy-threshold-count: "2"
    alb.ingress.kubernetes.io/success-codes: "200"
  hosts:
    - host: snicketlabs.company.example.com
      paths:
        - path: /
          pathType: Prefix

  # EKS Auto Mode: replaces the load-balancer-attributes annotation (which is ignored).
  ingressClassParams:
    create: true
    scheme: internet-facing
    loadBalancerAttributes:
      - key: idle_timeout.timeout_seconds
        value: "300"
```

Platform is intended to run on a dedicated cluster. `IngressClassParams` is
cluster-scoped, so if you share a cluster across environments, only one
environment should set `ingressClassParams.create: true` for a given
`className`.

### Reference architecture

If you built the cluster with the Snicket Labs reference AWS architecture, Terraform
has already created the `IngressClass` and its `IngressClassParams`, and puts
your TLS certificate on them. Do not create a second one from the chart, and do
not add a `certificate-arn` annotation:

```yaml
ingress:
  enabled: true
  # The ingress_class_name Terraform output: snicketlabs-alb, or match-alb on
  # environments built before the ingress module's v2.0.0.
  className: "snicketlabs-alb"
  hosts:
    - host: snicketlabs.company.example.com
      paths:
        - path: /
          pathType: Prefix
  # Terraform owns the IngressClassParams. It is cluster-scoped, so a second
  # one from the chart would collide.
  ingressClassParams:
    create: false
  # TLS terminates at the load balancer, with the certificate from the
  # IngressClassParams.
  tls: []
```

The certificate comes from the reference architecture's `certificate_domain`
variable: the domain of an `ISSUED` ACM certificate in the cluster's region, for
example `*.company.example.com`. Terraform looks it up and sets it as
`certificateARNs` on the `IngressClassParams`. Check it before you install:

```bash
kubectl get ingressclassparams snicketlabs-alb -o jsonpath='{.spec.certificateARNs}'; echo
```

If that prints nothing, `certificate_domain` was not set: the load balancer
listens on HTTP port 80 only, and `https://` requests time out. Set it and
apply the Terraform again. With a certificate, the load balancer listens on
HTTPS 443 only.

Per-Ingress annotations, such as the health check ones in the example above,
still apply alongside the `IngressClassParams`.

If you run ExternalDNS, add an `external-dns.alpha.kubernetes.io/hostname`
annotation with your domain to create the DNS record for you.

### DNS

A DNS entry must be configured to match the `domain` value pointing to the
Ingress service providing TLS termination.

## Initial user configuration

When Platform is first deployed, an initial user account is created to allow you
to access the system. This user is configured via the `owningUser` section in
your values file.

```yaml
owningUser:
  email: "admin@example.invalid"
  firstName: "Admin"
  lastName: "User"
  organisationName: "Example Org"
```

`email` is the address the user signs in with; `organisationName` names the
organisation the user belongs to.

> After the initial deployment, you should create additional user accounts
> through the Platform web interface and can remove or disable this initial
> user account. Do not use this for production user management.

> The initial password for this user will be randomly generated during
> deployment. You can reset it through the Platform web interface or using the
> Rails console. It is also possible to set a password in the values file.

To sign in for the first time, read the password from the Secret named by
`owningUser.secret.name` (default `owning-user-credentials`). The output of
`helm install` prints the same command:

```bash
kubectl get secret owning-user-credentials -n snicketlabs -o jsonpath='{.data.password}' | base64 -d
```

Locked out, or need to reset it from the command line? See
[Resetting the initial password](TROUBLESHOOTING.md#resetting-the-initial-password).

## Licence

Every deployment needs a licence from Snicket Labs. Apply it on the **Licence**
page in the Admin menu: see [Licensing](https://portal.snicketlabs.io/docs/end-user-guide/licensing).

`licenseToken` is for [Assisted self-managed deployments](https://portal.snicketlabs.io/docs/platform/distr)
only, where Snicket Labs sets it through Distr. Leave it empty otherwise.

## Application errors

The application can send error traces to honeybadger.io. This is **optional** and off by default.

### Honeybadger configuration

Honeybadger is off while `honeybadger.environment` is empty, which is the
default. In that state the chart sets no Honeybadger API key or environment on
the pods, tells the application not to report (`HONEYBADGER_REPORT_DATA=false`),
and the platform pods do not need a `honeybadger-api-key` secret.

> **Note**: If you sync secrets with `secrets-configuration-aws`, that chart
> still expects `snicketlabs-honeybadger-secret` to exist in AWS Secrets
> Manager whether or not Honeybadger is on. See [Reference
> architecture](REFERENCE-ARCHITECTURE.md#2-create-the-two-manually-provisioned-aws-secrets-manager-secrets).

To turn on Honeybadger error tracking, you need:

1. **Honeybadger API Key and Environment Name**: These will be provided to you by Snicket Labs technical services during setup.

2. **Create a Kubernetes secret** containing your API key:

```bash
kubectl create secret generic honeybadger-api-key \
  --namespace snicketlabs \
  --from-literal=apiKey=YOUR_HONEYBADGER_API_KEY
```

3. **Configure your values file** with the environment name. Setting it is what turns Honeybadger on:

```yaml
honeybadger:
  secretName: honeybadger-api-key
  secretKey: apiKey
  environment: "your-environment-name"  # Provided by Snicket Labs
```

> **Note**: Once `environment` is set, every platform pod reads the API key
> from the secret. Create the secret first, or the pods fail to start with
> `CreateContainerConfigError`.

To use a different Secret name or key, change `secretName` and `secretKey` to match.

> We recommend using a secret management solution such as AWS Secrets Manager
> CSI Driver, External Secrets Operator, Vault, or another secret management
> solution of your choice.

## SMTP email configuration

SMTP is optional, and off by default (`smtp.enabled: false`).

To have Platform send email notifications via SMTP, we recommend creating a
Kubernetes secret containing your SMTP credentials:

```bash
kubectl create secret generic smtp-secrets \
  --namespace snicketlabs \
  --from-literal=SMTP_ADDRESS=smtp.example.com \
  --from-literal=SMTP_DOMAIN=example.com \
  --from-literal=SMTP_PORT=587 \
  --from-literal=SMTP_USER_NAME='YOUR_SMTP_USERNAME' \
  --from-literal=SMTP_PASSWORD='YOUR_SMTP_PASSWORD' \
  --from-literal=MAILER_DEFAULT_FROM="no-reply@example.com"
```

The Secret must have all six keys shown. `SMTP_DOMAIN` is the HELO/EHLO domain,
and `MAILER_DEFAULT_FROM` the address mail is sent from. With AWS SES,
`SMTP_USER_NAME` and `SMTP_PASSWORD` are the SMTP user's access key ID and
secret access key.

Then enable SMTP in your values file:

```yaml
smtp:
  enabled: true
  secret:
    name: smtp-secrets
```

## Network access requirements

<a id="9-network-access-requirements"></a>

| Direction | Service | Addresses | Port | Description |
|-----------|---------|------------|------|-------------|
| Egress | Honeybadger | api.honeybadger.io | 443 | Error tracking, only if Honeybadger is on. See [Honeybadger API IP addresses](https://docs.honeybadger.io/resources/security/#for-exception-monitoring). |
| Egress | Snicketlabs Registry | registry.snicketlabs.io | 443 | Container images and Helm chart |
| Egress | Snicketlabs Deploy | deploy.snicketlabs.io | 443 | Licensing. Not used by this chart yet, but allow it now so a later release does not need a firewall change |
| Egress | SMTP | Your SMTP server | Your server's port | Password resets and other email, only if SMTP is on |
| Ingress | Web and API | Your Platform domain | 443 | The web interface and API |

## Install checklist

**Reference architecture users:** complete the
[reference architecture checklist](REFERENCE-ARCHITECTURE.md#checklist) first.

**Everyone:**

- [ ] KEDA installed, with its metrics enabled
- [ ] Image pull secret in place (`dockerconfig` from the secret sync, or your own `dockercredentials`), and `imagePullSecrets` set to it
- [ ] Database Secret exists (`postgres-credentials` from the secret sync, or your own), and the Postgres values point at it
- [ ] `s3.primaryBucket` and `s3.region` set; on AWS, the IRSA service account annotation set
- [ ] CORS policy set on the primary bucket
- [ ] Domain and ingress configured, with a TLS certificate
- [ ] Initial user configured (`owningUser.email`, `owningUser.organisationName`)

## Installing the chart

The main `image.tag` defaults to the chart's `appVersion` if not set. Override
it only when you need to pin the platform app to a specific release
independently of the chart.

```yaml
# image.tag is optional — omit to use the chart's appVersion
image:
  repository: registry.snicketlabs.io/snicketlabs/platform
  # tag: 5.0.0  # uncomment to override appVersion
```

Charts are served directly from the Snicketlabs OCI registry. Log in first (see
[Image pull secrets](#image-pull-secrets)), then install. For sizing, see
[Sizing the workloads](SCALING.md#sizing-the-workloads).

```bash
helm install platform oci://registry.snicketlabs.io/snicketlabs/platform-chart/platform \
  --version <chart-version> \
  --namespace snicketlabs \
  --create-namespace \
  --values your-custom-values.yaml \
  --wait --wait-for-jobs --timeout 15m
```

`--wait --wait-for-jobs` makes `helm install` report a failure if the database
preparation Job (schema, seeds, KEDA role) or the application doesn't come up,
instead of returning as soon as the resources are created. Allow enough
`--timeout` for Postgres to start and the schema to load; on a failure Helm
reports when the timeout runs out, while the Job itself
(`app.kubernetes.io/component: db-prepare-initial`) shows as failed after a few
attempts.

The commands in these docs assume the release name `platform` and the namespace
`snicketlabs`, as above. If you choose others, change them to match.

Then sign in as the [initial user](#initial-user-configuration). If something
fails, see [Troubleshooting](TROUBLESHOOTING.md).

## Long-term checklist

Use this checklist to ensure you've replaced more temporary measures with
production-ready solutions.

> For secrets management, you can use AWS Secrets Manager CSI Driver or
> another Kubernetes secret management solution of your choice.

- [ ] Replaced `imagePullSecrets` with a secret manager
- [ ] Migrated database password from manual Kubernetes secret to a secret manager
- [ ] Configured SMTP using a secret manager
- [ ] Set up monitoring and alerting (Prometheus, Grafana, Loki). See [Monitoring](MONITORING.md).
- [ ] Configured database backups and disaster recovery procedures
- [ ] Reviewed and optimized resource requests and limits based on actual usage

## Requirements

| Repository | Name | Version |
|------------|------|---------|
| https://grafana-community.github.io/helm-charts | loki | 21.4.1 |
| https://grafana.github.io/helm-charts | alloy | 1.16.0 |
| https://prometheus-community.github.io/helm-charts | kube-prometheus-stack | 93.4.1 |

## Maintainers

| Name | Email | Url |
| ---- | ------ | --- |
| Snicket Labs Platform | <platform@snicketlabs.io> |  |

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| adminUser.email | string | `"admin@snicketlabs.io"` |  |
| adminUser.firstName | string | `"Admin"` |  |
| adminUser.lastName | string | `"User"` |  |
| adminUser.organisationName | string | `"Snicket Labs"` |  |
| adminUser.organisationRoles | string | `"assure_admin"` |  |
| adminUser.roles | string | `"email_and_password,assure_admin"` |  |
| affinity | object | `{}` |  |
| alloy.alloy.configMap.content | string | `"discovery.kubernetes \"pods\" {\n  role = \"pod\"\n  selectors {\n    role  = \"pod\"\n    field = \"spec.nodeName=\" + sys.env(\"HOSTNAME\")\n  }\n}\n\ndiscovery.relabel \"pods\" {\n  targets = discovery.kubernetes.pods.targets\n\n  rule {\n    source_labels = [\"__meta_kubernetes_namespace\"]\n    target_label  = \"namespace\"\n  }\n  rule {\n    source_labels = [\"__meta_kubernetes_pod_name\"]\n    target_label  = \"pod\"\n  }\n  rule {\n    source_labels = [\"__meta_kubernetes_pod_container_name\"]\n    target_label  = \"container\"\n  }\n  rule {\n    source_labels = [\"__meta_kubernetes_pod_node_name\"]\n    target_label  = \"node_name\"\n  }\n  rule {\n    source_labels = [\"__meta_kubernetes_pod_label_app_kubernetes_io_name\", \"__meta_kubernetes_pod_label_app\"]\n    regex         = \"^;*([^;]+)(;.*)?$\"\n    target_label  = \"app\"\n  }\n  rule {\n    source_labels = [\"__meta_kubernetes_pod_label_app_kubernetes_io_component\", \"__meta_kubernetes_pod_label_component\"]\n    regex         = \"^;*([^;]+)(;.*)?$\"\n    target_label  = \"component\"\n  }\n  rule {\n    source_labels = [\"namespace\", \"app\"]\n    separator     = \"/\"\n    target_label  = \"job\"\n  }\n  rule {\n    source_labels = [\"__meta_kubernetes_pod_uid\", \"__meta_kubernetes_pod_container_name\"]\n    separator     = \"/\"\n    target_label  = \"__path__\"\n    replacement   = \"/var/log/pods/*$1/*.log\"\n  }\n}\n\nlocal.file_match \"pods\" {\n  path_targets = discovery.relabel.pods.output\n}\n\nloki.source.file \"pods\" {\n  targets    = local.file_match.pods.targets\n  forward_to = [loki.process.pods.receiver]\n}\n\nloki.process \"pods\" {\n  stage.cri {}\n  forward_to = [loki.write.default.receiver]\n}\n\nloki.write \"default\" {\n  endpoint {\n    url = \"http://{{ include \"platform.lokiName\" . }}:3100/loki/api/v1/push\"\n  }\n}"` |  |
| alloy.alloy.mounts.varlog | bool | `true` |  |
| alloy.alloy.resources.requests.cpu | string | `"10m"` |  |
| alloy.alloy.resources.requests.memory | string | `"64Mi"` |  |
| alloy.controller.tolerations[0].effect | string | `"NoSchedule"` |  |
| alloy.controller.tolerations[0].key | string | `"CriticalAddonsOnly"` |  |
| alloy.controller.tolerations[0].operator | string | `"Exists"` |  |
| alloy.controller.tolerations[1].effect | string | `"NoSchedule"` |  |
| alloy.controller.tolerations[1].key | string | `"node-role.kubernetes.io/master"` |  |
| alloy.controller.tolerations[1].operator | string | `"Exists"` |  |
| alloy.controller.tolerations[2].effect | string | `"NoSchedule"` |  |
| alloy.controller.tolerations[2].key | string | `"node-role.kubernetes.io/control-plane"` |  |
| alloy.controller.tolerations[2].operator | string | `"Exists"` |  |
| alloy.controller.type | string | `"daemonset"` |  |
| alloy.crds.create | bool | `false` |  |
| contentSecrets | list | `[]` |  |
| dbPrepareJob.annotations | object | `{}` |  |
| dbPrepareJob.backoffLimit | int | `2` |  |
| dbPrepareJob.helmHookAnnotations."helm.sh/hook" | string | `"pre-upgrade"` |  |
| dbPrepareJob.helmHookAnnotations."helm.sh/hook-delete-policy" | string | `""` |  |
| dbPrepareJob.helmHookAnnotations."helm.sh/hook-weight" | string | `"0"` |  |
| domain | string | `"snicketlabs.example.com"` |  |
| duration_async_required | string | `"300"` |  |
| env | list | `[]` |  |
| extraEnvSecrets | list | `[]` |  |
| extraEnvs | list | `[]` |  |
| fullnameOverride | string | `"platform"` |  |
| gke.enabled | bool | `false` |  |
| gke.healthCheckPath | string | `"/up"` |  |
| goodJob.pollInterval | int | `5` |  |
| goodJob.probePort | int | `7001` |  |
| goodJob.shutdownGraceSeconds | int | `60` |  |
| goodJob.shutdownTimeout | int | `600` |  |
| honeybadger.environment | string | `""` |  |
| honeybadger.secretKey | string | `"apiKey"` |  |
| honeybadger.secretName | string | `"honeybadger-api-key"` |  |
| httpRoute.annotations | object | `{}` |  |
| httpRoute.enabled | bool | `false` |  |
| httpRoute.hostnames | list | `[]` |  |
| httpRoute.parentRefs[0].name | string | `"gateway"` |  |
| httpRoute.rules[0].matches[0].path.type | string | `"PathPrefix"` |  |
| httpRoute.rules[0].matches[0].path.value | string | `"/"` |  |
| image.pullPolicy | string | `"IfNotPresent"` |  |
| image.repository | string | `"registry.snicketlabs.io/snicketlabs/platform"` |  |
| image.tag | string | `""` |  |
| imagePullSecrets | list | `[]` |  |
| ingress.annotations | object | `{}` |  |
| ingress.className | string | `""` |  |
| ingress.enabled | bool | `false` |  |
| ingress.hosts[0].host | string | `"chart-example.local"` |  |
| ingress.hosts[0].paths[0].path | string | `"/"` |  |
| ingress.hosts[0].paths[0].pathType | string | `"ImplementationSpecific"` |  |
| ingress.ingressClassParams.create | bool | `false` |  |
| ingress.ingressClassParams.loadBalancerAttributes | list | `[]` |  |
| ingress.ingressClassParams.scheme | string | `"internet-facing"` |  |
| ingress.tls | list | `[]` |  |
| kedaAutoScaling.postgres.authenticationRef.name | string | `"keda-trigger-auth-postgres"` |  |
| kedaAutoScaling.postgres.authenticationRef.secretKey | string | `"password"` |  |
| kedaAutoScaling.postgres.authenticationRef.secretName | string | `""` |  |
| kedaAutoScaling.postgres.autoCreateRole | bool | `true` |  |
| kedaAutoScaling.postgres.dbName | string | `""` |  |
| kedaAutoScaling.postgres.dbUser | string | `""` |  |
| kedaAutoScaling.postgres.host | string | `""` |  |
| kedaAutoScaling.postgres.pollingInterval | int | `30` |  |
| kedaAutoScaling.postgres.port | int | `5432` |  |
| kedaAutoScaling.postgres.roleName | string | `"db_keda_ro"` |  |
| kedaAutoScaling.postgres.sslmode | string | `"require"` |  |
| kube-prometheus-stack.alertmanager.enabled | bool | `false` |  |
| kube-prometheus-stack.coreDns.enabled | bool | `false` |  |
| kube-prometheus-stack.crds.upgradeJob.enabled | bool | `true` |  |
| kube-prometheus-stack.grafana."grafana.ini".server.serve_from_sub_path | bool | `true` |  |
| kube-prometheus-stack.grafana.adminPassword | string | `""` |  |
| kube-prometheus-stack.grafana.deploymentStrategy.type | string | `"Recreate"` |  |
| kube-prometheus-stack.grafana.envFromConfigMaps[0].name | string | `"{{ .Release.Name }}-grafana-server"` |  |
| kube-prometheus-stack.grafana.envFromConfigMaps[0].optional | bool | `true` |  |
| kube-prometheus-stack.grafana.envValueFrom.PLATFORM_GRAFANA_PG_PASSWORD.secretKeyRef.key | string | `"password"` |  |
| kube-prometheus-stack.grafana.envValueFrom.PLATFORM_GRAFANA_PG_PASSWORD.secretKeyRef.name | string | `"platform-grafana-postgres-ro"` |  |
| kube-prometheus-stack.grafana.envValueFrom.PLATFORM_GRAFANA_PG_PASSWORD.secretKeyRef.optional | bool | `true` |  |
| kube-prometheus-stack.grafana.persistence.accessModes[0] | string | `"ReadWriteOnce"` |  |
| kube-prometheus-stack.grafana.persistence.enabled | bool | `true` |  |
| kube-prometheus-stack.grafana.persistence.size | string | `"10Gi"` |  |
| kube-prometheus-stack.grafana.persistence.type | string | `"pvc"` |  |
| kube-prometheus-stack.grafana.rbac.namespaced | bool | `true` |  |
| kube-prometheus-stack.grafana.serviceAccount.annotations | object | `{}` |  |
| kube-prometheus-stack.grafana.serviceAccount.create | bool | `false` |  |
| kube-prometheus-stack.grafana.serviceAccount.name | string | `"grafana"` |  |
| kube-prometheus-stack.grafana.sidecar.dashboards.searchNamespace | string | `""` |  |
| kube-prometheus-stack.kubeControllerManager.enabled | bool | `false` |  |
| kube-prometheus-stack.kubeEtcd.enabled | bool | `false` |  |
| kube-prometheus-stack.kubeProxy.enabled | bool | `false` |  |
| kube-prometheus-stack.kubeScheduler.enabled | bool | `false` |  |
| kube-prometheus-stack.nodeExporter.operatingSystems.aix.enabled | bool | `false` |  |
| kube-prometheus-stack.nodeExporter.operatingSystems.darwin.enabled | bool | `false` |  |
| kube-prometheus-stack.prometheus.prometheusSpec.podMonitorSelectorNilUsesHelmValues | bool | `false` |  |
| kube-prometheus-stack.prometheus.prometheusSpec.serviceMonitorSelectorNilUsesHelmValues | bool | `false` |  |
| kube-prometheus-stack.prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.accessModes[0] | string | `"ReadWriteOnce"` |  |
| kube-prometheus-stack.prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.resources.requests.storage | string | `"50Gi"` |  |
| licenseToken | string | `""` |  |
| logLevel | string | `"info"` |  |
| log_path | string | `"/app/log/production.log"` |  |
| log_path_mode | string | `"0664"` |  |
| loki.backend.replicas | int | `0` |  |
| loki.chunksCache.enabled | bool | `false` |  |
| loki.deploymentMode | string | `"Monolithic"` |  |
| loki.gateway.enabled | bool | `false` |  |
| loki.loki.auth_enabled | bool | `false` |  |
| loki.loki.commonConfig.replication_factor | int | `1` |  |
| loki.loki.compactor.delete_request_store | string | `"filesystem"` |  |
| loki.loki.compactor.retention_enabled | bool | `true` |  |
| loki.loki.configObjectName | string | `"{{ include \"loki.fullname\" . }}"` |  |
| loki.loki.generatedConfigObjectName | string | `"{{ include \"loki.fullname\" . }}"` |  |
| loki.loki.limits_config.allow_structured_metadata | bool | `true` |  |
| loki.loki.limits_config.discover_log_levels | bool | `true` |  |
| loki.loki.limits_config.retention_period | string | `"744h"` |  |
| loki.loki.limits_config.volume_enabled | bool | `true` |  |
| loki.loki.pattern_ingester.enabled | bool | `true` |  |
| loki.loki.schemaConfig.configs[0].from | string | `"2026-01-01"` |  |
| loki.loki.schemaConfig.configs[0].index.period | string | `"24h"` |  |
| loki.loki.schemaConfig.configs[0].index.prefix | string | `"index_"` |  |
| loki.loki.schemaConfig.configs[0].object_store | string | `"filesystem"` |  |
| loki.loki.schemaConfig.configs[0].schema | string | `"v13"` |  |
| loki.loki.schemaConfig.configs[0].store | string | `"tsdb"` |  |
| loki.loki.storage.type | string | `"filesystem"` |  |
| loki.lokiCanary.enabled | bool | `false` |  |
| loki.memcached.enabled | bool | `false` |  |
| loki.nameOverride | string | `"logs"` |  |
| loki.rbac.namespaced | bool | `true` |  |
| loki.read.replicas | int | `0` |  |
| loki.resultsCache.enabled | bool | `false` |  |
| loki.sidecar.rules.enabled | bool | `false` |  |
| loki.singleBinary.persistence.enabled | bool | `true` |  |
| loki.singleBinary.persistence.size | string | `"10Gi"` |  |
| loki.singleBinary.persistence.storageClass | string | `""` |  |
| loki.singleBinary.replicas | int | `1` |  |
| loki.singleBinary.resources.requests.cpu | string | `"100m"` |  |
| loki.singleBinary.resources.requests.memory | string | `"256Mi"` |  |
| loki.test.enabled | bool | `false` |  |
| loki.write.replicas | int | `0` |  |
| materialProcessingCount | string | `"default=5"` |  |
| materialProcessingPipelines | string | `"default|duration>=0"` |  |
| metrics.enabled | bool | `true` |  |
| metrics.metricsPort | int | `9090` |  |
| monitoring.alerts.alertLabels | object | `{}` |  |
| monitoring.alerts.enabled | bool | `false` |  |
| monitoring.alerts.oomKilledWindow | string | `"15m"` |  |
| monitoring.alerts.ruleLabels | object | `{}` |  |
| monitoring.aws.cloudwatchRoleArn | string | `""` |  |
| monitoring.aws.enabled | bool | `false` |  |
| monitoring.aws.grafanaRoleArn | string | `""` |  |
| monitoring.aws.region | string | `""` |  |
| monitoring.dashboards.enabled | string | `nil` |  |
| monitoring.enabled | bool | `false` |  |
| monitoring.logging.enabled | bool | `false` |  |
| monitoring.matchDashboards.enabled | string | `nil` |  |
| monitoring.postgresDashboards.autoCreateRole | bool | `true` |  |
| monitoring.postgresDashboards.enabled | string | `nil` |  |
| monitoring.postgresDashboards.roleName | string | `"db_grafana_ro"` |  |
| nameOverride | string | `"platform"` |  |
| nodeSelector | object | `{}` |  |
| owningUser.email | string | `"admin@example.invalid"` |  |
| owningUser.firstName | string | `"Admin"` |  |
| owningUser.lastName | string | `"User"` |  |
| owningUser.organisationName | string | `"Example Org"` |  |
| owningUser.secret.generate | bool | `false` |  |
| owningUser.secret.name | string | `"owning-user-credentials"` |  |
| podAnnotations | object | `{}` |  |
| podLabels | object | `{}` |  |
| podSecurityContext.fsGroup | int | `65532` |  |
| podSecurityContext.runAsUser | int | `65532` |  |
| postgres.auth.database | string | `"platform"` |  |
| postgres.auth.password | string | `""` |  |
| postgres.auth.username | string | `"platform"` |  |
| postgres.port | int | `5432` |  |
| postgres.primaryHost | string | `""` |  |
| railsConsole.enabled | bool | `false` |  |
| railsConsole.replicas | int | `1` |  |
| railsConsole.resources.limits.memory | string | `"1Gi"` |  |
| railsConsole.resources.requests.cpu | string | `"50m"` |  |
| railsConsole.resources.requests.memory | string | `"512Mi"` |  |
| rails_env | string | `"production"` |  |
| s3.accessKeyId | string | `"dummy-key"` |  |
| s3.compatibleAccessKeyField | string | `""` |  |
| s3.compatibleCredentialsSecret | string | `""` |  |
| s3.compatibleEndpoint | string | `""` |  |
| s3.compatibleForcePathStyle | string | `""` |  |
| s3.compatiblePublicEndpoint | string | `""` |  |
| s3.compatibleSecretKeyField | string | `""` |  |
| s3.primaryBucket | string | `""` |  |
| s3.region | string | `""` |  |
| s3.secretAccessKey | string | `"dummy-secret"` |  |
| scaledJobs.audiomatch-fingerprint.activeDeadlineSeconds | int | `28800` |  |
| scaledJobs.audiomatch-fingerprint.enabled | bool | `true` |  |
| scaledJobs.audiomatch-fingerprint.maxReplicaCount | int | `5` |  |
| scaledJobs.audiomatch-fingerprint.queue | string | `"audio_match_frames_fingerprint_tasks"` |  |
| scaledJobs.audiomatch-fingerprint.resources.limits.cpu | string | `"1500m"` |  |
| scaledJobs.audiomatch-fingerprint.resources.limits.memory | string | `"8Gi"` |  |
| scaledJobs.audiomatch-fingerprint.resources.requests.cpu | string | `"1"` |  |
| scaledJobs.audiomatch-fingerprint.resources.requests.memory | string | `"5500Mi"` |  |
| scaledJobs.compare-find-related.activeDeadlineSeconds | int | `3600` |  |
| scaledJobs.compare-find-related.enabled | bool | `true` |  |
| scaledJobs.compare-find-related.maxReplicaCount | int | `5` |  |
| scaledJobs.compare-find-related.queue | string | `"find_related_materials"` |  |
| scaledJobs.compare-find-related.resources.limits.cpu | string | `"750m"` |  |
| scaledJobs.compare-find-related.resources.limits.memory | string | `"2Gi"` |  |
| scaledJobs.compare-find-related.resources.requests.cpu | string | `"750m"` |  |
| scaledJobs.compare-find-related.resources.requests.memory | string | `"2Gi"` |  |
| scaledJobs.compare-relate.activeDeadlineSeconds | int | `14400` |  |
| scaledJobs.compare-relate.enabled | bool | `true` |  |
| scaledJobs.compare-relate.maxReplicaCount | int | `5` |  |
| scaledJobs.compare-relate.queue | string | `"relate_materials"` |  |
| scaledJobs.compare-relate.resources.limits.cpu | string | `"2"` |  |
| scaledJobs.compare-relate.resources.limits.memory | string | `"3Gi"` |  |
| scaledJobs.compare-relate.resources.requests.cpu | string | `"500m"` |  |
| scaledJobs.compare-relate.resources.requests.memory | string | `"3Gi"` |  |
| scaledJobs.comparison-longform-data-generation.activeDeadlineSeconds | int | `6600` |  |
| scaledJobs.comparison-longform-data-generation.enabled | bool | `true` |  |
| scaledJobs.comparison-longform-data-generation.maxReplicaCount | int | `6` |  |
| scaledJobs.comparison-longform-data-generation.queue | string | `"generate_grouped_comparison_result_data"` |  |
| scaledJobs.comparison-longform-data-generation.resources.limits.memory | string | `"3Gi"` |  |
| scaledJobs.comparison-longform-data-generation.resources.requests.cpu | string | `"1"` |  |
| scaledJobs.comparison-longform-data-generation.resources.requests.memory | string | `"3Gi"` |  |
| scaledJobs.detect.activeDeadlineSeconds | int | `3600` |  |
| scaledJobs.detect.enabled | bool | `true` |  |
| scaledJobs.detect.maxReplicaCount | int | `5` |  |
| scaledJobs.detect.queue | string | `"detect"` |  |
| scaledJobs.detect.resources.limits.cpu | string | `"750m"` |  |
| scaledJobs.detect.resources.limits.memory | string | `"2Gi"` |  |
| scaledJobs.detect.resources.requests.cpu | string | `"750m"` |  |
| scaledJobs.detect.resources.requests.memory | string | `"2Gi"` |  |
| scaledJobs.dv-matchcore.activeDeadlineSeconds | int | `7200` |  |
| scaledJobs.dv-matchcore.enabled | bool | `true` |  |
| scaledJobs.dv-matchcore.matchcoreThreads | int | `4` |  |
| scaledJobs.dv-matchcore.maxReplicaCount | int | `5` |  |
| scaledJobs.dv-matchcore.queue | string | `"dv_matchcore"` |  |
| scaledJobs.dv-matchcore.resources.limits.cpu | string | `"4"` |  |
| scaledJobs.dv-matchcore.resources.limits.ephemeral-storage | string | `"4Gi"` |  |
| scaledJobs.dv-matchcore.resources.limits.memory | string | `"2Gi"` |  |
| scaledJobs.dv-matchcore.resources.requests.cpu | string | `"2"` |  |
| scaledJobs.dv-matchcore.resources.requests.ephemeral-storage | string | `"1Gi"` |  |
| scaledJobs.dv-matchcore.resources.requests.memory | string | `"2Gi"` |  |
| scaledJobs.hd-matchcore.activeDeadlineSeconds | int | `7200` |  |
| scaledJobs.hd-matchcore.enabled | bool | `true` |  |
| scaledJobs.hd-matchcore.matchcoreThreads | int | `8` |  |
| scaledJobs.hd-matchcore.maxReplicaCount | int | `5` |  |
| scaledJobs.hd-matchcore.queue | string | `"hd_matchcore"` |  |
| scaledJobs.hd-matchcore.resources.limits.cpu | string | `"8"` |  |
| scaledJobs.hd-matchcore.resources.limits.ephemeral-storage | string | `"4Gi"` |  |
| scaledJobs.hd-matchcore.resources.limits.memory | string | `"3Gi"` |  |
| scaledJobs.hd-matchcore.resources.requests.cpu | string | `"5"` |  |
| scaledJobs.hd-matchcore.resources.requests.ephemeral-storage | string | `"1Gi"` |  |
| scaledJobs.hd-matchcore.resources.requests.memory | string | `"3Gi"` |  |
| scaledJobs.ingest-download-media.activeDeadlineSeconds | int | `5400` |  |
| scaledJobs.ingest-download-media.enabled | bool | `true` |  |
| scaledJobs.ingest-download-media.maxReplicaCount | int | `5` |  |
| scaledJobs.ingest-download-media.queue | string | `"download_media"` |  |
| scaledJobs.ingest-download-media.resources.limits.cpu | string | `"500m"` |  |
| scaledJobs.ingest-download-media.resources.limits.memory | string | `"820Mi"` |  |
| scaledJobs.ingest-download-media.resources.requests.cpu | string | `"500m"` |  |
| scaledJobs.ingest-download-media.resources.requests.memory | string | `"820Mi"` |  |
| scaledJobs.ingest-materials.activeDeadlineSeconds | int | `600` |  |
| scaledJobs.ingest-materials.enabled | bool | `true` |  |
| scaledJobs.ingest-materials.maxReplicaCount | int | `5` |  |
| scaledJobs.ingest-materials.queue | string | `"ingest_materials"` |  |
| scaledJobs.ingest-materials.resources.limits.cpu | string | `"500m"` |  |
| scaledJobs.ingest-materials.resources.limits.memory | string | `"820Mi"` |  |
| scaledJobs.ingest-materials.resources.requests.cpu | string | `"500m"` |  |
| scaledJobs.ingest-materials.resources.requests.memory | string | `"820Mi"` |  |
| scaledJobs.ingest-process-materials.activeDeadlineSeconds | int | `600` |  |
| scaledJobs.ingest-process-materials.enabled | bool | `true` |  |
| scaledJobs.ingest-process-materials.maxReplicaCount | int | `5` |  |
| scaledJobs.ingest-process-materials.queue | string | `"process_materials"` |  |
| scaledJobs.ingest-process-materials.resources.limits.cpu | string | `"500m"` |  |
| scaledJobs.ingest-process-materials.resources.limits.memory | string | `"820Mi"` |  |
| scaledJobs.ingest-process-materials.resources.requests.cpu | string | `"500m"` |  |
| scaledJobs.ingest-process-materials.resources.requests.memory | string | `"820Mi"` |  |
| scaledJobs.ingest-process-media.activeDeadlineSeconds | int | `600` |  |
| scaledJobs.ingest-process-media.enabled | bool | `true` |  |
| scaledJobs.ingest-process-media.maxReplicaCount | int | `5` |  |
| scaledJobs.ingest-process-media.queue | string | `"process_media"` |  |
| scaledJobs.ingest-process-media.resources.limits.cpu | string | `"500m"` |  |
| scaledJobs.ingest-process-media.resources.limits.memory | string | `"820Mi"` |  |
| scaledJobs.ingest-process-media.resources.requests.cpu | string | `"500m"` |  |
| scaledJobs.ingest-process-media.resources.requests.memory | string | `"820Mi"` |  |
| scaledJobs.ingest-process-qc.activeDeadlineSeconds | int | `3600` |  |
| scaledJobs.ingest-process-qc.enabled | bool | `true` |  |
| scaledJobs.ingest-process-qc.maxReplicaCount | int | `2` |  |
| scaledJobs.ingest-process-qc.queue | string | `"process_qc"` |  |
| scaledJobs.ingest-process-qc.resources.limits.cpu | string | `"4"` |  |
| scaledJobs.ingest-process-qc.resources.limits.memory | string | `"3Gi"` |  |
| scaledJobs.ingest-process-qc.resources.requests.cpu | string | `"2"` |  |
| scaledJobs.ingest-process-qc.resources.requests.memory | string | `"820Mi"` |  |
| scaledJobs.ingest-proxy-generate.activeDeadlineSeconds | int | `5400` |  |
| scaledJobs.ingest-proxy-generate.enabled | bool | `true` |  |
| scaledJobs.ingest-proxy-generate.maxReplicaCount | int | `5` |  |
| scaledJobs.ingest-proxy-generate.queue | string | `"proxy_generate_tasks"` |  |
| scaledJobs.ingest-proxy-generate.resources.limits.cpu | string | `"6"` |  |
| scaledJobs.ingest-proxy-generate.resources.limits.memory | string | `"4Gi"` |  |
| scaledJobs.ingest-proxy-generate.resources.requests.cpu | string | `"2"` |  |
| scaledJobs.ingest-proxy-generate.resources.requests.memory | string | `"1280Mi"` |  |
| scaledJobs.interlaced-matchcore.activeDeadlineSeconds | int | `7200` |  |
| scaledJobs.interlaced-matchcore.enabled | bool | `true` |  |
| scaledJobs.interlaced-matchcore.matchcoreThreads | int | `4` |  |
| scaledJobs.interlaced-matchcore.maxReplicaCount | int | `5` |  |
| scaledJobs.interlaced-matchcore.queue | string | `"interlaced_matchcore"` |  |
| scaledJobs.interlaced-matchcore.resources.limits.cpu | string | `"8"` |  |
| scaledJobs.interlaced-matchcore.resources.limits.ephemeral-storage | string | `"4Gi"` |  |
| scaledJobs.interlaced-matchcore.resources.limits.memory | string | `"2Gi"` |  |
| scaledJobs.interlaced-matchcore.resources.requests.cpu | string | `"6"` |  |
| scaledJobs.interlaced-matchcore.resources.requests.ephemeral-storage | string | `"1Gi"` |  |
| scaledJobs.interlaced-matchcore.resources.requests.memory | string | `"2Gi"` |  |
| scaledJobs.j2k-hd-matchcore.activeDeadlineSeconds | int | `14400` |  |
| scaledJobs.j2k-hd-matchcore.enabled | bool | `true` |  |
| scaledJobs.j2k-hd-matchcore.matchcoreThreads | int | `8` |  |
| scaledJobs.j2k-hd-matchcore.maxReplicaCount | int | `5` |  |
| scaledJobs.j2k-hd-matchcore.queue | string | `"j2k_hd_matchcore"` |  |
| scaledJobs.j2k-hd-matchcore.resources.limits.cpu | string | `"8"` |  |
| scaledJobs.j2k-hd-matchcore.resources.limits.ephemeral-storage | string | `"4Gi"` |  |
| scaledJobs.j2k-hd-matchcore.resources.limits.memory | string | `"2Gi"` |  |
| scaledJobs.j2k-hd-matchcore.resources.requests.cpu | string | `"8"` |  |
| scaledJobs.j2k-hd-matchcore.resources.requests.ephemeral-storage | string | `"1Gi"` |  |
| scaledJobs.j2k-hd-matchcore.resources.requests.memory | string | `"2Gi"` |  |
| scaledJobs.j2k-uhd-matchcore.activeDeadlineSeconds | int | `43200` |  |
| scaledJobs.j2k-uhd-matchcore.enabled | bool | `true` |  |
| scaledJobs.j2k-uhd-matchcore.matchcoreThreads | int | `12` |  |
| scaledJobs.j2k-uhd-matchcore.maxReplicaCount | int | `1` |  |
| scaledJobs.j2k-uhd-matchcore.queue | string | `"j2k_uhd_matchcore"` |  |
| scaledJobs.j2k-uhd-matchcore.resources.limits.cpu | string | `"12"` |  |
| scaledJobs.j2k-uhd-matchcore.resources.limits.ephemeral-storage | string | `"4Gi"` |  |
| scaledJobs.j2k-uhd-matchcore.resources.limits.memory | string | `"6Gi"` |  |
| scaledJobs.j2k-uhd-matchcore.resources.requests.cpu | string | `"12"` |  |
| scaledJobs.j2k-uhd-matchcore.resources.requests.ephemeral-storage | string | `"1Gi"` |  |
| scaledJobs.j2k-uhd-matchcore.resources.requests.memory | string | `"6Gi"` |  |
| scaledJobs.process-ai-tagging.activeDeadlineSeconds | int | `600` |  |
| scaledJobs.process-ai-tagging.enabled | bool | `true` |  |
| scaledJobs.process-ai-tagging.maxReplicaCount | int | `5` |  |
| scaledJobs.process-ai-tagging.queue | string | `"ai_tagging"` |  |
| scaledJobs.process-ai-tagging.resources.limits.cpu | string | `"750m"` |  |
| scaledJobs.process-ai-tagging.resources.limits.memory | string | `"2Gi"` |  |
| scaledJobs.process-ai-tagging.resources.requests.cpu | string | `"750m"` |  |
| scaledJobs.process-ai-tagging.resources.requests.memory | string | `"2Gi"` |  |
| scaledJobs.process-audio-insights.activeDeadlineSeconds | int | `600` |  |
| scaledJobs.process-audio-insights.enabled | bool | `true` |  |
| scaledJobs.process-audio-insights.maxReplicaCount | int | `5` |  |
| scaledJobs.process-audio-insights.queue | string | `"audio_insights"` |  |
| scaledJobs.process-audio-insights.resources.limits.cpu | string | `"750m"` |  |
| scaledJobs.process-audio-insights.resources.limits.memory | string | `"2Gi"` |  |
| scaledJobs.process-audio-insights.resources.requests.cpu | string | `"750m"` |  |
| scaledJobs.process-audio-insights.resources.requests.memory | string | `"2Gi"` |  |
| scaledJobs.process-complete-materials.activeDeadlineSeconds | int | `600` |  |
| scaledJobs.process-complete-materials.enabled | bool | `true` |  |
| scaledJobs.process-complete-materials.maxReplicaCount | int | `5` |  |
| scaledJobs.process-complete-materials.queue | string | `"complete_materials"` |  |
| scaledJobs.process-complete-materials.resources.limits.cpu | string | `"750m"` |  |
| scaledJobs.process-complete-materials.resources.limits.memory | string | `"2Gi"` |  |
| scaledJobs.process-complete-materials.resources.requests.cpu | string | `"750m"` |  |
| scaledJobs.process-complete-materials.resources.requests.memory | string | `"2Gi"` |  |
| scaledJobs.process-extract-frames.activeDeadlineSeconds | int | `5400` |  |
| scaledJobs.process-extract-frames.enabled | bool | `true` |  |
| scaledJobs.process-extract-frames.maxReplicaCount | int | `5` |  |
| scaledJobs.process-extract-frames.queue | string | `"video_match_frames_extract_frames_tasks"` |  |
| scaledJobs.process-extract-frames.resources.limits.cpu | string | `"3"` |  |
| scaledJobs.process-extract-frames.resources.limits.memory | string | `"1500Mi"` |  |
| scaledJobs.process-extract-frames.resources.requests.cpu | string | `"1"` |  |
| scaledJobs.process-extract-frames.resources.requests.memory | string | `"512Mi"` |  |
| scaledJobs.process-sbf.activeDeadlineSeconds | int | `600` |  |
| scaledJobs.process-sbf.enabled | bool | `true` |  |
| scaledJobs.process-sbf.maxReplicaCount | int | `5` |  |
| scaledJobs.process-sbf.queue | string | `"process_sbf"` |  |
| scaledJobs.process-sbf.resources.limits.cpu | string | `"750m"` |  |
| scaledJobs.process-sbf.resources.limits.memory | string | `"2Gi"` |  |
| scaledJobs.process-sbf.resources.requests.cpu | string | `"750m"` |  |
| scaledJobs.process-sbf.resources.requests.memory | string | `"2Gi"` |  |
| scaledJobs.process-unique-frames-create.activeDeadlineSeconds | int | `600` |  |
| scaledJobs.process-unique-frames-create.enabled | bool | `true` |  |
| scaledJobs.process-unique-frames-create.maxReplicaCount | int | `5` |  |
| scaledJobs.process-unique-frames-create.queue | string | `"video_unique_frames_create_tasks"` |  |
| scaledJobs.process-unique-frames-create.resources.limits.cpu | string | `"750m"` |  |
| scaledJobs.process-unique-frames-create.resources.limits.memory | string | `"2Gi"` |  |
| scaledJobs.process-unique-frames-create.resources.requests.cpu | string | `"750m"` |  |
| scaledJobs.process-unique-frames-create.resources.requests.memory | string | `"2Gi"` |  |
| scaledJobs.process-unique-frames-groups.activeDeadlineSeconds | int | `600` |  |
| scaledJobs.process-unique-frames-groups.enabled | bool | `true` |  |
| scaledJobs.process-unique-frames-groups.maxReplicaCount | int | `5` |  |
| scaledJobs.process-unique-frames-groups.queue | string | `"video_unique_frames_create_groups_tasks"` |  |
| scaledJobs.process-unique-frames-groups.resources.limits.cpu | string | `"750m"` |  |
| scaledJobs.process-unique-frames-groups.resources.limits.memory | string | `"2Gi"` |  |
| scaledJobs.process-unique-frames-groups.resources.requests.cpu | string | `"750m"` |  |
| scaledJobs.process-unique-frames-groups.resources.requests.memory | string | `"2Gi"` |  |
| scaledJobs.tiff-sequence-matchcore.activeDeadlineSeconds | int | `28800` |  |
| scaledJobs.tiff-sequence-matchcore.enabled | bool | `true` |  |
| scaledJobs.tiff-sequence-matchcore.imageSequence.bufferMegabytes | int | `640` |  |
| scaledJobs.tiff-sequence-matchcore.imageSequence.downloadThreads | int | `8` |  |
| scaledJobs.tiff-sequence-matchcore.matchcoreThreads | int | `8` |  |
| scaledJobs.tiff-sequence-matchcore.maxReplicaCount | int | `5` |  |
| scaledJobs.tiff-sequence-matchcore.queue | string | `"tiff_sequence_matchcore"` |  |
| scaledJobs.tiff-sequence-matchcore.resources.limits.cpu | string | `"8"` |  |
| scaledJobs.tiff-sequence-matchcore.resources.limits.ephemeral-storage | string | `"4Gi"` |  |
| scaledJobs.tiff-sequence-matchcore.resources.limits.memory | string | `"4Gi"` |  |
| scaledJobs.tiff-sequence-matchcore.resources.requests.cpu | string | `"4"` |  |
| scaledJobs.tiff-sequence-matchcore.resources.requests.ephemeral-storage | string | `"1Gi"` |  |
| scaledJobs.tiff-sequence-matchcore.resources.requests.memory | string | `"4Gi"` |  |
| scaledJobs.uhd-matchcore.activeDeadlineSeconds | int | `28800` |  |
| scaledJobs.uhd-matchcore.enabled | bool | `true` |  |
| scaledJobs.uhd-matchcore.matchcoreThreads | int | `8` |  |
| scaledJobs.uhd-matchcore.maxReplicaCount | int | `5` |  |
| scaledJobs.uhd-matchcore.queue | string | `"uhd_matchcore"` |  |
| scaledJobs.uhd-matchcore.resources.limits.cpu | string | `"8"` |  |
| scaledJobs.uhd-matchcore.resources.limits.ephemeral-storage | string | `"4Gi"` |  |
| scaledJobs.uhd-matchcore.resources.limits.memory | string | `"4Gi"` |  |
| scaledJobs.uhd-matchcore.resources.requests.cpu | string | `"6"` |  |
| scaledJobs.uhd-matchcore.resources.requests.ephemeral-storage | string | `"1Gi"` |  |
| scaledJobs.uhd-matchcore.resources.requests.memory | string | `"4Gi"` |  |
| scaledObjects.compare-pairs.concurrency | int | `2` |  |
| scaledObjects.compare-pairs.matchcoreThreads | int | `4` |  |
| scaledObjects.compare-pairs.maxReplicaCount | int | `10` |  |
| scaledObjects.compare-pairs.minReplicaCount | int | `0` |  |
| scaledObjects.compare-pairs.queues[0].name | string | `"compare_pairs"` |  |
| scaledObjects.compare-pairs.queues[0].priority | int | `1` |  |
| scaledObjects.compare-pairs.resources.limits.cpu | string | `"8"` |  |
| scaledObjects.compare-pairs.resources.limits.memory | string | `"2Gi"` |  |
| scaledObjects.compare-pairs.resources.requests.cpu | string | `"8"` |  |
| scaledObjects.compare-pairs.resources.requests.memory | string | `"2Gi"` |  |
| scaledObjects.compare-pairs.shutdownTimeout | int | `180` |  |
| scaledObjects.compare-pairs.targetQueryValue | int | `2` |  |
| scaledObjects.generic.concurrency | int | `10` |  |
| scaledObjects.generic.dbFollowerPoolSize | int | `10` |  |
| scaledObjects.generic.dbPoolSize | int | `10` |  |
| scaledObjects.generic.maxReplicaCount | int | `3` |  |
| scaledObjects.generic.minReplicaCount | int | `2` |  |
| scaledObjects.generic.pdb.enabled | bool | `true` |  |
| scaledObjects.generic.queues[0].name | string | `"default"` |  |
| scaledObjects.generic.queues[0].priority | int | `1` |  |
| scaledObjects.generic.queues[1].name | string | `"pipeline"` |  |
| scaledObjects.generic.queues[1].priority | int | `2` |  |
| scaledObjects.generic.queues[2].name | string | `"mailers"` |  |
| scaledObjects.generic.queues[2].priority | int | `3` |  |
| scaledObjects.generic.queues[3].name | string | `"active_storage_purge"` |  |
| scaledObjects.generic.queues[3].priority | int | `4` |  |
| scaledObjects.generic.queues[4].name | string | `"refresh_ingest_source_reports"` |  |
| scaledObjects.generic.queues[4].priority | int | `5` |  |
| scaledObjects.generic.resources.limits.cpu | string | `"300m"` |  |
| scaledObjects.generic.resources.limits.memory | string | `"1500Mi"` |  |
| scaledObjects.generic.resources.requests.cpu | string | `"300m"` |  |
| scaledObjects.generic.resources.requests.memory | string | `"300Mi"` |  |
| scaledObjects.generic.shutdownTimeout | int | `30` |  |
| secretKeys.secret.generate | bool | `false` |  |
| secretKeys.secret.name | string | `"api-secrets"` |  |
| securityContext.capabilities.drop[0] | string | `"ALL"` |  |
| securityContext.readOnlyRootFilesystem | bool | `true` |  |
| securityContext.runAsUser | int | `65532` |  |
| service.annotations | object | `{}` |  |
| service.port | int | `3000` |  |
| service.type | string | `"ClusterIP"` |  |
| serviceAccount.annotations | object | `{}` |  |
| serviceAccount.automount | bool | `true` |  |
| serviceAccount.create | bool | `true` |  |
| serviceAccount.name | string | `""` |  |
| smtp.enabled | bool | `false` |  |
| smtp.secret.name | string | `"smtp-secrets"` |  |
| snicketPort | string | `""` |  |
| snicketProtocol | string | `""` |  |
| storage.appStorage.location | string | `"/tmp/app_storage"` |  |
| storage.tmpStorage.enabled | bool | `true` |  |
| storage.tmpStorage.path | string | `"/tmp/app_tmp"` |  |
| tolerations | list | `[]` |  |
| volumeMounts | list | `[]` |  |
| volumes | list | `[]` |  |
| webServers.livenessProbe.timeoutSeconds | int | `5` |  |
| webServers.pdb.enabled | bool | `true` |  |
| webServers.port | int | `3000` |  |
| webServers.railsMaxThreads | int | `15` |  |
| webServers.readinessProbe.timeoutSeconds | int | `5` |  |
| webServers.replicas | int | `2` |  |
| webServers.resources.limits.memory | string | `"1536Mi"` |  |
| webServers.resources.requests.cpu | string | `"1"` |  |
| webServers.resources.requests.memory | string | `"1Gi"` |  |
