# CloudTask – Troubleshooting Journal

This document records practical troubleshooting challenges encountered while building, deploying, and maintaining CloudTask, a three-tier cloud application hosted on AWS.

The incidents cover container deployment, networking, IAM permissions, database connectivity, serverless integration, Terraform, and CI/CD.

The goal is to document how I investigated failures, identified broken service boundaries, and improved the reliability of the infrastructure.

---

## Incident Index

| # | Incident | Area |
|---|---|---|
| 1 | ECS tasks failed during ECR image initialization | ECS / ECR |
| 2 | ECS tasks failed because CloudWatch log group was missing | ECS / CloudWatch |
| 3 | ECS execution role could not retrieve database credentials | IAM / Secrets Manager |
| 4 | Application database health check returned HTTP 503 | RDS / PostgreSQL |
| 5 | Application returned `42P01: relation "tasks" does not exist` | PostgreSQL |
| 6 | API Gateway could not invoke Lambda | API Gateway / Lambda |
| 7 | API Gateway route configuration and path mismatch | API Gateway |
| 8 | GitHub Actions deployment encountered IAM permission errors | IAM / CI/CD |
| 9 | GitHub Actions could not pass IAM roles | IAM |
| 10 | Deployment workflow lacked ECS service inspection permission | ECS / IAM |
| 11 | Lambda deployment workflow lacked code-update permission | Lambda / IAM |
| 12 | Lambda dependency installation failed with `npm ci` | Node.js / CI/CD |
| 13 | ECR immutable image tags caused deployment constraints | ECR / CI/CD |
| 14 | Terraform and CI/CD competed over ECS task definition changes | Terraform / ECS |
| 15 | IAM policy size limitations affected deployment permissions | IAM |
| 16 | Terraform deployment encountered missing AWS permissions | Terraform / IAM |
| 17 | ECS deployment configuration was incompatible with provider settings | Terraform / ECS |
| 18 | Local Docker and Docker Compose testing | Docker / Application |
| 19 | End-to-end troubleshooting across CloudTask architecture | AWS Architecture |

---

## 1. ECS Tasks Failed During ECR Image Initialization

**Problem**

ECS tasks failed during initialization with a `ResourceInitializationError`. The error indicated that the container could not retrieve its image from Amazon ECR.

The task encountered a connection timeout while attempting to reach an ECR endpoint over port 443.

**Investigation**

I investigated the networking path between the ECS tasks and ECR.

I checked:

- Whether the ECS tasks were running in private subnets.
- Whether ECR API and ECR Docker Registry VPC endpoints were configured.
- Whether the S3 gateway endpoint was available for image-layer downloads.
- Whether endpoint security groups allowed inbound HTTPS traffic on port 443.
- Whether the relevant route tables and security group rules were correct.

**Resolution**

I addressed the private connectivity requirements by reviewing the VPC endpoint configuration and ensuring that the required endpoint access and HTTPS security group rules were in place.

**Lesson Learned**

Running ECS tasks in private subnets requires a working path to AWS services such as ECR. Without NAT connectivity or correctly configured VPC endpoints, tasks may fail before the application container starts.

---

## 2. ECS Tasks Failed Because the CloudWatch Log Group Was Missing

**Problem**

ECS tasks failed during startup because the configured CloudWatch log group did not exist.

The ECS task definition referenced a log group that had not yet been created.

**Investigation**

I inspected the ECS task definition and checked the configured CloudWatch logging driver.

I also reviewed:

- The CloudWatch log group configuration.
- The ECS task execution role.
- Terraform resource dependencies.
- ECS service events and stopped task reasons.

**Resolution**

I ensured that Terraform created the CloudWatch log group before deploying the ECS task definition.

I also verified that the execution role had the permissions required to publish container logs.

**Lesson Learned**

Infrastructure dependencies matter. A task definition can reference a valid logging configuration, but the underlying log group must exist and the execution role must have the necessary permissions.

