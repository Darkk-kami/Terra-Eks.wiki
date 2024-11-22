# Technical Documentation

## Project Overview
This project uses Terraform and AWS to automate cloud infrastructure deployment. It creates a highly available and secure VPC, configures an EKS Cluster for Kubernetes apps, integrates S3 for log storage, and uses Lambda to process log files. The purpose is to give a practical example of cloud infrastructure automation, deployment, and monitoring.

The project will address the following major areas:
* Infrastructure as Code (IaC): Defining and managing AWS infrastructure with Terraform.
* Kubernetes orchestration: Deploying and managing applications on EKS.
* CI/CD Pipelines automate deployment operations.

## Workflow
Here’s an outline of the project workflow:

* Provision AWS Infrastructure: Use Terraform modules to create VPCs, subnets, EKS clusters, and supporting resources.
* Deploy Application to Kubernetes: Deploy a sample application to EKS.
* Automate with CI/CD: Use Github Actions to automate infrastructure and application deployment.


## Architecture Breakdown
### Services Configured Outside Terraform
We configure these services independently of Terraform because they are foundational or immutable, ensuring constant operations and state management
1. S3 Bucket for Terraform Backend
This bucket contains the Terraform state file, which tracks the current status of the infrastructure. This guarantees that any modifications to the infrastructure are safely handled and recorded.
* Versioning: enabled to preserve previous states.
* Access Control: restricted to only those with administrative roles.

2. SNS Topic for Notifications
Sends email notifications whenever changes are made to the Terraform state (e.g., `terraform apply`). This provides visibility into infrastructure updates and potential errors.

### Terraform Provisioned Infrastructure
Once the core services are established, Terraform is used to deploy and manage the remaining cloud infrastructure. The resources are organized logically, beginning with the VPC, which serves as the foundation of the architecture.
1. Virtual Private Cloud (VPC)
The VPC is the first resource provisioned by Terraform and provides a secure, isolated network for the infrastructure.
* Components:
1.1 Subnets:
* Public Subnet: For internet-facing resources (e.g., load balancers).
* Private Subnet: For internal resources (e.g., EKS worker nodes)


Each section in this wiki will guide you through the project setup, deployment steps, and code structure.



Head over to the [Prerequisite section](https://github.com/Darkk-kami/Terra-Eks/wiki/2.-Prerequisites) to review the essential software installations, AWS CLI setup, and permissions required for this project. Following the prerequisites will help streamline the deployment process and minimize potential setup issues.

