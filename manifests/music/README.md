# Music: Navidrome + Lidarr

## 1. What it is

Self-hosted music: Lidarr manages the collection, Navidrome streams it.

## 2. Facts

- **Images:** `deluan/navidrome:0.58.0`, `lscr.io/linuxserver/lidarr:develop-3.1.2.4938-ls242`
- **Deployment:** Plain manifests with Kustomize
- **Namespace:** `music`
- **URLs:** music.jmarcelocarvalho.com, lidarr.jmarcelocarvalho.com
- **Storage:** `navidrome-data` 5Gi, `lidarr-config` 5Gi, `music-library` 30Gi (local-path)
- **Node:** `kube002`
- **TLS:** Traefik + cert-manager (`letsencrypt-cloudflare`, DNS-01)

## 3. Design

Both pods share `music-library`: Lidarr writes, Navidrome mounts it read-only and scans every 15 minutes. `fsGroup`/PUID/PGID 1000 keep ownership aligned. Both use `Recreate`.

## 4. Deploy and verify

```bash
kubectl -n argocd get app music
kubectl -n music get pods,pvc,ingress,certificate
```

Create the admin account in each web UI on first visit.

## 5. Gotchas

- **LinuxServer Lidarr here uses a `develop-*` tag.** Verify a tag exists before pinning it.
- **Check the DNS rewrite's domain** (`.com`, not `.com.br`).
- **An empty `kustomize: {}`** left the root app OutOfSync.
- **Not verified:** a test track drop to confirm shared-volume permissions.

## 6. Backup before teardown

Copy `navidrome-data` and `lidarr-config`, and `music-library` if the files exist nowhere else. See `ARCHIVE.md` for the volume copy procedure.
