# ArgoCD + GitOps Foundation

## 1. What it is

The GitOps delivery layer of the cluster: a merge to `main` becomes a cluster state change. ArgoCD owns in-cluster application state. Terraform (`terraform/vault/`) owns the Vault Kubernetes auth backend, which would otherwise be configured by hand.

## 2. Facts

- **Chart:** argo-cd 10.1.2 (Argo CD v3.4.4), installed with Helm by hand
- **Namespace:** `argocd`
- **URL:** argocd.jmarcelocarvalho.com (LAN only)
- **Node:** `kubecp`
- **TLS:** Traefik + cert-manager (`letsencrypt-cloudflare`, DNS-01); `server.insecure: true` so Traefik terminates TLS
- **Metrics:** ServiceMonitors enabled for all components

## 3. Design

**App-of-apps.** `bootstrap/root-app.yaml` is the one Application applied by hand. It watches `apps/` with prune and self-heal on. Adding a service is one file plus a merge.

**Hand-applied forever:** ArgoCD and Vault, because everything else depends on them.

**Secret chain:** Vault → External Secrets Operator (ESO) → native Kubernetes Secret, through the `vault-backend` ClusterSecretStore.

**Sync waves:** `-2` ESO operator and CRDs, `-1` ClusterSecretStore and most app secrets, `0`/`1` workloads.

**Platform apps managed here:** cert-manager v1.16.2 (Cloudflare token via ESO), External Secrets 2.7.0, Argo CD Image Updater 0.12.3 (Harbor polling, Git write-back credentials via ESO), Homepage.

**CI/CD loop:** Jenkins → Kaniko → Harbor → Image Updater → Git write-back → rollout. It was validated end to end with a separate test app; that app's Application is not in `apps/` today.

## 4. Deploy and verify

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm install argocd argo/argo-cd --version 10.1.2 -n argocd --create-namespace -f argocd/values.yaml
# Vault must be installed, unsealed and configured first (see vault/README.md)
kubectl apply -f bootstrap/root-app.yaml
kubectl -n argocd get applications
```

## 5. Gotchas

- **Vault mount is `secret`, not `kv`.** With the wrong path, Kubernetes auth succeeds and every read fails with permission denied.
- **A sealed Vault stops secret syncs, not running pods.** Unseal (3 of 5 keys), then `kubectl -n external-secrets rollout restart deployment external-secrets`.
- **Guard secrets by location, not filename.** A `*secret*.yaml` ignore rule hides ExternalSecret manifests that hold only references.
- **Committed is not deployed.** ArgoCD reads `origin/main` on a poll of about 3 minutes. Force it with `kubectl -n argocd annotate application <name> argocd.argoproj.io/refresh=hard --overwrite`.
- **Empty `kustomize: {}`** in an Application causes permanent OutOfSync.
- **Server-side defaults** that cause OutOfSync are best written explicitly in Git rather than hidden with `ignoreDifferences`.
- **`volumeClaimTemplates` are immutable.** Delete the StatefulSet with `--cascade=orphan`, then let Argo recreate it.

## 6. Backup before teardown

Nothing to copy: the state is in Git. **Do not delete the `root` Application.** Apps with `resources-finalizer` cascade-delete their resources, including volumes.
