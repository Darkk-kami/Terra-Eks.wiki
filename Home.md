# Technical Documentation: Cloud Infrastructure with Terraform & EKS

## Project Overview
This project uses Terraform and AWS to automate cloud infrastructure deployment. It creates a highly available and secure VPC, configures an EKS Cluster for Kubernetes apps, integrates S3 for log storage, and uses Lambda to process log files. The purpose is to give a practical example of cloud infrastructure automation, deployment, and monitoring.

The project will address the following major areas:
* Infrastructure as Code (IaC): Defining and managing AWS infrastructure with Terraform.
* Kubernetes orchestration: Deploying and managing applications on EKS.
* CI/CD Pipelines automate deployment operations.
* Monitoring and observability: Ensures application and infrastructure health.

## Workflow
Here’s an outline of the project workflow:

* Provision AWS Infrastructure: Use Terraform modules to create VPCs, subnets, EKS clusters, and supporting resources.
* Deploy Application to Kubernetes: Deploy a sample multi-tier application to EKS.
* Automate with CI/CD: Use a Github Actions to automate infrastructure and application deployment.
* Monitor & Observe: Use monitoring tools to ensure stability and performance.


## Architecture Breakdown


Each section in this wiki will guide you through the project setup, deployment steps, and code structure.



Head over to the [Prerequisite section](https://github.com/Darkk-kami/Terra-Eks/wiki/2.-Prerequisites) to review the essential software installations, AWS CLI setup, and permissions required for this project. Following the prerequisites will help streamline the deployment process and minimize potential setup issues.

