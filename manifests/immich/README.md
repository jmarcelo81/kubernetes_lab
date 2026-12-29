# Immich

## 1. What it is

Self-hosted photo and video library. This allow the user to keep their photos and videos on a private server. 

## 2. Facts

- **Chart:** immich 0.12.0 (`immich-app.github.io/immich-charts`)
- **Database:** `ghcr.io/immich-app/postgres:16-vectorchord0.5.3-pgvector0.8.1`, own StatefulSet (`manifests/immich-postgres/`)
- **Cache:** Valkey, chart-managed
- **Namespace:** `immich`
- **URL:** immich.jmarcelocarvalho.com
- **Storage:** library 50Gi, database 20Gi, ML cache 10Gi (local-path)
- **Node:** `kube001` (16GB, for machine learning)
- **TLS:** Traefik + cert-manager (`letsencrypt-cloudflare`, DNS-01)
- **Secrets:** Vault `secret/immich/database` (`password`), `secret/immich/jwt` (`secret`)

## 3. Design

| Wave | Application | Does |
| --- | --- | --- |
| -1 | `immich-secrets` | namespace, ExternalSecret, library PVC |
| 0 | `immich-postgres` | headless Service, VectorChord init SQL, StatefulSet |
| 1 | `immich` | server, machine learning, Valkey |

The library PVC is declared outside the chart, so it can move to NFS without touching chart values.

## 4. Deploy and verify

```bash
kubectl -n argocd get app immich-secrets immich-postgres immich
kubectl -n immich get pods,pvc,externalsecret
```

## 5. Gotchas

- **Env scope.** `env` and `envFrom` must sit inside the container spec; at the values root they are silently ignored.
- **Init SQL runs only on an empty data directory.**
- **`PGDATA` is a subdirectory** so volume artifacts don't break first init.
- **Server-side apply** is needed because the rendered manifests are large.

## 6. Backup before teardown

Take a database dump **and** copy the `immich-library` volume. One without the other is not a full restore.

```bash
kubectl -n immich exec immich-postgres-0 -- pg_dump -U immich -d immich -Fc > immich.dump
```

See `ARCHIVE.md` for the volume copy procedure.
