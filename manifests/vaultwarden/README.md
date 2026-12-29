# Vaultwarden

## 1. What it is

Self-hosted, Bitwarden-compatible password manager.

## 2. Facts

- **Image:** `vaultwarden/server:1.37.1-alpine`
- **Deployment:** Plain manifests, StatefulSet
- **Namespace:** `vaultwarden`
- **URL:** vw.jmarcelocarvalho.com
- **Storage:** 5Gi local-path (SQLite, WAL)
- **Node:** `kube003`
- **TLS:** Traefik + cert-manager (`letsencrypt-cloudflare`, DNS-01)
- **Secrets:** Vault `secret/vaultwarden` (`admin-token`)

## 3. Design

Settings are in a ConfigMap. Signups are off. No SMTP is configured, so email verification does not work.

## 4. Deploy and verify

```bash
kubectl -n argocd get app vaultwarden
kubectl -n vaultwarden get pods,pvc,externalsecret,certificate
```

To create an account: merge a change setting `SIGNUPS_ALLOWED=true` and `SIGNUPS_VERIFY=false`, restart, register, then merge the revert.

## 5. Gotchas

- **`DOMAIN` is required**; the pod crashes without it.
- **Check the ConfigMap in-cluster before restarting**, or the new pod keeps old values.
- **The "Create account" button stays visible** with signups off; the server still rejects them.
- **The Alpine image has no `sqlite3`.**
- **After a master password change**, log out of the browser extension and back in.
- **Improvement:** store the admin token as an Argon2 hash.

## 6. Backup before teardown

1. Export each user's vault from the web UI (**password-protected** encrypted JSON). Export attachments separately.
2. Copy the volume with the pod scaled to 0. See `ARCHIVE.md` for the volume copy procedure.
3. Confirm you can read your passwords somewhere else **before** shutting this down.
