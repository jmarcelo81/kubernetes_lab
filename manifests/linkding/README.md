# Linkding

## 1. What it is

Linkding is a self-hosted bookmark manager. The goal is a clean, searchable, tag-based 
archive of useful links — documentation, tools, references — that lives on my own
infrastructure rather than a third-party service.

## 2. Facts

- **Image:** `sissbruecker/linkding:1.45.0-alpine`
- **Deployment:** Raw manifests managed by ArgoCD (app-of-apps, wave 1)
- **Namespace:** `linkding`
- **URL:** links.jmarcelocarvalho.com
- **Storage:** 2Gi local-path PVC (SQLite database + bookmark archive snapshots)
- **Node:** no nodeSelector — schedules on any available worker
- **Ingress:** Traefik + cert-manager (letsencrypt-cloudflare)
- **Exposure:** public (login required — no anonymous read access)

## 3. Deployment mode and design

Linkding is a lightweight Django app backed by SQLite. No external database dependency —
the entire state lives in a single PVC, which keeps backup and restore straightforward.

Replicas are locked to 1 and the rollout strategy is `Recreate`. This is intentional and
must not be changed: SQLite plus a `ReadWriteOnce` local-path volume cannot be safely shared
across multiple pods.

The superuser password is injected via a Kubernetes Secret (`linkding-superuser`) referenced
in the deployment env. That secret is **not** in the manifest file and **not** committed to
git — it must be created manually before applying the manifest (see section 4).

The superuser password lives in Vault at `secret/linkding` (key: `password`). An ExternalSecret
in the `linkding` namespace watches that path via the `vault-backend` ClusterSecretStore and
renders a native Kubernetes Secret (`linkding-superuser`) which the deployment mounts via `envFrom`.
Nothing sensitive is committed to Git.

## 4. Deployment steps

This service is fully managed by ArgoCD. There are no manual `kubectl apply`
or `kubectl create secret` steps — that pattern is documented here only for
historical reference (see section 5D).

To deploy or update:

1. Edit manifests under `manifests/linkding/` on a feature branch
2. Open a PR against `main`
3. On merge, the root app-of-apps picks up `apps/linkding.yaml` and syncs

To verify the deployment:

```bash
kubectl -n argocd get app linkding
kubectl -n linkding get pod,pvc,ingress,externalsecret
kubectl -n linkding get certificate
curl -I https://links.jmarcelocarvalho.com
```

To rotate the superuser password: update the value in Vault at
`secret/linkding`, then restart the deployment so the pod re-reads the env
(`kubectl -n linkding rollout restart deployment linkding`). ESO refreshes
the K8s Secret on its own interval (default 1h), but the pod won't pick up
env changes without a restart.

## 5. Gotchas

- **Fresh volume means a fresh database.** Populate the Vault path before deploying.
- **One Application, no sync waves.** The pod may wait briefly until ESO creates the Secret.
- **Migrated from `kubectl apply` to GitOps** on 2026-07-28.

## 6. Access model
Publicly exposed via Traefik ingress (HTTPS). Login is required to access
bookmarks — there is no anonymous read mode. The superuser account is
`marcelo`, password stored in Vault at `secret/linkding`.

## 7. What's next
- Set up automated PVC backup for the SQLite database (candidate for Velero once installed)
- Explore the Linkding browser extension for faster bookmarking
- Evaluate enabling Wayback Machine snapshot archiving (would require bumping PVC size)
