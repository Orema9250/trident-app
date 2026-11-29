# Docker and CI/CD

## Overview

CloudTask uses Docker to package its backend application into containers and GitHub Actions to automate build, deployment, and infrastructure workflows.

The CI/CD implementation reduces manual deployment steps and provides a repeatable application delivery process.

## Docker Implementation

The backend application is containerized using a multi-stage Docker build.

The Docker configuration uses:

- Node.js 22 for the application runtime.
- A lightweight Linux Alpine image for the production runtime.
- A separate build stage to prepare the application.
- Docker images stored in Amazon Elastic Container Registry (ECR).

Containerization provides a consistent application environment across development and deployment.

## Amazon ECS and Fargate

The backend application runs on Amazon ECS using AWS Fargate.

The deployment includes:

- An ECS cluster.
- An ECS service.
- Fargate task definitions.
- Container image references from ECR.
- Application environment variables and secrets.
- CloudWatch logging.

The ECS service maintains the desired number of running tasks and integrates with the Application Load Balancer.

## GitHub Actions Workflows

The repository contains four GitHub Actions workflow files:

### 1. `build_ecr.yaml`

Responsible for building and publishing Docker images to Amazon ECR.

The workflow automates the container image delivery process.

### 2. `terraform.yaml`

Automates Terraform infrastructure workflows, allowing infrastructure configuration changes to be validated and deployed through GitHub Actions.

### 3. `frontend.yaml`

Handles the frontend deployment workflow.

### 4. `serverless.yaml`

Handles deployment automation for the serverless components.

## GitHub Actions Authentication

GitHub Actions authenticates with AWS using OpenID Connect (OIDC).

Instead of storing permanent AWS access keys in GitHub Secrets, the workflow assumes an IAM role and receives temporary AWS credentials.

The workflow requires appropriate GitHub permissions, including:

- `id-token: write`
- `contents: read`

IAM permissions are restricted to the actions required by the deployment process.

## Container Deployment Flow

The backend deployment process follows these stages:

1. A code change triggers the relevant GitHub Actions workflow.
2. The workflow builds the Docker image.
3. The image is tagged and pushed to Amazon ECR.
4. The ECS deployment workflow uses the published image.
5. ECS updates the service with the new task definition.
6. The Application Load Balancer routes traffic to healthy backend tasks.
7. CloudWatch collects application logs.

## IAM Roles

The architecture separates permissions based on responsibility:

- **GitHub Actions IAM role:** Allows CI/CD workflows to authenticate and perform authorized deployment operations.
- **ECS execution role:** Allows ECS to pull images from ECR, retrieve configured secrets, and publish logs.
- **ECS task role:** Provides application-level AWS permissions required by the running container.

This separation follows the principle of least privilege.
