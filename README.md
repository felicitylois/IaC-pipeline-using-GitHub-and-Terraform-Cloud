# IaC-pipeline-using-GitHub-and-Terraform-Cloud
Modern cloud infrastructure demands automation, consistency, and collaboration. In this project, I built a **production-style Infrastructure as Code (IaC) pipeline** using **Terraform**, **GitHub**, and **Terraform Cloud** to automate infrastructure provisioning and management.

The pipeline enables teams to safely deploy infrastructure changes using a **version-controlled, review-based workflow**, similar to how application code is shipped.


## Objectives

- Automate infrastructure deployment using Terraform
- Implement a CI/CD workflow for infrastructure
- Enable team collaboration through GitHub
- Securely manage Terraform state and secrets
- Introduce approval-based deployments

## Architecture Overview

This project integrates three core components:

- **GitHub** → Version control and collaboration
- **Terraform** → Infrastructure provisioning
- **Terraform Cloud** → Remote execution, state management, and pipeline automation

<img width="1714" height="1044" alt="image" src="https://github.com/user-attachments/assets/28bf71c5-80bd-4c33-a7c7-6f839d6cf927" />

### Workflow

1. Developer writes Terraform code
2. Code is pushed to GitHub repository
3. Pull Request (PR) is created
4. Terraform Cloud automatically runs `terraform plan`
5. Changes are reviewed
6. Approved changes trigger `terraform apply`
7. Infrastructure is updated

## Tools & Technologies

- Terraform
- GitHub
- Terraform Cloud
- AWS (as target cloud provider)
- GitHub Actions (optional for extended automation)

## Project Setup

### 1. Create GitHub Repository

- Initialize a new repository
- Add Terraform configuration files:
    - `main.tf`
    - `variables.tf`
    - `outputs.tf`

Example structure:
```
iac-pipeline/
 ├── main.tf
 ├── variables.tf
 ├── outputs.tf
 └── README.md
```

### 2. Write Terraform Configuration

Basic example (AWS provider):
```
provider "aws" {
  region = "us-east-1"
}

resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}
```

### 3. Set Up Terraform Cloud

- Create an account on Terraform Cloud
- Create a **workspace**
- Connect workspace to GitHub repository
- Configure:
    - Execution mode: Remote
    - Terraform version
    - Environment variables (AWS credentials)
 
### 4. Configure Remote State

Terraform Cloud automatically manages state securely:

- No local `.tfstate` files
- State locking prevents conflicts
- Versioned infrastructure history

### 5. Enable CI/CD Workflow

Once connected:

- Every push triggers a **Terraform run**
- PR → triggers **plan**
- Merge → triggers **apply**



