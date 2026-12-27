# Day 81 -- Amazon EKS with Terraform

Part of #90DaysOfDevOps: provisioning an EKS cluster for the [AI-BankApp](https://github.com/TrainWithShubham/AI-BankApp-DevOps) (branch `feat/gitops`) using Terraform.

**Full notes:** [day-81-eks-intro.md](day-81-eks-intro.md)

## What This Covers

| Task | Topic |
|---|---|
| 1 | EKS architecture and add-ons |
| 2 | Terraform configuration and architecture diagram |
| 3 | Provisioning the cluster |
| 4 | Connecting with kubectl and accessing ArgoCD |
| 5 | Deploying the AI-BankApp manually |
| 6 | EKS costs and cleanup |

## Tech Stack

AWS EKS (Kubernetes 1.35), Terraform, Helm, ArgoCD, MySQL, Ollama (TinyLlama), EBS

## Cluster Setup

- Region `us-west-2`, VPC with 9 subnets across 3 Availability Zones
- Managed node group of 3 `c7i-flex.large` nodes (maximum 5)
- 6 EKS add-ons: CoreDNS, kube-proxy, VPC CNI, Pod Identity Agent, EBS CSI driver, Metrics Server
- ArgoCD installed with Helm

## Changes from the Original Project

| Change | Reason |
|---|---|
| `t3.medium` to `c7i-flex.large` | The AWS Free plan rejected the original instance type |
| `single_nat_gateway = true` | One NAT gateway instead of three, to save cost |

## Cost Warning

This setup costs about **$10 a day** while running. Destroy it when you are not using it (see the cleanup section in the full notes).