---

## 3. ECS Execution Role Could Not Retrieve Database Credentials

**Problem**

ECS tasks encountered an issue retrieving database credentials from AWS Secrets Manager during startup.

The required Secrets Manager permission had been associated with the wrong IAM role.

**Investigation**

I reviewed the difference between the ECS task execution role and task role.

- The execution role is used by ECS to perform startup operations, including retrieving secrets referenced in the task definition.
- The task role provides AWS permissions to the application code running inside the container.

I checked the IAM policies attached to both roles.

**Resolution**

I assigned the required `secretsmanager:GetSecretValue` permission to the ECS task execution role.

Where a customer-managed KMS key is used to encrypt the secret, the execution role may also require the appropriate `kms:Decrypt` permission.

**Lesson Learned**

Understanding the difference between the ECS execution role and task role is important when troubleshooting permissions.

Permissions should be assigned to the role responsible for performing the operation.

---

## 4. Application Database Health Check Returned HTTP 503

**Problem**

The application health endpoint returned a successful response, but the database health endpoint returned HTTP 503.

The PostgreSQL connection error indicated that the server rejected a connection because encryption was not being used.

The error included:

`no pg_hba.conf entry ... no encryption`

**Investigation**

I separated application health from database connectivity.

I checked:

- The RDS endpoint and port.
- The database name and username.
- The credentials supplied through Secrets Manager.
- The RDS security group inbound rule for PostgreSQL port 5432.
- The PostgreSQL SSL configuration used by the Node.js application.

**Resolution**

I addressed the PostgreSQL SSL/TLS connection configuration so that the application could establish an encrypted connection to RDS.

**Lesson Learned**

A healthy application endpoint does not guarantee that its database dependency is healthy.

When troubleshooting an application, each dependency should be tested independently.

---

## 5. Application Returned `42P01: relation "tasks" does not exist`

**Problem**

The application returned an HTTP 500 error when attempting to create a task.

The PostgreSQL error indicated:

`42P01: relation "tasks" does not exist`

This meant PostgreSQL could not find the referenced table in the database schema being queried.

**Investigation**

I investigated the database initialization process.

I checked:

- Whether the application was connecting to the expected database.
- Whether the `tasks` table existed.
- Whether the database initialization SQL file contained the required table definition.
- Whether the database initialization process had executed successfully.
- Whether an existing persistent database volume prevented initialization scripts from running again.

**Resolution**

I reviewed the database initialization process and the SQL schema responsible for creating the required table.

An important consideration was that PostgreSQL Docker initialization scripts normally execute only when the database data directory is initialized for the first time. Existing persistent volumes can therefore retain an older schema.

**Lesson Learned**

Application deployment and database schema management are separate concerns.

A running database does not automatically mean that the required tables and schema exist.

---

## 6. API Gateway Could Not Invoke Lambda

**Problem**

The Lambda function worked when invoked directly, but requests through API Gateway failed.

**Investigation**

I investigated the integration between API Gateway and Lambda.

I checked:

- The API Gateway integration configuration.
- The Lambda function ARN.
- The API Gateway route configuration.
- The Lambda resource-based permission policy.
- Whether API Gateway was authorized to invoke the function.

**Resolution**

I configured the required Lambda resource-based permission to allow API Gateway to invoke the function.

**Lesson Learned**

An IAM execution role and a Lambda resource-based policy serve different purposes.

The execution role controls what the Lambda function can access, while the resource-based policy controls which external services can invoke it.

---

## 7. API Gateway Route Configuration and Path Mismatch

**Problem**

Some serverless API requests did not reach the expected Lambda functionality because the configured API Gateway route paths did not match the paths expected by the application.

One route contained a spelling mistake:

`/activiities/{id}`

The intended path was:

`/activities/{id}`

**Investigation**

I compared the API Gateway routes with the Lambda handler and frontend request paths.

I reviewed:

