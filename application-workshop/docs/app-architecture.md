# Application & Manifest Architecture

This document provides an overview of how workloads are structured under [`apps/`](../apps/) and integrated into dedicated GitLab project repositories managed by ArgoCD. Individual workload architectures live in their respective application READMEs linked below.

---

## 1. Multi-Workload & Multi-Image Repository Structure

Inside `application-workshop/apps/`, each workload contains its service directory (or directories) with a `Dockerfile` alongside a `manifests/` folder:

```text
apps/
├── translate-api/                  # Multi-Image Stateless Workload (2 Dockerfiles)
│   ├── frontend/                   # Service 1: React 19 SPA + Nginx (Dockerfile -> frontend:<tag>)
│   ├── api/                        # Service 2: Python Flask API (Dockerfile -> api:<tag>)
│   └── manifests/                  # Deployment (2 containers), Service, ConfigMap & Secret overlays
└── upload-api/                     # Single-Image Stateful Storage Workload (1 Dockerfile)
    ├── app/                        # Flask + Boto3 Archive Vault (Dockerfile -> upload-api:<tag>)
    └── manifests/                  # StatefulSet, 10Gi PVC, Service & RoleBinding overlays
```

`scripts/build_and_push.py` searches `apps/<app-name>/` recursively for `Dockerfile`s:
- Service subfolders (`frontend/Dockerfile`, `api/Dockerfile`) implicitly build `<service>:<tag>` (`frontend:<tag>`, `api:<tag>`) and populate `IMAGE_FRONTEND` and `IMAGE_API` in `base/app.properties`.
- A single `app/Dockerfile` builds `<app-name>:<tag>` (`upload-api:<tag>`) and populates `IMAGE` (and `IMAGE_UPLOAD_API`) in `base/app.properties`.

When `scripts/push_manifests.py` ships a workload into its dedicated GitLab project repository (`<group>/<project>.git` created in `gitops-workshop`), the GitLab repository holds **only** the declarative manifests:

```text
<group>/<project>.git
├── README.md
└── manifests/
    ├── kustomization.yaml          # Watched by <project>-apps in ArgoCD
    ├── project.yaml                # AppProject created by gitops-workshop
    ├── <app-name>-app.yaml         # ArgoCD Application -> manifests/<app-name>/overlays/{gdc,gcp}
    └── <app-name>/
        ├── base/                   # Deployment/StatefulSet, Service, Kustomize generators
        └── overlays/{gdc,gcp}/     # Environment-specific Kustomize overlays
```

---

## 2. Reference Workloads

| Workload | Pattern | Images | Architecture & Usage |
| :--- | :--- | :--- | :--- |
| **`translate-api`** | Multi-container stateless `Deployment` + `ClusterIP` `Service` | `frontend:<tag>`, `api:<tag>` | [`apps/translate-api/README.md`](../apps/translate-api/README.md) |
| **`upload-api`** | Single-container stateful `StatefulSet` + `10Gi` PVC + optional S3 replication | `upload-api:<tag>` | [`apps/upload-api/README.md`](../apps/upload-api/README.md) |
