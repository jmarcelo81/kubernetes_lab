# Harbor

## 1. What it is

Private container registry with image vulnerability scanning (Trivy).

## 2. Facts

- **Chart:** harbor 1.19.1 (`helm.goharbor.io`)
- **Namespace:** `harbor`
- **URL:** harbor.jmarcelocarvalho.com (LAN only)
- **Storage:** registry 60Gi, database 10Gi, redis 5Gi, trivy 5Gi, job log 1Gi (local-path)
- **TLS:** Traefik + cert-manager (`letsencrypt-cloudflare`, DNS-01)
- **Secrets:** Vault `secret/harbor/admin-password` (key `password`)

## 3. Design

Two Applications in `apps/harbor.yaml`: `harbor-secrets` (wave -1) creates the namespace and `harbor-credentials` Secret; `harbor` (wave 1) installs the chart with internal database and Redis.

CI pushes to the `library` project with the robot account `robot$jenkins` (stored at `secret/jenkins/harbor`).

## 4. Deploy and verify

```bash
vault kv put secret/harbor/admin-password password='<password>'
kubectl -n argocd get app harbor-secrets harbor
kubectl -n harbor get pods,pvc,externalsecret,certificate
docker login harbor.jmarcelocarvalho.com
```

## 5. Gotchas

- **Two owners for one certificate.** A hand-written Certificate and the Ingress annotation both claimed `harbor-tls`, causing permanent OutOfSync. Keep only the annotation.
- **Let's Encrypt rate limit:** 5 duplicate certificates per week. Don't delete certificates repeatedly while debugging.
- **Robot names contain `$`.** Single-quote them in the shell.
- **Known issue:** the internal database password is written in plain text in `apps/harbor.yaml`. On a rebuild, source it from Vault with `database.internal` existing-secret support, or an external Postgres, and use a new password.

## 6. Backup before teardown

Images can be rebuilt. To keep any that can't, `docker pull` and `docker save` them.