- The HTTP methods configured for each route.
- The API Gateway stage.
- The Lambda integration.
- The resource path.
- The frontend API request URLs.

**Resolution**

I aligned the route configuration and request paths with the intended API structure.

**Lesson Learned**

API Gateway routes, Lambda integrations, and frontend request paths must agree.

A small spelling difference in an endpoint can cause requests to fail even when the Lambda function itself is working correctly.

---

## 8. GitHub Actions Deployment Encountered IAM Permission Errors

**Problem**

GitHub Actions workflows encountered AWS `AccessDenied` errors while deploying infrastructure and application updates.

The workflows used GitHub OIDC to authenticate with AWS rather than storing long-lived AWS access keys.

**Investigation**

I reviewed:

- The GitHub Actions workflow permissions.
- The OIDC identity provider configuration.
- The IAM role trust policy.
- The permissions attached to the deployment role.
- The AWS API operation reported in each error.

I used the AWS error messages to identify which actions were missing.

**Resolution**

I updated the relevant IAM policies to grant the deployment workflows the permissions required for their intended operations.

I kept permissions scoped to the resources and actions needed by the workflows.

**Lesson Learned**

Successful OIDC authentication does not automatically grant permission to perform AWS operations.

Authentication and authorization are separate stages.

---

## 9. GitHub Actions Could Not Pass IAM Roles

**Problem**

A GitHub Actions workflow encountered an `iam:PassRole` permission error when deploying ECS resources.

**Investigation**

I checked:

- The IAM role assumed by GitHub Actions.
- The ECS task execution role.
- The ECS task role.
- The deployment workflow's IAM permissions.

I confirmed that the deployment role needed permission to pass the appropriate ECS roles to the ECS service.

**Resolution**

I added a scoped `iam:PassRole` permission for the required ECS roles and restricted the permission using the `iam:PassedToService` condition.

**Lesson Learned**

`iam:PassRole` allows an AWS principal to pass an IAM role to an AWS service.

It does not grant the principal all the permissions associated with that role.

---

## 10. Deployment Workflow Lacked ECS Service Inspection Permission

**Problem**

A GitHub Actions deployment workflow encountered an access-denied error when attempting to inspect an ECS service.

**Investigation**

I reviewed the AWS CLI command used in the deployment workflow and identified the missing permission.

The workflow required permission to describe the ECS service and inspect its deployment status.

**Resolution**

I added the required `ecs:DescribeServices` permission to the deployment IAM policy, scoped to the relevant ECS resources where supported.

**Lesson Learned**

Deployment workflows need both deployment permissions and appropriate read permissions to verify deployment status.

---

## 11. Lambda Deployment Workflow Lacked Code-Update Permission

**Problem**

The serverless deployment workflow encountered an IAM permission error when attempting to update the Lambda function code.

**Investigation**

I reviewed the GitHub Actions workflow and the IAM policy attached to its OIDC deployment role.

I identified that the workflow needed permission to update the Lambda function code.

**Resolution**

I added the required `lambda:UpdateFunctionCode` permission and scoped it to the intended Lambda function.

**Lesson Learned**

Serverless deployment permissions should be separated from unrelated infrastructure permissions where practical.

Least privilege makes deployment roles easier to review and maintain.

---

## 12. Lambda Dependency Installation Failed with `npm ci`

**Problem**

The Lambda deployment workflow failed during dependency installation.

The `npm ci` command could not complete because the required package lock file was missing from the Lambda project directory or the command was being executed from the wrong working directory.

**Investigation**

I checked:

- The Lambda project directory.
- The location of `package.json`.
- Whether `package-lock.json` existed.
- The workflow's working directory.
- The dependency installation command.

**Resolution**

I reviewed the Lambda project structure and ensured that dependency installation was executed from the correct directory with the required package lock file available.

**Lesson Learned**

`npm ci` requires a compatible lock file.

CI/CD workflows should use the correct working directory and commit dependency lock files to ensure reproducible builds.

