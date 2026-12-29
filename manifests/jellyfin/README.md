# Jellyfin

## 1. What it is

Self-hosted media server for videos. You can keep your library private and hopefully able to pay for less subscriptions.

## 2. Facts

- **Image:** `jellyfin/jellyfin:10.10.7`
- **Deployment:** Plain manifests
- **Namespace:** `jellyfin`
- **URL:** jellyfin.jmarcelocarvalho.com
- **Storage:** `jellyfin-config` 8Gi, `jellyfin-media` 25Gi (local-path)
- **Node:** `kube003`
- **Resources:** up to 2 CPU / 2Gi (software transcoding)
- **TLS:** Traefik + cert-manager (`letsencrypt-cloudflare`, DNS-01)

## 3. Design

Two PVCs on purpose: the media claim can be repointed to NFS once a NAS exists, without rewriting the Deployment. Strategy is `Recreate` because of SQLite on a ReadWriteOnce volume. 

## 4. Deploy and verify

```bash
kubectl -n argocd get app jellyfin
kubectl -n jellyfin get pods,pvc,ingress
```

## 5. Gotchas

- The first scheduled pod decides which node local-path binds to.
- Media copied straight into the volume directory must be readable by the pod user.
- Playback was confirmed with the LG webOS app and VLC/DLNA.

## 6. Backup before teardown

Copy `jellyfin-config` (users, watch history). Copy `jellyfin-media` only if you have no other copy of the files. See `ARCHIVE.md` for the volume copy procedure.
