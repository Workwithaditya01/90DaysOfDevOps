# Day 81 -- Introduction to Amazon EKS with Terraform

Project: [AI-BankApp-DevOps](https://github.com/TrainWithShubham/AI-BankApp-DevOps), branch `feat/gitops`

## Task 1: Understand EKS Architecture

**Managed Kubernetes** means AWS runs the control plane (API server, etcd, scheduler, controller manager), including its patching and high availability across Availability Zones. I manage the data plane: the worker nodes where pods run.

| Component | Purpose |
|---|---|
| Control plane | Managed by AWS in an AWS-owned VPC, reached through the API endpoint |
| Managed node group | EC2 worker nodes provisioned and updated through AWS |
| Self-managed nodes | EC2 nodes that I would maintain myself |
| Fargate profiles | Serverless pods with no nodes to manage |
| VPC | Network with subnets across Availability Zones |
| IAM / IRSA | Cluster access and pod-level AWS permissions |

| Add-on | What it does |
|---|---|
| `coredns` | DNS inside the cluster |
| `kube-proxy` | Network routing for Services |
| `vpc-cni` | Gives each pod a VPC IP |
| `eks-pod-identity-agent` | Enables pod-level IAM roles |
| `aws-ebs-csi-driver` | Lets pods use EBS volumes |
| `metrics-server` | Enables `kubectl top` and HPA |

## Task 2: Study the Terraform Configuration

| File | Explanation |
|---|---|
| `provider.tf` | Configures the AWS and Helm providers and shared local values |
| `variables.tf` | Declares the inputs and their defaults |
| `terraform.tfvars` | Sets the actual values, overriding the defaults |
| `vpc.tf` | Creates the VPC, public, private and intra subnets, and NAT |
| `eks.tf` | Creates the cluster, node group (min 3, max 5), add-ons and the EBS CSI IAM role |
| `argocd.tf` | Installs ArgoCD with Helm and exposes it through a LoadBalancer |
| `outputs.tf` | Prints cluster details and helper commands |

### Changes I made
- **Instance type:** `c7i-flex.large` instead of `t3.medium`, because my AWS Free plan rejected the original type.
- **NAT:** set `single_nat_gateway = true` to create one NAT gateway instead of three.

### Architecture Diagram

```mermaid
flowchart TB
    Users((Users)) --> LB
    subgraph AWSVPC["AWS-owned VPC"]
        CP["EKS Control Plane"]
    end
    subgraph VPC["My VPC - us-west-2, 3 Availability Zones"]
        subgraph Public["Public subnets 10.0.1-3.0/24"]
            LB["Load Balancer (ArgoCD)"]
            NAT["NAT Gateway"]
        end
        subgraph Private["Private subnets 10.0.4-6.0/24"]
            NG["Managed Node Group: 3 x c7i-flex.large"]
            PODS["Pods: ArgoCD, BankApp, MySQL, Ollama, add-ons"]
        end
        subgraph Intra["Intra subnets 10.0.7-9.0/24"]
            ENI["Control plane ENIs"]
        end
    end
    CP --- ENI
    ENI --- NG
    NG --> PODS
    LB --> PODS
    PODS --> NAT
    NAT --> Internet((Internet))
    PODS --- EBS[("EBS volumes")]
```

## Task 3: Provision the EKS Cluster

```bash
terraform --version
aws --version
kubectl version --client
helm version

aws configure
aws sts get-caller-identity

cd terraform
terraform init
terraform plan
terraform apply
terraform output
```

The plan showed **76 to add, 0 to change, 0 to destroy**.

![Terraform apply complete and outputs](screenshots/01-terraform-apply.png)

## Task 4: Connect to Your Cluster

```bash
aws eks update-kubeconfig --name bankapp-eks --region us-west-2
kubectl config current-context
kubectl cluster-info
kubectl get nodes -o wide
```

![Three EKS nodes across Availability Zones](screenshots/02-nodes.png)

```bash
kubectl get pods -n kube-system
kubectl get daemonsets -n kube-system
kubectl get pods -n kube-system -l app.kubernetes.io/name=aws-ebs-csi-driver
kubectl top nodes
```

![kube-system pods showing the add-ons](screenshots/03-kube-system.png)

### ArgoCD

```bash
kubectl get pods -n argocd
kubectl get svc -n argocd
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
kubectl get svc -n argocd argocd-server -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
```

**Login URL:** `<paste your ArgoCD URL>`

**Accessible:** `<Yes / No>`

![ArgoCD dashboard](screenshots/04-argocd.png)

## Task 5: Deploy the AI-BankApp Manually

```bash
cd ../
kubectl apply -f k8s/namespace.yml
kubectl apply -f k8s/pv.yml
kubectl apply -f k8s/pvc.yml
kubectl apply -f k8s/configmap.yml
kubectl apply -f k8s/secrets.yml
kubectl apply -f k8s/mysql-deployment.yml
kubectl apply -f k8s/service.yml
kubectl apply -f k8s/ollama-deployment.yml
kubectl apply -f k8s/bankapp-deployment.yml
kubectl apply -f k8s/hpa.yml
kubectl get pods -n bankapp -w
```

Startup order: MySQL, then Ollama (which pulls TinyLlama), then BankApp.

```bash
kubectl get pvc -n bankapp
kubectl get pv
```

![EBS-backed persistent volume claims](screenshots/05-pvc.png)

```bash
kubectl port-forward svc/bankapp-service -n bankapp 8080:8080
```

The app opens at `http://localhost:8080`.

![AI-BankApp login page or dashboard](screenshots/06-bankapp.png)

```bash
kubectl get hpa -n bankapp
```

![Horizontal Pod Autoscaler](screenshots/07-hpa.png)

## Task 6: EKS Costs and Cleanup

### Cost Breakdown

| Component | Approximate monthly cost |
|---|---|
| EKS control plane | $73 |
| 3 x c7i-flex.large nodes | $186 |
| NAT gateway (1) | $33 + data transfer |
| EBS volumes (15Gi) | $1.50 |
| LoadBalancer (ArgoCD) | $18 |
| **Total** | **about $312 (about $10/day)** |

These are estimates and leave out data transfer and public IPv4 charges.

**Why is the NAT gateway surprisingly expensive?** It is billed for every hour it exists, even when idle, and also for every GB it processes, such as image and model downloads. One per Availability Zone multiplies the hourly charge.

### Cleanup

Remove the app but keep the cluster for Days 82-83:

```bash
kubectl delete -f k8s/hpa.yml
kubectl delete -f k8s/bankapp-deployment.yml
kubectl delete -f k8s/ollama-deployment.yml
kubectl delete -f k8s/mysql-deployment.yml
kubectl delete -f k8s/service.yml
kubectl delete -f k8s/secrets.yml
kubectl delete -f k8s/configmap.yml
kubectl delete -f k8s/pvc.yml
kubectl delete -f k8s/pv.yml
kubectl delete -f k8s/namespace.yml
```

Destroy everything when finished:

```bash
cd terraform
terraform destroy
```