---

## 13. ECR Immutable Image Tags Caused Deployment Constraints

**Problem**

The ECR repository used immutable image tags.

During deployment, attempting to push an image using an existing tag caused a conflict because immutable tags cannot be overwritten.

**Investigation**

I reviewed the ECR repository configuration and the image-tagging strategy used by GitHub Actions.

I identified that the workflow needed unique image tags for each build.

**Resolution**

I used unique commit-based image tags rather than repeatedly pushing to an existing immutable tag.

This allowed each deployment to reference a specific image version.

**Lesson Learned**

Immutable image tags improve deployment traceability and prevent accidental overwriting of previously published images.

A CI/CD pipeline should use a consistent image-versioning strategy.

---

## 14. Terraform and CI/CD Competed Over ECS Task Definition Changes

**Problem**

Terraform and the application deployment workflow both managed aspects of ECS task definition and service configuration.

This created a potential conflict because Terraform could attempt to restore configuration that had been changed by the CI/CD deployment.

**Investigation**

I reviewed:

- The Terraform ECS service and task definition resources.
- The GitHub Actions deployment workflow.
- The process used to register new task definition revisions.
- The ownership of infrastructure and application deployment changes.

**Resolution**

I reviewed the deployment ownership boundaries so that Terraform managed infrastructure while the application deployment workflow handled application image updates.

**Lesson Learned**

Infrastructure as Code and CI/CD should have clearly defined responsibilities.

Without clear ownership, deployment tools can unintentionally overwrite one another's changes.

---

## 15. IAM Policy Size Limitations Affected Deployment Permissions

**Problem**

The deployment IAM policy became difficult to maintain as more permissions were added.

IAM policy size limitations became a concern.

**Investigation**

I reviewed the structure of the deployment permissions and identified opportunities to separate permissions according to their purpose.

**Resolution**

I organized permissions into separate policy documents, grouping related actions into areas such as:

- Compute permissions.
- Storage permissions.
- DNS permissions.
- Serverless permissions.

This made the permissions easier to manage and review.

**Lesson Learned**

IAM policies should be organized logically and kept as small and specific as practical.

AWS has different size quotas for inline policies and managed policies, so splitting policies should be done with the correct quota in mind.

---

## 16. Terraform Deployment Encountered Missing AWS Permissions

**Problem**

Terraform deployments encountered AWS access-denied errors while managing infrastructure resources.

**Investigation**

I reviewed the Terraform deployment workflow and identified the AWS operations that required additional permissions.

I examined the AWS error messages and the IAM policy attached to the Terraform deployment role.

**Resolution**

I reviewed the missing permissions and updated the relevant IAM policies to support the intended Terraform operations.

**Lesson Learned**

Terraform requires permissions for the AWS API operations associated with the resources it manages.

A deployment role should have sufficient permissions for its responsibilities without receiving unrestricted administrative access.

---

## 17. ECS Deployment Configuration Was Incompatible with Provider Settings

**Problem**

Terraform encountered an ECS deployment configuration issue involving the deployment controller settings and the AWS provider configuration.

**Investigation**

I reviewed the ECS service resource configuration and the Terraform AWS provider version.

I identified that the configured deployment controller was not suitable for the intended deployment approach.

**Resolution**

I changed the ECS deployment controller configuration to use the rolling deployment approach and aligned the Terraform configuration with the selected AWS provider version.

**Lesson Learned**

Terraform configuration must remain compatible with the AWS provider version and the AWS resource configuration being deployed.

Provider documentation and resource arguments should be checked when Terraform reports unsupported or incompatible settings.

---

## 18. Local Docker and Docker Compose Testing

**Problem**

Before deploying application changes to AWS, I needed to validate that the backend application and its database dependencies worked correctly in a local container environment.

**Investigation**

I used Docker and Docker Compose to validate:

- Backend container startup.
- Application environment variables.
- Container networking.
- PostgreSQL connectivity.
- Database initialization.
- Application health endpoints.
- Application-to-database communication.

