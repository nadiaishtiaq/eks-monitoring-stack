# EKS Monitoring and Logging Stack

Monitoring, logging and alerting for a Kubernetes cluster on Amazon EKS.

| Tool | Job |
|---|---|
| Prometheus | Collects metrics and evaluates alert rules |
| Grafana | Shows dashboards and logs |
| Alertmanager | Receives alerts (no email or Slack notifications configured) |
| Loki | Stores logs |
| Promtail | Sends logs from every node to Loki |

## Environment
- Region: ap-southeast-2 (Sydney)
- Cluster: `observability-cluster`, Kubernetes 1.37, EKS Auto Mode off
- Nodes: 3 x t3.medium, managed node group `workers`

## 1. Create IAM roles
In **IAM > Roles > Create role**:
- `myEKSClusterRole`: AWS service > EKS > **EKS - Cluster**
- `myEKSNodeRole`: AWS service > EC2, with `AmazonEKSWorkerNodePolicy`, `AmazonEKS_CNI_Policy` and `AmazonEC2ContainerRegistryReadOnly`

## 2. Create the cluster
In **EKS > Create cluster**:
1. Choose **Custom configuration** and turn **EKS Auto Mode** off.
2. Name it `observability-cluster` and select `myEKSClusterRole`.
3. Use the default VPC, three public subnets, and **Public and private** endpoint access.
4. Keep the CoreDNS, kube-proxy, Amazon VPC CNI and Pod Identity Agent add-ons.
5. Create the cluster and wait for **Active**.

## 3. Add the node group
In the cluster's **Compute** tab, click **Add node group**:
- Name `workers`, role `myEKSNodeRole`
- Amazon Linux 2023, On-Demand, t3.medium, 20 GiB
- Desired, minimum and maximum size: 3

## 4. Connect and install Helm (AWS CloudShell)
```bash
aws eks update-kubeconfig --region ap-southeast-2 --name observability-cluster
kubectl get nodes
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

## 5. Install the stack
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update

helm install prometheus prometheus-community/kube-prometheus-stack \
  -n observability --create-namespace --version 86.3.2

helm install loki grafana/loki-stack -n observability \
  --set grafana.enabled=false \
  --set loki.isDefault=false \
  --set loki.image.tag=2.9.3

kubectl get pods -n observability
helm list -n observability
```
`loki.isDefault=false` stops Loki from competing with Prometheus as Grafana's default data source. The `loki-stack` chart is deprecated and is used here for learning only.

## 6. Open Grafana
```bash
kubectl patch svc prometheus-grafana -n observability -p '{"spec":{"type":"LoadBalancer"}}'
kubectl get svc prometheus-grafana -n observability
kubectl get secret prometheus-grafana -n observability -o jsonpath="{.data.admin-password}" | base64 -d; echo
```
Open `http://<EXTERNAL-IP>`, log in as `admin`, and change the password.

## 7. Dashboards, logs and alerts
- Built-in dashboard: **Kubernetes / Compute Resources / Cluster**
- CPU by namespace: `sum(rate(container_cpu_usage_seconds_total{container!=""}[5m])) by (namespace)`
- Memory by namespace: `sum(container_memory_working_set_bytes{container!=""}) by (namespace)`
- Logs (Explore > Loki): `{namespace="observability"}`
- Firing alerts (Explore > Prometheus): `ALERTS`
- Installed alert rules: `kubectl get prometheusrules -n observability`

## Screenshots

### Cluster and nodes
![Cluster](screenshots/1-cluster.png)
![Nodes](screenshots/2-nodes.png)
![kubectl get nodes](screenshots/3-get-nodes.png)

### Installation
![Pods](screenshots/4-pods.png)
![Helm releases](screenshots/5-helm.png)

### Monitoring, logs and alerts
![Cluster dashboard](screenshots/6-cluster-dashboard.png)
![My dashboard](screenshots/7-my-dashboard.png)
![Loki logs](screenshots/8-logs.png)
![Alert rules](screenshots/9-alerts.png)

## Troubleshooting
| Problem | Cause and fix |
|---|---|
| `kubectl get nodes` shows nothing | No node group yet. Add one. |
| `helm: command not found` | CloudShell did not keep Helm. Run the install script again. |
| No alert rules listed in Grafana | Check them with `kubectl get prometheusrules`. |

## 8. Cleanup
```bash
helm uninstall loki -n observability
helm uninstall prometheus -n observability
kubectl delete namespace observability
```
Then delete the node group, followed by the cluster. Check EC2 for leftover instances, load balancers, volumes and Elastic IPs.

## Credits
Based on [faisikhan/eks-monitoring-stack](https://github.com/faisikhan/eks-monitoring-stack), completed with guidance from Claude (AI).
