# Archiving the K3s lab

This repository is being archived in favor of the homelab setup. I am replacing my 3 OpenStack nodes with 3 Proxmox VE ndes.
I will install plain kubernetes and have 3 (three) control planes, each pinned to one of the Proxmox hosts.
The 4 nodes where I ran this lab will be repurposed to be 4 (four) worker nodes. The idea is to learn, practice and prepare
for my next certification, which is Certified Kubernetes Administrator 

Tear Dowen steps: Do these in order. **local-path volumes are deleted with their claim**, and they disappear when a node is reinstalled.

Keep every backup **outside this repository** (it is public), on a disk that will not be reinstalled. Encrypt it.

## 1. Logical backups, while everything still runs

- [ ] Vault: Raft snapshot, unseal keys ([vault](vault/README.md))
- [ ] Vaultwarden: password-protected export ([vaultwarden](manifests/vaultwarden/README.md))
- [ ] Immich and NetBox: `pg_dump`
- [ ] Forgejo: mirror-clone repositories
- [ ] Grafana: export dashboards

## 2. Stop ArgoCD, then the apps

Stopping the controller keeps self-heal from restarting pods.

```bash
kubectl -n argocd scale statefulset -l app.kubernetes.io/name=argocd-application-controller --replicas=0
for ns in forgejo harbor immich jellyfin jenkins linkding music netbox uptime-kuma vaultwarden; do
  kubectl -n $ns scale deployment,statefulset --all --replicas=0
done
kubectl -n vault scale statefulset vault --replicas=0
```

## 3. Copy the volumes, on every node

```bash
sudo mkdir -p /root/k3s-backup
cd /var/lib/rancher/k3s/storage
for d in pvc-*; do
  sudo tar --numeric-owner -czf /root/k3s-backup/$d.tar.gz "$d"
done
(cd /root/k3s-backup && sudo sha256sum *.tar.gz | sudo tee SHA256SUMS)
```

Folders are named `pvc-<id>_<namespace>_<claim>`. Check free space first (`df -h`, `du -sh *`), then copy `/root/k3s-backup` off each node.

## 4. Before wiping

- [ ] Open a few archives and test-restore at least Vaultwarden
- [ ] `git push` everything, then tag it: `git tag k3s-final && git push origin k3s-final`
- [ ] Set the GitHub repository to read-only (Settings → Archive)

## 5. Repo Archived - December 29th

- All 7 Nodes have been wiped. Proxmox will be installed on the 3 Dell R630 nodes and Ubuntu 26.04 on the 4 bare metal kubernetes worker nodes.
