# Prometheus & Grafana (kube-prometheus-stack)

## 1. What it is

Prometheus & Grafana work in tandem as the core observability tool in IT analysis and monitoring.

Prometheus is an open source monitoring system that scrapes real time metrics about CPU, RAM memory, disk utilization, request rates, kubernetes pods health and availability and so much more. 

Grafana is a dashboard tool that allow users to create dashboards to visualize their data and their systems health. Additionally it's possible to use ConfigMap to store Grafana dashboard configurations in Kubernetes ConfigMaps. 

This is the Core observability. Prometheus scrapes node, pod and service metrics, Alertmanager handles alerts, Grafana shows dashboards.

## 2. Facts

- **Image:** prometheus-community/kube-prometheus-stack version 87.4.0
- **Deployment:** helm
- **Namespace:** `monitoring`
- **URL:** grafana.jmarcelocarvalho.com (internal)
- **Retention:** 7 days, 20GB cap (home lab, limited resources)
- **Storage:** (local-path PVCs): Prometheus 25Gi · Grafana 5Gi · Alertmanager 5Gi
- **Node:** kubecp - This node has the most RAM (32GB), and local-path pins PVC data to the node, so the stateful components are deliberately co-located there
- **Ingress:** Traefik + cert-manager (letsencrypt-cloudflare, DNS-01)
- **Exposure:** internal only (admin panel requires login, available only in the internal network)

## 3. Deployment mode and design

The stateful components (Prometheus, Alertmanager, Grafana) are pinned to kubecp and keep 7 days of data on persistent volumes. Enough history for a home lab without letting Prometheus grow
unbounded on limited resources.

Prometheus and Alertmanager run as StatefulSets, where each pod gets its own PVC. Grafana runs as a Deployment on a ReadWriteOnce local-path PVC, so it uses the Recreate
strategy. It's the same reasoning as Linkding: a RWO volume can't be shared between the old and new pod during a rolling update, so the old pod has to fully release it before the new one starts.


## 4. Deployment steps

I. Create the Grafana admin secret before installing it as the chart references it via existingSecret, so it must already exist (keeps the password out of Git):

```bash
kubectl create namespace monitoring
kubectl -n monitoring create secret generic grafana-admin \
  --from-literal=admin-user=admin \
  --from-literal=admin-password='<strong-password>'
```

II. Add the Helm repo:
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
```

III. Install the stack (pinned version, custom values):

```bash   
helm install kube-prom prometheus-community/kube-prometheus-stack \
  --version 87.4.0 -n monitoring -f values.yaml
```

IV. Wait for the operator and CRDs to come up — the ServiceMonitor CRD must exist before applying any ServiceMonitors; then apply the Ingress and the monitors:

```bash
kubectl apply -f grafana-ingress.yaml
kubectl apply -f service_monitor_vault.yaml
kubectl apply -f service_monitor_gitea.yaml
```

V. Add an internal DNS override for grafana.jmarcelocarvalho.com → kubecp so it resolves on the LAN.

VI. Verify in Prometheus → Status → Targets: Vault (single target), Gitea, four node-exporters, kubelet/cAdvisor, and kube-state-metrics all up, with no K3s control-plane targets present.

## 5. Gotchas

- **ServiceMonitor selectors match Service labels**, not pod selectors. No match means zero targets and no error.
- **A 401 with a correct token** was a missing `authorization` block on the ServiceMonitor.
- **Vault has several Services with shared labels.** Select `vault-active: "true"` to avoid duplicate targets. Vault also needs telemetry enabled (`vault/values.yaml`).
- **A stuck ACME order:** delete the Certificate object to reset the backoff.
- **Check a community dashboard's data source** before importing.
- **Distroless images** may lack `curl`/`wget`; use a port-forward.

## 6. Access model

Privately exposed with Traefik ingress (HTTPS), and a login is required

## 7. What's next

- Store the Vault and Gitea dashboards in Kubernetes ConfigMaps (dashboards-as-code) so they're version-controlled and redeployed automatically by the Grafana sidecar, instead of click-imported.
- Replace the placeholder Vault dashboard with a lean, hand-built one scoped to the single-node setup.
