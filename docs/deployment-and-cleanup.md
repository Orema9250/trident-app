# Deployment and Cleanup

## Overview

This document describes the deployment process for CloudTask, including infrastructure provisioning, application deployment, verification, and resource cleanup.

## Prerequisites

Before deployment, ensure the following tools and configurations are available:

- AWS account with the required IAM permissions.
- AWS CLI.
- Terraform.
- Docker.
- Git.
- Node.js.
- GitHub repository with the required Actions workflows and permissions.

## Step 1: Initialize Terraform

Navigate to the Terraform project directory and initialize the configuration.

```bash
terraform init
```

Validate the configuration:

```bash
terraform validate
```

Review the proposed infrastructure changes:

```bash
terraform plan
```

## Step 2: Provision Infrastructure

After reviewing the Terraform plan, provision the infrastructure:

```bash
terraform apply
```

Confirm the proposed changes before proceeding.

## Step 3: Build and Publish Backend Image

Build the backend Docker image:

```bash
docker build -t cloudtask-backend .
```

Authenticate Docker with Amazon ECR and push the image to the configured repository.

The GitHub Actions `build_ecr.yaml` workflow automates this process.

## Step 4: Deploy Application Components

The project uses dedicated GitHub Actions workflows for different application components:

- `build_ecr.yaml` – Backend container image publishing.
- `frontend.yaml` – Frontend deployment.
- `serverless.yaml` – Serverless deployment.
- `terraform.yaml` – Infrastructure management.

## Step 5: Verify Deployment

After deployment, verify the following:

- ECS tasks are running.
- ECS service reports healthy deployments.
- ALB target group reports healthy targets.
- Backend health endpoint responds successfully.
- RDS connectivity is working.
- API Gateway endpoints respond as expected.
- Lambda functions execute successfully.
- DynamoDB operations work correctly.
- Frontend is accessible through its configured endpoint.

## Step 6: Cleanup

CloudTask uses AWS services that may incur ongoing charges.

When the environment is no longer required, review the deployed resources and Terraform state before cleanup.

Run:

```bash
terraform plan -destroy
```

Review the proposed destruction carefully.

If the plan is correct, execute:

```bash
terraform destroy
```

## Important Cleanup Considerations

Before destroying resources:

- Confirm that important data has been backed up.
- Review RDS snapshots and database retention requirements.
- Check S3 buckets for stored objects.
- Verify that no production workloads depend on the infrastructure.
- Review resources that may have been created outside Terraform.
- Account for the separate Terraform state bootstrap infrastructure.

Never destroy shared or production infrastructure without authorization and proper review.
