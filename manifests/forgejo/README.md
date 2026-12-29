# Forgejo

## 1. What it is

Self-hosted Git server. It replaced an earlier hand-applied Gitea. The idea is to have more control and smaller exposure to cyber attacks, specially in the age of AI.

## 2. Facts

- **Image:** `codeberg.org/forgejo/forgejo:15.0.3` (v15 LTS)
- **Deployment:** Plain manifests, StatefulSet
- **Namespace:** `forgejo`
- **URL:** forgejo.jmarcelocarvalho.com
- **SSH:** NodePort `30022` → container `2222`
- **Storage:** 20Gi local-path (SQLite, repositories)
- **Node:** `kube002`
- **TLS:** Traefik + cert-manager (`letsencrypt-cloudflare`, DNS-01)
- **Secrets:** Vault `secret/forgejo` (`admin-username`, `admin-password`, `admin-email`)

## 3. Design

Configuration is a ConfigMap of `FORGEJO__section__KEY` variables: SQLite, install lock on, registration off, built-in SSH server. The SSH service uses `externalTrafficPolicy: Local`.

## 4. Deploy and verify

Put the admin values in Vault, merge, then:

```bash
kubectl -n forgejo get pods,pvc,externalsecret
git clone ssh://git@forgejo.jmarcelocarvalho.com:30022/<user>/<repo>.git
```

Create the admin once, by hand:

```bash
kubectl -n forgejo exec -it forgejo-0 -- su git -c \
  "forgejo admin user create --admin --username <user> --password '<password>' --email <email>"
```

## 5. Gotchas

- **Node affinity mismatch.** The PVC's `selected-node` annotation and the pod's `nodeSelector` must name the same node.
- **`postStart` hook hang.** A bootstrap hook ran as root, which Forgejo refuses, and held up startup. It was removed.
- **Stale LevelDB lock** after a force delete. Scale to 0, mount the PVC in a debug pod, delete `gitea/queues/`, scale up.
- **Possible improvement:** move admin bootstrap to an initContainer running as uid 1000.

## 6. Backup before teardown

Mirror-clone every repository (`git clone --mirror <url>`), or run `forgejo dump` inside the pod. Then copy the volume. See `ARCHIVE.md` for the volume copy procedure.
