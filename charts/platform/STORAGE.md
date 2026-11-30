# Storage

Where Platform keeps its files: the S3 buckets it reads and writes, S3-compatible
object stores for clusters outside AWS, and the scratch space each pod uses. The
required settings are in [the chart README](README.md#storage); this page has the
detail and the less common setups.

## S3-compatible primary storage (non-AWS)

By default Platform uses AWS S3 for its primary storage (thumbnails, proxy
videos, and other artifacts), authenticated via IRSA. If you are running
on-premises or on a cloud that provides an S3-compatible object store (e.g. Ceph
RGW, MinIO, GCS S3-interop), you can point Platform at that instead.

Configure the following `s3` values in your values file. Each value sets a
corresponding environment variable that the application reads at runtime:

| Value | Env var set | Required | Description |
|---|---|---|---|
| `s3.primaryBucket` | `S3_PRIMARY_BUCKET` | Yes | Name of the bucket to use for primary storage |
| `s3.region` | `COMPATIBLE_S3_REGION`, `AWS_REGION` | No | Region string — most non-AWS stores ignore this, but the SDK requires it (default: `us-east-1`) |
| `s3.compatibleEndpoint` | `COMPATIBLE_ENDPOINT_URL_S3` | Yes | Full URL of the S3-compatible endpoint that pods use for all S3 operations (e.g. `http://my-ceph-rgw:80`) |
| `s3.compatiblePublicEndpoint` | `COMPATIBLE_PUBLIC_ENDPOINT_URL_S3` | No | Browser-reachable URL for the same store, when it differs from `s3.compatibleEndpoint` (see below) |
| `s3.compatibleCredentialsSecret` | — | Yes | Name of a Kubernetes Secret containing HMAC credentials (sets `COMPATIBLE_S3_ACCESS_KEY` / `COMPATIBLE_S3_SECRET_KEY`) |
| `s3.compatibleAccessKeyField` | — | No | Key name within `compatibleCredentialsSecret` for the access key ID (default: `access_key_id`) |
| `s3.compatibleSecretKeyField` | — | No | Key name within `compatibleCredentialsSecret` for the secret access key (default: `secret_access_key`) |
| `s3.compatibleForcePathStyle` | `COMPATIBLE_S3_FORCE_PATH_STYLE` | No | Use path-style S3 URLs — `"true"` or `"false"` (default: `"true"`). Required by Ceph, MinIO, and GCS S3 interop. Only set to `"false"` if your store explicitly uses virtual-hosted style URLs. |

These values only take effect when `s3.compatibleEndpoint` is set. When it is
not set, Platform falls back to AWS S3 via IRSA with no static credentials
required.

### GCS (Google Cloud Storage S3-interop) example

```yaml
s3:
  primaryBucket: my-gcs-bucket-name
  region: "auto"
  compatibleEndpoint: "https://storage.googleapis.com"
  compatibleCredentialsSecret: gcs-hmac-credentials   # Secret with keys access_key_id / secret_access_key
```

GCS S3-interop uses a single endpoint reachable from both pods and browsers, so
`compatiblePublicEndpoint` is not required.

### Ceph / MinIO (in-cluster) example

```yaml
s3:
  primaryBucket: my-bucket-name
  region: "us-east-1"
  compatibleEndpoint: "http://my-object-store.internal:80"
  compatibleCredentialsSecret: my-s3-credentials   # Secret with keys access_key_id / secret_access_key
```

If your credentials Secret uses different key names (e.g. a Rook OBC-created
Secret uses `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY`), override them:

```yaml
s3:
  primaryBucket: my-bucket-name
  region: "us-east-1"
  compatibleEndpoint: "http://rook-ceph-rgw.rook-ceph.svc:80"
  compatibleCredentialsSecret: my-obc-secret
  compatibleAccessKeyField: "AWS_ACCESS_KEY_ID"
  compatibleSecretKeyField: "AWS_SECRET_ACCESS_KEY"
```

### Split internal/external endpoint (`s3.compatiblePublicEndpoint`)

If the endpoint pods use to reach your object store is not reachable from
browsers (for example a Ceph RGW exposed only as a Kubernetes ClusterIP
service), presigned URLs embedded in page responses will fail in the browser.

Set `s3.compatiblePublicEndpoint` to a URL that browsers can reach (for example
a MetalLB LoadBalancer IP or a hostname routable over VPN). Platform will
continue using `s3.compatibleEndpoint` for all pod-to-S3 operations and will use
`s3.compatiblePublicEndpoint` only when generating presigned URLs returned to
clients.

```yaml
s3:
  primaryBucket: my-bucket-name
  compatibleEndpoint: "http://rook-ceph-rgw-ceph-objectstore.rook-ceph.svc:80"  # internal ClusterIP
  compatiblePublicEndpoint: "http://10.35.7.108"  # MetalLB LoadBalancer IP, reachable from browsers
  compatibleCredentialsSecret: my-s3-credentials
```

If `COMPATIBLE_PUBLIC_ENDPOINT_URL_S3` is not set, presigned URLs use the same
host as `COMPATIBLE_ENDPOINT_URL_S3`. This is correct for any setup where the
object store endpoint is already reachable from browsers.

### Alternatives to the split endpoint

`COMPATIBLE_PUBLIC_ENDPOINT_URL_S3` is only needed when your primary
S3-compatible store is deployed inside the cluster (or otherwise has a different
address for pods than for browser clients). This is typical of in-cluster Ceph
RGW, MinIO, or similar stores exposed only via a ClusterIP service. If your
object store already has a single address reachable from both pods and browsers
— for example, an external MinIO instance or a managed S3-compatible service —
you can omit `COMPATIBLE_PUBLIC_ENDPOINT_URL_S3` entirely.

Where a split is unavoidable, the following infrastructure options let you
collapse it to a single address, which is preferable because the split-endpoint
path patches Rails' presigned URL generation and could be affected by future
Rails upgrades.

**Option A — Use the LoadBalancer IP for everything (simplest)**

If you are already exposing your object store via a LoadBalancer (e.g. MetalLB),
set `s3.compatibleEndpoint` to that IP and omit `s3.compatiblePublicEndpoint`:

```yaml
s3:
  compatibleEndpoint: "http://10.35.7.108"   # LoadBalancer IP — reachable from both pods and browsers
```

Pod traffic to the LoadBalancer IP is typically handled by kube-proxy DNAT rules
without leaving the cluster. Verify this works on your CNI before relying on it
— on some configurations traffic will physically hairpin out of the cluster and
back in, which adds latency but still works.

**Option B — DNS split-horizon**

Configure a single hostname (e.g. `s3.cluster.example.com`) that resolves to the
object store's ClusterIP internally (via a CoreDNS override) and to the
LoadBalancer IP externally (via VPN or external DNS). Both pods and browsers use
the same hostname; no split endpoint config is needed. This avoids any hairpin
and is the most efficient option, but requires coordinating cluster DNS and
external/VPN DNS.

**Option C — Ingress with a real hostname and TLS**

Put an NGINX or Traefik ingress in front of your object store, backed by a DNS
record and TLS certificate. Both pods and browsers use
`https://s3.customer.example.com`. This is the most robust long-term option and
is recommended if your deployment already has a working ingress controller and
certificate management.

### What breaks if COMPATIBLE_PUBLIC_ENDPOINT_URL_S3 is misconfigured

Only operations that send a presigned URL to a browser are affected:

- **Manual file upload via the UI** — fails with a CORS or DNS error (browser cannot PUT to the presigned URL)
- **Video and media playback in the UI** — fails to load (presigned GET URL contains the wrong host)

Operations that are unaffected (all server-side, no presigned URLs sent to browsers):

- API material creation via `media.url` — the server fetches the file directly, no presigned URL involved
- Ingest source scanning and auto-ingest
- All other background processing

Customers who create materials exclusively via the API (providing a source URL
rather than uploading a file) do not need `COMPATIBLE_PUBLIC_ENDPOINT_URL_S3`
and are unaffected if it is absent or misconfigured.

## Bucket CORS configuration

Platform uploads files directly from the browser to the object store using
presigned PUT URLs. The bucket must have a CORS policy that allows requests from
the Platform domain, otherwise uploads will fail with a 403 CORS error.

Set the CORS policy using the AWS CLI (or any S3-compatible client) against your
public endpoint, replacing `https://snicketlabs.example.com` with your `domain`
value:

```bash
aws s3api put-bucket-cors \
  --endpoint-url <your-s3.compatiblePublicEndpoint-or-s3.compatibleEndpoint> \
  --bucket <your-bucket-name> \
  --region <your-region> \
  --cors-configuration '{
    "CORSRules": [{
      "AllowedOrigins": ["https://snicketlabs.example.com"],
      "AllowedMethods": ["GET", "PUT", "POST", "DELETE", "HEAD"],
      "AllowedHeaders": ["*"],
      "ExposeHeaders": ["ETag"],
      "MaxAgeSeconds": 3000
    }]
  }'
```

This only needs to be run once per bucket. It persists in the object store
independently of Helm deployments, but must be re-applied if the bucket is
recreated.

> AWS S3 users on the reference architecture: configure CORS through its
> Terraform rather than the CLI.

## Optional content via S3-compatible API

Content to ingest can come from any S3-compatible endpoint. Enter the static
access key and secret for it in Platform's web interface.

### Credentials via AWS IAM with Kubernetes service account (IRSA)

For content in AWS S3 buckets, Platform can use the same IRSA role as for its
primary bucket instead of static keys. See [Storage](README.md#storage) for the
service account annotation.

## Scratch storage (/tmp)

Source media is normally not copied to local disk, so scratch space does **not**
need to scale with the size of your content. Fingerprinting reads video files
in place from a presigned URL. Image sequences (TIFF) are the one source the
application downloads itself, and it streams the frames through a pipe rather
than staging the sequence on disk.

Reading in place needs a presigned **HTTPS** URL. Where your object store
cannot issue one, the application downloads the source instead and works from
that copy, which does scale with content size. AWS S3 always issues them; an
S3-compatible store may not, or may be configured on plain HTTP. If you are
using one, see
[S3-compatible primary storage](#s3-compatible-primary-storage-non-aws) and size
scratch accordingly.

Pods run with a read-only root filesystem, and the only writable path is `/tmp`,
a disk-backed `emptyDir` on the node. The application works in two directories
under it, both of which must stay inside `/tmp`:

| Value | Default | Holds |
|---|---|---|
| `storage.tmpStorage.path` | `/tmp/app_tmp` | Temporary files for a single step — decoding video, encoding the proxy. Removed when that step finishes. |
| `storage.appStorage.location` | `/tmp/app_storage` | Files kept for the length of an ingest — extracted audio, generated proxies, extracted frames, and a downloaded source where one is needed. Removed when the ingest finishes. |

They are separate so that disk use can be attributed to one or the other, but
they share the same `/tmp` volume, so a `sizeLimit` set there covers both.

Each pod keeps its own copy of these files and cleans them up when the ingest
ends. Nothing is shared between pods, and the application is told so — a shared
filesystem is not supported here, so there is no value to set.

Proxy encoding uses this space, and at the default settings (640x360, 20 fps)
takes up to about 1GB per 2.5 hours of content. Each fingerprinting scaledJob
(the `*-matchcore` tiers) requests `ephemeral-storage: 1Gi`, so the scheduler
reserves node disk for it, and is capped at `4Gi`, so a job that overruns is
evicted rather than filling the node.

The 4Gi cap is enough for sources up to about 10 hours long. If you ingest longer
content, raise the tier's `ephemeral-storage` limit, or long ingests will be
evicted part-way through.

When sizing node root volumes, allow up to 4Gi for each fingerprinting job that
can run on the node at once, plus images and logs. Other workers also use
`/tmp`, but they carry no `ephemeral-storage` request, so leave headroom above
that figure. You do not need hundreds of gigabytes of scratch.

The `/tmp` volume has no size limit by default. You can set one, but the per-job
`ephemeral-storage` limits are the better control:

```yaml
storage:
  tmpStorage:
    enabled: true
    path: /tmp/app_tmp   # must be under /tmp
    # sizeLimit: 20Gi    # covers appStorage.location as well
  appStorage:
    location: /tmp/app_storage   # must be under /tmp
```

Do not set `tmpStorage.enabled: false` or mount your own volume over `/tmp`. The
chart still installs, but every pod then fails at runtime because the
application has nowhere to write.

The platform image's entrypoint script sets the permissions on these `emptyDir`
volumes, so there is nothing to configure for that.
