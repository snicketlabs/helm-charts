# Troubleshooting

Problems you may hit installing or upgrading the chart, and how to fix them. For
problems with the bundled monitoring (Grafana, Prometheus, Loki), see
[Monitoring troubleshooting](MONITORING.md#troubleshooting).

## Common install problems

- **Image pull errors.** Check that `imagePullSecrets` names a Secret that
  exists in the release namespace, and that the image tag is valid. See
  [Image pull secrets](README.md#image-pull-secrets).
- **Pods stuck in `CreateContainerConfigError`.** A Secret the pods read does
  not exist yet: usually `postgres-credentials`, `api-secrets`,
  `owning-user-credentials`, or `honeybadger-api-key` when Honeybadger is on.
  Create it, or check that your secret sync is running.
- **Database connection errors.** Check the database's security groups or
  firewall, and the values in the database Secret.
- **Ingress errors.** Check that the ALB controller is installed and the
  certificate ARN is correct.
- **Storage errors and evicted fingerprinting jobs.** Scratch is an `emptyDir`
  on the node. Check node disk pressure and the tier's `ephemeral-storage`
  limit. See [Scratch storage](STORAGE.md#scratch-storage-tmp).

## Resetting the initial password

To reset the initial user's password from the command line, run the Rails
runner on the web pod. These commands assume the release name `platform` and the
namespace `snicketlabs`; change them, and the email, to match your install.

```bash
kubectl exec -n snicketlabs deployment/web-platform -- bin/rails runner \
  "u = User.find_by(email: 'admin@yourcompany.com'); \
   new_pass = 'YourNewPassword123!'; \
   u.update!(password: new_pass, password_confirmation: new_pass); \
   puts 'Password reset for ' + u.email"
```

To set it back to the value in the Kubernetes Secret, for example after rotating
it in AWS Secrets Manager:

```bash
NEW_PASS=$(kubectl get secret owning-user-credentials -n snicketlabs -o jsonpath='{.data.password}' | base64 -d)
kubectl exec -n snicketlabs deployment/web-platform -- bin/rails runner \
  "u = User.find_by(email: 'admin@yourcompany.com'); \
   u.update!(password: '$NEW_PASS', password_confirmation: '$NEW_PASS'); \
   puts 'Password reset for ' + u.email"
```

## Upgrades and field conflicts

If an upgrade fails with an error like this, the cause is KEDA, not your values:

```text
Upgrade "platform" failed: conflict occurred while applying object
<name> keda.sh/v1alpha1, Kind=ScaledJob: Apply failed with 4 conflicts:
conflict with "keda" using keda.sh/v1alpha1:
  .spec.jobTargetRef.template.spec.containers[name="good-job"].resources.limits.cpu
```

Helm 4 applies releases with server-side apply, which tracks which component
owns each field. KEDA's operator writes ScaledJobs back with a full-object
update, and where its serialisation of a field differs from what Helm sent, it
takes ownership of that field. Helm's next upgrade then finds it no longer owns
what it is trying to set, and stops.

A first install is never affected, because KEDA has not yet reconciled the
object. The failure appears on the second and later upgrades, which makes it
look intermittent.

**To recover, re-run the upgrade with `--force-conflicts`:**

```bash
helm upgrade platform ... --force-conflicts
```

This returns ownership of the contested fields to Helm and the upgrade
proceeds. It is safe here: it asserts the values from your chart and values
files, which is what you intended to deploy.

If you deploy through Distr, there is no flag to pass: tick **Force Conflicts** on
the deployment before selecting **Update**.

The owner named in the error is not always `keda`. Deploying through Distr, it is
usually `controller`, the agent's own field manager, and the fields are whichever
ones your values change — a `maxReplicaCount` you raised, a secret mount you
repointed. The cause and the fix are the same either way.

The most common trigger is a resource quantity written in a form the Kubernetes
API server rewrites when it stores the object, such as `4096Mi` (stored as
`4Gi`). The chart's own values avoid these forms, and `values.schema.json`
rejects the ones it can detect, but `4096Mi` is indistinguishable from a valid
`4095Mi` by pattern alone. If you set your own `resources` values, prefer the
largest binary suffix that divides exactly — `4Gi` rather than `4096Mi`, `750m`
rather than `0.75`.

This is a known upstream issue in KEDA
([kedacore/keda#7306](https://github.com/kedacore/keda/issues/7306)) and is not
specific to this chart.
