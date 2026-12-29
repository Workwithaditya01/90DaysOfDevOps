# Day 82 - EKS Networking with Gateway API and Persistent Storage

**Goal:** give the AI-BankApp on EKS proper routing, HTTPS, sticky sessions and persistent storage.

**Stack:** AWS EKS, Terraform, Helm, Gateway API, Envoy Gateway, cert-manager, EBS, HPA

**App:** [AI-BankApp](https://github.com/TrainWithShubham/AI-BankApp-DevOps) (branch `feat/gitops`), a bootcamp project by TrainWithShubham

## Contents
1. [Gateway API vs Ingress](#task-1-gateway-api-vs-ingress)
2. [Install Envoy Gateway](#task-2-install-envoy-gateway)
3. [Deploy the app](#task-3-deploy-the-app-with-gateway-api)
4. [TLS with cert-manager](#task-4-tls-with-cert-manager) (not completed)
5. [EBS persistent storage](#task-5-ebs-persistent-storage)
6. [HPA and node capacity](#task-6-hpa-and-node-capacity)

## Task 1: Gateway API vs Ingress

| Feature | Ingress | Gateway API |
|---|---|---|
| Maturity | Stable, feature-frozen | GA since v1.0 (October 2023) |
| Traffic splitting | Depends on controller annotations | Built-in weighted backends |
| Header matching | Annotation-dependent | Native HTTPRoute rules |
| Role separation | Mostly one resource | GatewayClass, Gateway, HTTPRoute |
| TLS | `tls` section, extras via annotations | Configured on Gateway listeners |
| Session affinity | Controller annotations | Implementation policy (Envoy: BackendTrafficPolicy) |

```mermaid
flowchart TD
    U[User] --> N[AWS load balancer] --> G[Gateway: bankapp-gateway] --> R[HTTPRoute: bankapp-route] --> S[Service: bankapp-service:8080] --> P[BankApp pods]
```

## Task 2: Install Envoy Gateway

```bash
helm install envoy-gateway oci://docker.io/envoyproxy/gateway-helm \
  --version v1.4.0 -n envoy-gateway-system --create-namespace --wait
kubectl get pods -n envoy-gateway-system
kubectl get crd gateways.gateway.networking.k8s.io
```

Envoy Gateway is the controller that carries out Gateway API resources.

![Envoy Gateway pod running](Screenshots/envoy-pods.png)

## Task 3: Deploy the app with Gateway API

```bash
for f in namespace pv pvc configmap secrets mysql-deployment service ollama-deployment bankapp-deployment hpa gateway; do
  kubectl apply -f k8s/$f.yml
done
kubectl get gateway -n bankapp
```

- **GatewayClass:** names the controller (Envoy Gateway).
- **Gateway:** the HTTP and HTTPS entry point; creates the AWS load balancer.
- **HTTPRoute:** sends requests to `bankapp-service:8080`.
- **BackendTrafficPolicy:** cookie-based session affinity (`BANKAPP_AFFINITY`).

AWS returns a load balancer hostname, so I looked up its IP with `nslookup` and set `<IP>.nip.io` in `gateway.yml`.

**Why session affinity:** the login session is held in one pod's memory. Without the cookie, a request could reach another pod and the user would appear logged out.

![kubectl get gateway](Screenshots/gateway.png)

![BankApp pods running](Screenshots/bankapp-pods.png)

![BankApp login page](Screenshots/app-login.png)

## Task 4: TLS with cert-manager

```bash
helm repo add jetstack https://charts.jetstack.io
helm repo update
helm install cert-manager jetstack/cert-manager -n cert-manager --create-namespace \
  --set crds.enabled=true --set config.enableGatewayAPI=true --wait
kubectl apply -f k8s/cert-manager.yml
kubectl get clusterissuer
kubectl get certificate -n bankapp
```

How it works: cert-manager requests a certificate from Let's Encrypt, answers the HTTP-01 challenge on port 80, and stores the certificate in the `bankapp-tls` Secret used by the HTTPS listener.

**My status:** not completed. The certificate check did not return output, so HTTPS is unverified.

## Task 5: EBS persistent storage

**Flow:** StorageClass (`gp3`) -> PVC -> PV -> EBS volume -> Pod

```bash
kubectl get storageclass gp3
kubectl get pvc -n bankapp
kubectl get pv
kubectl exec -n bankapp deploy/mysql -- mysql -uroot -pTest@123 -e "CREATE DATABASE day82test;"
kubectl delete pod -n bankapp -l app=mysql
kubectl rollout status deploy/mysql -n bankapp
kubectl exec -n bankapp deploy/mysql -- mysql -uroot -pTest@123 -e "SHOW DATABASES;"
```

- MySQL uses 5Gi and Ollama 10Gi.
- `WaitForFirstConsumer` creates the volume in the pod's Availability Zone.
- `ReadWriteOnce` attaches to one node at a time, so these deployments use `Recreate`.
- If `day82test` is still listed after the new pod starts, the data persisted.

![kubectl get pvc](Screenshots/bankapp-pvc.png)

![Data present after MySQL pod restart](Screenshots/persistent-test.png)

## Task 6: HPA and node capacity

```bash
kubectl get hpa -n bankapp
kubectl top nodes
kubectl top pods -n bankapp
```

The HPA keeps 2 to 4 BankApp pods, targeting 70% CPU.

| Component | CPU request | Memory request | Pods |
|---|---|---|---|
| BankApp | 250m | 256Mi | 2-4 |
| MySQL | 250m | 256Mi | 1 |
| Ollama | 900m | 2Gi | 1 |
| Init containers | 50m | 32Mi | temporary |
| System pods | about 500m per node | about 500Mi per node | per node |

With 4 BankApp pods the application requests 2.15 CPU cores and 3.25Gi, excluding system pods. Three t3.medium nodes have 6 vCPU and 12Gi in total, of which less is allocatable.

![HPA status](Screenshots/hpa.png)

![Node and pod usage](Screenshots/top.png)

## Key takeaways
- Gateway API separates the controller, the entry point and the routing rules.
- An HTTPRoute with a hostname only matches that hostname.
- EBS data survives pod restarts while the PVC exists.
