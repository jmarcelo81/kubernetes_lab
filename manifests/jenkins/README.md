# Jenkins

## 1. What it is

CI server that builds images with Kaniko (no Docker-in-Docker) and pushes them to Harbor.

## 2. Facts

- **Chart:** jenkins 5.9.32 (`charts.jenkins.io`)
- **Image:** `jenkins/jenkins:2.555.3-jdk21`, agent `jenkins/inbound-agent:3237.v9e6cf8c61e27`
- **Namespace:** `jenkins`
- **URL:** jenkins.jmarcelocarvalho.com
- **Node:** `kube003`
- **Ingress:** Traefik IngressRoute with an explicit Certificate
- **Secrets:** Vault `secret/jenkins/admin`, `secret/jenkins/harbor`, `secret/jenkins/github`

## 3. Design

`jenkins-secrets` (wave -1) creates the ExternalSecrets, certificate and route; `jenkins` (wave 0) installs the chart. Plugin versions are listed with exact pins and "install latest" is off. Configuration as Code is enabled.

## 4. Deploy and verify

```bash
kubectl -n argocd get app jenkins-secrets jenkins
kubectl -n jenkins get pods,pvc,externalsecret,certificate
```

## 5. Gotchas

- **`controller.image` and `controller.tag` are separate fields.** Combining them gives a double tag and `InvalidImageName`.
- **A run with only `Start / End of Pipeline`** means the Declarative Pipeline plugin is missing.
- **Unpinned plugins** cascaded into repeated upgrades.
- **Restart ESO after a Jenkins upgrade** if secrets stop syncing.
- **20Gi volume size is ignored.** In chart 5.9.32, `persistence` is a top-level key; this repo nests it under `controller`, so the 8Gi default applies. `serviceAccount`, `rbac` and `agent` are nested the same way and are likewise ignored.
- **Open ideas:** Vault plugin for build credentials, GitHub webhook instead of manual triggers.

## 6. Backup before teardown

Copy the Jenkins home volume (jobs, build history, credentials key). See `ARCHIVE.md` for the volume copy procedure.
