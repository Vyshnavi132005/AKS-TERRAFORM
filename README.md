
# Azure AKS Infrastructure using Terraform

![Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)

## Project Overview

This project focuses on provisioning Azure Kubernetes Service (AKS) infrastructure using Terraform.

The objective is to practice Infrastructure as Code, Azure networking and Kubernetes application deployment.

## Technologies Used

- Microsoft Azure
- Azure Kubernetes Service (AKS)
- Terraform
- Kubernetes
- Linux
- Azure CLI

## Infrastructure Components

- Azure Virtual Network
- AKS Subnet
- AKS Cluster
- Linux Administration VM
- Network Security Group
- Public IP Address
- Kubernetes Deployment and LoadBalancer Service

## Project Structure

```text
AKS-TERRAFORM/
├── main.tf
├── vm.tf
├── deploy-lb.yaml
├── .gitignore
└── README.md
```

## Deployment Workflow

1. Authenticate using Azure CLI.
2. Configure your Azure subscription.
3. Initialize and validate Terraform.
4. Review the Terraform plan.
5. Provision the AKS infrastructure.
6. Connect to the Kubernetes cluster.
7. Deploy the application.
8. Verify nodes, pods and services.

## Terraform Commands

```bash
az login
terraform init
terraform validate
terraform plan
terraform apply
```

## Kubernetes Commands

```bash
az aks get-credentials --resource-group YOUR_RESOURCE_GROUP --name demo-aks

kubectl get nodes
kubectl apply -f deploy-lb.yaml
kubectl get pods
kubectl get svc
```

## Cleanup

```bash
terraform destroy
```

## Security

Use SSH key authentication, restrict inbound access and avoid committing credentials or Terraform state files.

## Acknowledgement

Based on instructor-provided starter materials for Azure and Kubernetes infrastructure practice. Original authorship remains with the respective creator.

---

**Cloud Infrastructure | Terraform | Kubernetes | Azure**
