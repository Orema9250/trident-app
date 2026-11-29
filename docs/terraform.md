# Terraform Infrastructure

## Overview

CloudTask infrastructure is provisioned and managed using Terraform. The project follows a modular Infrastructure-as-Code (IaC) approach to make infrastructure reusable, maintainable, and easier to manage.

## Infrastructure Architecture

The infrastructure is organized into independent Terraform modules:

- **Networking:** Creates the VPC, public and private subnets, internet gateway, route tables, and security groups.
- **ALB:** Provisions the Application Load Balancer and target groups to distribute incoming traffic.
- **ECS:** Deploys containerized backend services using Amazon ECS with AWS Fargate.
- **ECR:** Creates the Elastic Container Registry used to store Docker images.
- **RDS:** Provisions the PostgreSQL relational database.
- **Lambda:** Deploys serverless functions for application operations.
- **API Gateway:** Exposes serverless functionality through HTTP endpoints.
- **DynamoDB:** Provides NoSQL storage for serverless application data.
- **Frontend:** Manages the infrastructure required to host and deliver the frontend application.
- **Monitoring:** Configures infrastructure monitoring and logging resources.

## Terraform State Management

Terraform state is managed remotely using an Amazon S3 backend.

The project includes a separate `bootstrap-tfstate` directory for provisioning the resources required for remote state management.

Remote state management provides:

- Centralized infrastructure state.
- Consistent infrastructure tracking.
- Safer collaboration and deployment workflows.
- State locking to reduce concurrent modification risks.

## Infrastructure Deployment

The infrastructure is managed through Terraform configuration files, including:

- `main.tf`
- `variables.tf`
- `outputs.tf`
- `version.tf`
- `.terraform.lock.hcl`

The deployment workflow follows these stages:

1. Initialize Terraform using `terraform init`.
2. Validate configuration using `terraform validate`.
3. Review infrastructure changes using `terraform plan`.
4. Apply approved changes using `terraform apply`.
5. Retrieve deployment information using Terraform outputs.

## Security Considerations

The infrastructure follows security-conscious practices, including:

- IAM roles and least-privilege permissions.
- Private subnets for application and database resources.
- Security groups controlling network access.
- AWS Secrets Manager for sensitive application configuration.
- GitHub Actions OIDC authentication to avoid long-lived AWS access keys.

## Infrastructure Management

Terraform is used to manage infrastructure changes consistently. Before applying modifications, infrastructure plans are reviewed to identify unintended resource replacements, configuration changes, or potential service disruptions.
