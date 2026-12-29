# Homepage

## 1. What it is

A dashboard that links every service in the lab and shows cluster resource use.

## 2. Facts

- **Image:** `ghcr.io/gethomepage/homepage:v1.13.2`
- **Deployment:** Plain manifests
- **Namespace:** `homepage`
- **URL:** homepage.jmarcelocarvalho.com
- **Storage:** none (configuration in a ConfigMap, logs in `emptyDir`)
- **TLS:** Traefik + cert-manager (`letsencrypt-cloudflare`, DNS-01)
- **Secrets:** none

## 3. Design

All configuration lives in `25-configmap.yaml`, mounted file by file with `subPath`. Tiles are grouped into Platform, Infrastructure, Observability, and Media & Personal, plus documentation bookmarks.

A ServiceAccount with a read-only ClusterRole (namespaces, pods, nodes, services, ingresses, IngressRoutes, metrics) feeds the cluster widgets. The container runs as non-root with all capabilities dropped.

## 4. Deploy and verify

```bash
kubectl -n argocd get app homepage
kubectl -n homepage get pods,ingress,certificate
curl -I https://homepage.jmarcelocarvalho.com
```

After changing the ConfigMap, restart the pod:

```bash
kubectl -n homepage rollout restart deployment homepage
```

## 5. Gotchas

- **`subPath` mounts do not update** when the ConfigMap changes; restart the Deployment.
- **`HOMEPAGE_ALLOWED_HOSTS`** must list the public hostname and the pod IP (used by the health probes).

**Stale entries in the final configuration:**

| Tile | Configured | Deployed |
| --- | --- | --- |
| Gitea | gitea.jmarcelocarvalho.com | replaced by Forgejo (forgejo.jmarcelocarvalho.com) |
| Vaultwarden | vaultwarden.jmarcelocarvalho.com | vw.jmarcelocarvalho.com |
| Linkding | linkding.jmarcelocarvalho.com | links.jmarcelocarvalho.com |

Navidrome and Lidarr have no tiles. The Prometheus and Alertmanager tiles have no matching Ingress in this repository.

## 6. Backup before teardown

Nothing to copy: the whole configuration is in Git.
