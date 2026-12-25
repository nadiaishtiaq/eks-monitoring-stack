# EKS Monitoring and Logging Stack

Monitoring and logging for a Kubernetes cluster on Amazon EKS, using Prometheus, Grafana, Alertmanager, Loki and Promtail.

## Environment
- Region: ap-southeast-2 (Sydney)
- Cluster: observability-cluster (EKS Auto Mode off)
- Nodes: 3 x t3.xlarge managed node group, Kubernetes 1.37

## Deployment

```bash
aws eks update-kubeconfig --region ap-southeast-2 --name observability-cluster

helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update

helm install prometheus prometheus-community/kube-prometheus-stack \
  -n observability --create-namespace --version 86.3.2

helm install loki grafana/loki-stack -n observability \
  --set grafana.enabled=false \
  --set loki.isDefault=false \
  --set loki.image.tag=2.9.3

kubectl patch svc prometheus-grafana -n observability \
  -p '{"spec":{"type":"LoadBalancer"}}'
```

## Queries used
- CPU by namespace: `sum(rate(container_cpu_usage_seconds_total{container!=""}[5m])) by (namespace)`
- Memory by namespace: `sum(container_memory_working_set_bytes{container!=""}) by (namespace)`
- Logs: `{namespace="observability"}`

## Screenshots

![Cluster](screenshots/1-cluster.png)
![Nodes](screenshots/2-nodes.png)
![kubectl get nodes](screenshots/3-get-nodes.png)
![Pods](screenshots/4-pods.png)
![Helm releases](screenshots/5-helm.png)
![Cluster dashboard](screenshots/6-cluster-dashboard.png)
![My dashboard](screenshots/7-my-dashboard.png)
![Loki logs](screenshots/8-logs.png)
![Alert rules](screenshots/9-alerts.png)

## Cleanup
Uninstall both Helm releases, delete the namespace, then delete the node group and the cluster.

## Credits
Based on [faisikhan/eks-monitoring-stack](https://github.com/faisikhan/eks-monitoring-stack), completed with guidance from Claude (AI).
