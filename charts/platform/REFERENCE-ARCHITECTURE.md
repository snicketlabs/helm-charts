# Reference architecture (AWS): before you install

Skip this page if you are not using the AWS
[reference architecture](https://github.com/snicketlabs/reference-architecture).

Complete these steps before installing the chart, then carry on with the
[install steps in the chart README](README.md#install-steps).

## 1. Deploy the Terraform reference architecture

Follow the two-stage apply in the reference architecture README. Once complete,
update your kubeconfig:

```bash
aws eks update-kubeconfig --region <your-region> --name <your-cluster-name>
```

## 2. Create the two manually-provisioned AWS Secrets Manager secrets

Terraform does not create these, and they must exist before the secrets are
synced:

```bash
# Honeybadger API key (provided to you by Snicket Labs). Create it even if you
# leave Honeybadger off: the secrets-configuration-aws syncer mounts it
# unconditionally and will not start without it.
# Store the key as a RAW string — not JSON. The SecretProviderClass copies this
# value verbatim into the HONEYBADGER_API_KEY environment variable, so a JSON
# wrapper would be sent to Honeybadger as the token and rejected.
aws secretsmanager create-secret \
  --name snicketlabs-honeybadger-secret \
  --region <your-region> \
  --secret-string 'hbp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx'

# Verify it stored as a bare string — expect 40 (or 41 if a trailing newline
# was added). A larger number means the JSON wrapper is still present.
aws secretsmanager get-secret-value \
  --secret-id snicketlabs-honeybadger-secret \
  --region <your-region> \
  --query SecretString --output text | wc -c

# Snicketlabs registry credentials (access token generated at https://deploy.snicketlabs.io/settings/access-tokens)
aws secretsmanager create-secret \
  --name snicketlabs-docker-secret \
  --region <your-region> \
  --secret-string '{"auths":{"registry.snicketlabs.io":{"password":"<your-access-token>"}}}'
```

## 3. Sync the secrets into the cluster

The reference architecture's `tf-dt-eks-secret-provider-classes` module installs
the `secrets-configuration-aws` chart for you, fed with the secret names from
Terraform's own outputs. If your Terraform includes that module, there is
nothing to do here.

If it does not, install the chart yourself, from your infrastructure directory:

```bash
helm repo add snicketlabs https://snicketlabs.github.io/helm-charts
helm repo update

helm install secrets-configuration snicketlabs/secrets-configuration-aws \
  -n snicketlabs --create-namespace \
  --set clusterName=$(terraform output -json eks_cluster_details | jq -r '.cluster_name') \
  --set apiSecretName=$(terraform output -raw api_secret_name) \
  --set rdsPgSecretName=$(terraform output -raw rds_pg_secret_name) \
  --set userSecretName=$(terraform output -raw user_secret_name) \
  --set secretStoreRoleArn=$(terraform output -raw secret_store_role_arn) \
  --set redis.enabled=false
```

`redis.enabled=false` is only needed on chart 0.3.0 and earlier, where it
defaults to on; from 0.4.0 the chart has no Redis and ignores it.

The chart creates these Kubernetes Secrets in the release namespace:

| Secret | Holds |
|---|---|
| `postgres-credentials` | Database `username`, `password`, `host`, `port` and `db_name` |
| `api-secrets` | The application's API secrets |
| `owning-user-credentials` | The initial user's password |
| `honeybadger-api-key` | The Honeybadger API key |
| `dockerconfig` | The image pull secret for `registry.snicketlabs.io` |

They are written by the chart's syncer pod, which exists only to mount the CSI
volumes and force the driver to write them. They will not appear in
`kubectl get secrets` until that pod is running, so it needs schedulable
compute. If it is later scaled to zero, rotations in Secrets Manager stop
propagating.

The values to point the chart at these Secrets are in
[Image pull secrets](README.md#image-pull-secrets) and
[Providing the database password](README.md#providing-the-database-password).

## Checklist

- [ ] Terraform reference architecture deployed (two-stage apply complete)
- [ ] kubeconfig updated (`aws eks update-kubeconfig`)
- [ ] `snicketlabs-honeybadger-secret` created in AWS Secrets Manager (required by `secrets-configuration-aws` even with Honeybadger off)
- [ ] `snicketlabs-docker-secret` created in AWS Secrets Manager
- [ ] Kubernetes secrets synced from AWS Secrets Manager — automatic with the reference architecture, otherwise install `secrets-configuration-aws` yourself
