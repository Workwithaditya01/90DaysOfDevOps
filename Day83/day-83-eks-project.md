# Day 83 - EKS Project: Deploying AI-BankApp

Spring Boot + MySQL + Ollama (TinyLlama) on Amazon EKS, with Gateway API, EBS storage, HPA and Prometheus + Grafana.

## Architecture

```mermaid
flowchart TB
    I[Internet] --> LB[AWS load balancer]
    subgraph VPC[VPC across 3 Availability Zones]
      LB
      subgraph EKS[EKS cluster: 3 x t3.medium nodes]
        E[Envoy Gateway proxy] --> B[BankApp pods: 2-4]
        B --> M[MySQL pod]
        B --> O[Ollama pod]
        P[Prometheus] -. scrapes .-> B
        G[Grafana] --> P
      end
      M --> D1[(EBS 5Gi)]
      O --> D2[(EBS 10Gi)]
    end
    LB --> E
```

Routing is defined by the `Gateway` and `HTTPRoute` resources. The app was served over HTTP; HTTPS was not set up.

## Task 1: Deploy the stack

```bash
for f in namespace pv pvc configmap secrets mysql-deployment service ollama-deployment; do
  kubectl apply -f k8s/$f.yml
done
kubectl wait --for=condition=ready pod -l app=mysql -n bankapp --timeout=120s
kubectl wait --for=condition=ready pod -l app=ollama -n bankapp --timeout=600s
kubectl apply -f k8s/bankapp-deployment.yml
kubectl apply -f k8s/hpa.yml
kubectl wait --for=condition=ready pod -l app=bankapp -n bankapp --timeout=300s
kubectl get all -n bankapp
kubectl get pvc -n bankapp
```

![Complete stack](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/7aee7faf915a1ba9a7730fa963df24c8a1d61df3/Day83/screenshots/get-all.png)

## Task 2: Gateway API and app access

```bash
kubectl apply -f k8s/gateway.yml
kubectl get gateway -n bankapp
```

The route matches a hostname, so I looked up the load balancer's IP and set `<IP>.nip.io` in `gateway.yml`. Then I used `http://<IP>.nip.io` to register, log in and use the banking features and chatbot.

![Banking dashboard](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/7aee7faf915a1ba9a7730fa963df24c8a1d61df3/Day83/screenshots/app-dashboard.png)

![AI chatbot](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/7aee7faf915a1ba9a7730fa963df24c8a1d61df3/Day83/screenshots/ai-chatbot.png)

## Task 3: Monitoring

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring --create-namespace \
  --set grafana.adminPassword=admin123 \
  --set prometheus.prometheusSpec.retention=3d \
  --set prometheus.prometheusSpec.resources.requests.memory=256Mi \
  --set prometheus.prometheusSpec.resources.requests.cpu=100m \
  --wait --timeout 600s
kubectl label svc bankapp-service -n bankapp app=bankapp
kubectl patch svc bankapp-service -n bankapp --type=json \
  -p='[{"op":"add","path":"/spec/ports/0/name","value":"http"}]'
kubectl apply -f bankapp-servicemonitor.yaml
```

**Fix needed:** the ServiceMonitor selects a Service label and a port name. The Service had neither, so I added both and used `port: http` instead of `"8080"`.

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: bankapp-monitor
  namespace: monitoring
  labels:
    release: monitoring
spec:
  namespaceSelector:
    matchNames: [bankapp]
  selector:
    matchLabels:
      app: bankapp
  endpoints:
    - port: http
      path: /actuator/prometheus
      interval: 15s
```

### PromQL queries

```promql
# JVM memory usage
jvm_memory_used_bytes{namespace="bankapp"}

# HTTP request rate
rate(http_server_requests_seconds_count{namespace="bankapp"}[5m])

# Average request latency
rate(http_server_requests_seconds_sum{namespace="bankapp"}[5m])
  / rate(http_server_requests_seconds_count{namespace="bankapp"}[5m])
```
![Grafana dashboard for bankapp](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/7aee7faf915a1ba9a7730fa963df24c8a1d61df3/Day83/screenshots/Grafana%20Dashboard.png)

## Task 4: Validation checklist

| Layer | Check | Expected | Result |
|---|---|---|---|
| Application | Pods | Running and ready | |
| Application | `/actuator/health` | `UP` | |
| Application | HPA | Shows CPU percentage | |
| Application | `/actuator/prometheus` | Metric text | |
| Data | `mysqladmin ping` | `mysqld is alive` | |
| Data | PVCs | `Bound` | |
| Data | `ollama list` | `tinyllama` listed | |
| Infrastructure | Nodes | 3 `Ready` | |
| Infrastructure | Gateway | Has an address | |
| Infrastructure | Monitoring pods | Running | |
| Security | `whoami` | `devsecops` | |
| Security | Secret key name check | Prints a number | |

The secret check only counts matching lines. It does not prove secrets are protected: Kubernetes Secret values are base64-encoded, and this app reads them as environment variables.

![Application checks](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/7aee7faf915a1ba9a7730fa963df24c8a1d61df3/Day83/screenshots/validation-app.png)

![Data checks](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/7aee7faf915a1ba9a7730fa963df24c8a1d61df3/Day83/screenshots/validation-data.png)

![Infrastructure checks](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/7aee7faf915a1ba9a7730fa963df24c8a1d61df3/Day83/screenshots/validation-infra.png)

![Security checks]https://github.com/Workwithaditya01/90DaysOfDevOps/blob/7aee7faf915a1ba9a7730fa963df24c8a1d61df3/Day83/screenshots/validation-security.png)

## Task 5: The 3-day EKS journey

| Day | What I worked on | Project files |
|---|---|---|
| 81 | EKS with Terraform, kubectl, manual deploy | `terraform/` |
| 82 | Gateway API, Envoy, EBS, session affinity, TLS study | `k8s/gateway.yml`, `cert-manager.yml`, `pv.yml` |
| 83 | Full deployment, monitoring, validation | app, database, AI, networking, observability |

**For real production:** HTTPS, Route 53 with ExternalDNS, Network Policies, Pod Disruption Budgets, External Secrets with AWS Secrets Manager, database backups to S3, central logging and separate environments.

## Task 6: Teardown

```bash
helm uninstall monitoring -n monitoring
kubectl delete -f k8s/gateway.yml
for f in hpa bankapp-deployment ollama-deployment mysql-deployment service secrets configmap pvc pv namespace; do
  kubectl delete -f k8s/$f.yml
done
helm uninstall envoy-gateway -n envoy-gateway-system
# ArgoCD also had a load balancer: release it before destroying
kubectl patch svc argocd-server -n argocd -p '{"spec":{"type":"ClusterIP"}}'
kubectl get svc -A | grep LoadBalancer
kubectl get pvc -A
cd terraform
terraform destroy
```

Then check in AWS that no cluster, instances, load balancers, volumes or project VPC remain.

![Terraform destroy complete](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/13f26aeb5b2b7292b4027d89cfb7fa87f7796390/Day83/screenshots/terraform%20destroy.png)

## Cost report

| Item | Value |
|---|---|
| Hours the cluster ran (all days) | |
| Actual cost from AWS Billing | |
| Lab's estimate for 3 days | $15-25 |

## Key takeaways
- Start dependencies first: the app needs MySQL and Ollama.
- A new load balancer gets a new address, so hostname-based routes must be updated.
- A ServiceMonitor matches Service labels and port names, not pod labels or port numbers.
- Kubernetes can create AWS resources that Terraform does not track, so remove them before `terraform destroy`.
