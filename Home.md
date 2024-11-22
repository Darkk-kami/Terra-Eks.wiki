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
![arch](https://github.com/user-attachments/assets/7e11603e-b327-4ee1-9711-635cf9296712)
 

## Services Configured Outside Terraform
We configure these services independently of Terraform because they are foundational or immutable, ensuring constant operations and state management

### S3 Buckets for Terraform Backend
This bucket contains the Terraform state file, which tracks the current status of the infrastructure. This guarantees that any modifications to the infrastructure are safely handled and recorded.
* Versioning: enabled to preserve previous states.
* Access Control: restricted to only those with administrative roles.

### S3 Replication Bucket
Acts as the destination for replicated logs from the terraform provisioned bucket.

### SNS Topic for Notifications
Sends email notifications whenever changes are made to the Terraform state (e.g., `terraform apply`). This provides visibility into infrastructure updates and potential errors.

## Terraform Provisioned Infrastructure
Once the core services are established, Terraform is used to deploy and manage the remaining cloud infrastructure. The resources are organized logically, beginning with the VPC, which serves as the foundation of the architecture.

### Virtual Private Cloud (VPC)
The VPC is the first resource provisioned by Terraform and provides a secure, isolated network for the infrastructure.
#### Components:

* Subnets:
  * Public Subnet: For internet-facing resources (e.g., load balancers).
  * Private Subnet: For internal resources (e.g., EKS worker nodes)

* Internet Gateway:
  * Attached to the VPC to enable public internet access for resources in public subnets.

*  NAT Gateway:
  * Enables resources in private subnets to access the internet securely without being exposed directly.

* S3 VPC Endpoint:
  * Allows private communication between the VPC and S3 without traversing the public internet.

#### Best Practices
* CIDR Range: Designed with a broad enough range to allow scaling (e.g., /16).
* Flow Logs: Can be enabled for network monitoring and troubleshooting.


### EKS Cluster
The Amazon Elastic Kubernetes Service (EKS) cluster is created when the VPC is established. It provides a framework for delivering containerized applications, providing scalability, robustness, and integration with other AWS services.
#### Purpose
* Host Kubernetes workloads in a managed AWS environment.
* Automate node management, scaling, and updates with minimal operational overhead.
* Enable secure and efficient interaction with other AWS services (e.g., S3, Lambda) through IAM roles and policies.

#### Components
* EKS Control Plane (AWS Managed)
  * The control plane (master nodes) is managed by AWS, ensuring high availability and eliminating the need for manual management.

* Worker Nodes (Customer Managed)
  * Managed node groups provisioned within the private subnets.
  * Configured with IAM Roles for interaction with AWS services.

* Kubernetes Deployment
  * Kubernetes manifests (e.g., Deployments, Services) are used to deploy containerized applications onto the EKS cluster.
  * Applications can securely interact with S3 buckets (for log writing) or other AWS services through IAM policies.

### IAM Policies and Roles (EKS Cluster)
IAM policies are critical for ensuring secure and controlled access to AWS resources. In this architecture, the following policies are configured:

#### EKS Service Role
* Grants the EKS control plane permissions to manage and interact with AWS resources (e.g., scaling worker nodes, creating network interfaces).

#### Node Instance Role:
* Grants worker nodes the ability to interact with AWS services like S3, CloudWatch, and the EKS API server.

#### Autoscaling Policy
* Allows the EKS cluster to automatically scale worker nodes based on resource demand.
* Cluster Autoscaler is deployed as a Kubernetes pod.
* Interacts with the AWS Auto Scaling Groups (ASGs) to increase or decrease the number of worker nodes.
* A specific role is created for the autoscaler pod to manage the ASG

### S3 Bucket (Log Bucket)
Serves as the primary storage for logs generated by the application running on the EKS cluster.

* Configured with a replication rule to copy objects to a Replication Bucket
* Uses an IAM role specifically created for the replication process.
* Grants write permissions to the Kubernetes pods responsible for sending logs.


***

Each section in this wiki will guide you through the project setup, deployment steps, and code structure.


Head over to the [Prerequisite section](https://github.com/Darkk-kami/Terra-Eks/wiki/2.-Prerequisites) to review the essential software installations, AWS CLI setup, and permissions required for this project. Following the prerequisites will help streamline the deployment process and minimize potential setup issues.

