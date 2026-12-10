# Upload API Workload (`apps/upload-api/`)

A stateful **Archive Ingestion & Storage Vault** workload deployed as a Kubernetes **`StatefulSet`** with a **`10Gi` PersistentVolumeClaim (`volumeClaimTemplates`)**, RBAC `RoleBinding`, and optional **GDC Object Storage (S3)** bucket replication.

## Architecture

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                     StatefulSet Pod: upload-api-0 (UID 1000)            │
│                                                                         │
│  Client HTTP :8080 ──► Gunicorn + Flask Archive Service (main.py)       │
│                         ├─► /uploads   10Gi PVC (standard-rwo)          │
│                         └─► Boto3 S3   Optional GDC Object Storage Sync │
└─────────────────────────────────────────────────────────────────────────┘
```

- **Kubernetes Kind**: `StatefulSet` (`serviceName: upload-api`, 1 replica) + `ClusterIP` `Service` (`80 -> 8080`) + `RoleBinding` (`readwrite-all-buckets`).
- **Dynamic Block Storage (`volumeClaimTemplates`)**:
  - Automatically provisions `PersistentVolumeClaim` `data-upload-api-0` (`10Gi`, `ReadWriteOnce`, `storageClassName: standard-rwo`) mounted at `/uploads`.
  - Persists uploaded `.zip`, `.tar`, `.gz`, and `.tgz` archives via `POST /upload` (or generated via the Web UI at `GET /`) across pod restarts with MD5 and SHA-256 verification.
- **Object Storage Replication**: Optionally replicates uploaded objects to S3-compatible GDC Object Storage via Boto3 when bucket credentials are configured.
- **Kustomize `replacements`**: Substitutes `IMAGE`, `BUCKET_NAME`, and `STORAGE_ENDPOINT` from `upload-api-config` into `StatefulSet/upload-api` and `PLATFORM_ADMIN` into `RoleBinding/readwrite-all-buckets`.

## Build & Deploy

```bash
# Step 1: Build image and push to Harbor / Artifact Registry
python3 scripts/build_and_push.py -a upload-api

# Step 2: Integrate manifests into your GitLab project repo and push
python3 scripts/push_manifests.py -a upload-api
```
