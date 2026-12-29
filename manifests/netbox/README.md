# NetBox

## 1. What it is

Source of truth for infrastructure: IP addressing and device inventory (IPAM/DCIM).

## 2. Facts

- **Chart:** netbox 8.3.37 (`netbox-community/netbox-chart`)
- **Namespace:** `netbox`
- **URL:** netbox.jmarcelocarvalho.com (LAN only)
- **Storage:** media 5Gi, PostgreSQL 8Gi, Valkey 2Gi (local-path)
- **Node:** `kube003`
- **Ingress:** Traefik IngressRoute with an explicit Certificate
- **Secrets:** Vault `secret/netbox/superuser` (`password`, `api_token`), `secret/netbox/app` (`secret_key`, `db_password`, `tasks_password`, `cache_password`)

## 3. Design

`netbox-secrets` (wave -1) creates four ExternalSecrets, the media PVC, certificate and route. `netbox` (wave 1) installs the chart with bundled PostgreSQL and Valkey. Single replica.

## 4. Deploy and verify

```bash
kubectl -n argocd get app netbox-secrets netbox
kubectl -n netbox get pods,pvc,externalsecret,certificate
```

## 5. Gotchas

- All Vault keys must exist before the first sync.
- `allowedHosts` must list the public name and the in-cluster service name.
- Keep the same `secret_key` if you restore the database elsewhere.

## 6. Backup before teardown

Dump the database and copy the `netbox-media` volume.

```bash
kubectl -n netbox exec netbox-postgresql-0 -- sh -c \
  'PGPASSWORD="${POSTGRES_PASSWORD:-$(cat "$POSTGRES_PASSWORD_FILE")}" pg_dump -U netbox -Fc netbox' > netbox.dump
```

See `ARCHIVE.md` for the volume copy procedure.