**Resolution**

I used local container testing to identify application and configuration issues before deploying changes to ECS.

This provided a faster way to test application behavior without repeatedly provisioning or modifying AWS infrastructure.

**Lesson Learned**

Local Docker testing is useful for separating application-level problems from AWS infrastructure problems.

It also helps reduce unnecessary cloud deployments and costs during development.

---

## 19. End-to-End Troubleshooting Across CloudTask Architecture

CloudTask consists of multiple AWS services connected through defined dependencies.

When an application request fails, troubleshooting should begin at the first relevant service boundary rather than assuming that the application itself is responsible.

### Main application request flow

`Route 53 → Application Load Balancer → Target Group → ECS Service → ECS Task → Container → Node.js Application → RDS PostgreSQL`

For a failed request, I would investigate:

1. DNS resolution and Route 53 records.
2. ALB listener rules and target group configuration.
3. Target health and health check configuration.
4. ECS service events and running task count.
5. ECS stopped task reasons.
6. Container startup and application logs in CloudWatch.
7. Application environment variables and database credentials.
8. RDS connectivity, security groups, and PostgreSQL configuration.

### Serverless request flow

`API Gateway → Route → Lambda Integration → Lambda Function → IAM Permissions → DynamoDB`

For serverless failures, I would investigate:

1. API Gateway route and HTTP method.
2. API Gateway stage and deployment.
3. Lambda integration configuration.
4. Lambda invocation permissions.
5. Lambda execution role.
6. Lambda environment variables.
7. CloudWatch Lambda logs.
8. DynamoDB table name and access permissions.

### CI/CD deployment flow

`GitHub Actions → GitHub OIDC → AWS IAM Role → AWS API → Deployment`

For deployment failures, I would investigate:

1. Workflow execution and job logs.
2. GitHub Actions token permissions.
3. OIDC trust relationship.
4. IAM role permissions.
5. AWS API access-denied messages.
6. ECR image publication.
7. ECS service deployment events.
8. Application health after deployment.

---

## 20. General Troubleshooting Lessons

Building and troubleshooting CloudTask reinforced several important engineering practices.

**1. Running does not always mean healthy**

An ECS task can be running while the application is unable to communicate with RDS or another dependency.

**2. Investigate the actual error**

Error messages, ECS service events, stopped task reasons, and CloudWatch logs provide useful evidence. Troubleshooting should be based on that evidence rather than assumptions.

**3. Check service boundaries**

When multiple AWS services communicate, investigate each connection independently.

**4. Understand IAM roles**

The ECS execution role, task role, Lambda execution role, and GitHub Actions deployment role have different responsibilities.

**5. Use least privilege**

Grant only the permissions required for a specific operation and scope them to the relevant resources wherever possible.

**6. Use Infrastructure as Code consistently**

Terraform makes infrastructure repeatable and easier to review, but resource dependencies and ownership boundaries must be properly managed.

**7. Test before deploying**

Docker and Docker Compose provide a useful local testing environment before changes are deployed to AWS.

**8. Use AWS monitoring and diagnostic tools**

Useful troubleshooting tools include:

- Amazon CloudWatch Logs.
- ECS service events.
- ECS stopped task reasons.
- AWS CLI.
- AWS CloudTrail.
- IAM policy simulator.
- IAM Access Analyzer.
- Terraform plan and apply output.

---

## Conclusion

CloudTask provided practical experience building and troubleshooting a multi-service AWS environment.

The project involved resolving issues across container networking, ECS deployments, IAM permissions, PostgreSQL connectivity, API Gateway integrations, Lambda, Terraform, and GitHub Actions.

More importantly, it improved my understanding of how individual AWS services depend on one another.

My approach to troubleshooting is to identify the failing component, inspect the available evidence, isolate the broken service boundary, verify permissions and configuration, and test the resolution before considering the issue closed.
