# Introduction
Multi-Tier Application Infrastructure on AWS with Kubernetes

A sample project that demonstrates Terraform, AWS, and Kubernetes by creating an automated, scalable infrastructure for a multi-tier application. The goal is to showcase end-to-end DevOps processes, including infrastructure provisioning, deployment, monitoring, and scaling, with industry-standard tools.

# Project Overview
In this project, Terraform is used to define, provision, and manage the AWS infrastructure. This infrastructure enables a Kubernetes cluster deployed using Amazon Elastic Kubernetes Service (EKS), which will host a containerized multi-tier application.

The project will address the following major areas:
* Infrastructure as Code (IaC): Defining and managing AWS infrastructure with Terraform.
* Kubernetes orchestration: Deploying and managing applications on EKS.
* CI/CD Pipelines automate deployment operations.
* Monitoring and observability: Ensures application and infrastructure health.

# Workflow
Here’s an outline of the project workflow:

* Provision AWS Infrastructure: Use Terraform modules to create VPCs, subnets, EKS clusters, and supporting resources.
* Deploy Application to Kubernetes: Deploy a sample multi-tier application to EKS.
* Automate with CI/CD: Use a CI/CD pipeline to automate infrastructure and application deployment.
* Monitor & Observe: Use monitoring tools to ensure stability and performance.



Each section in this wiki will guide you through the project setup, deployment steps, and code structure.



Head over to the [Prerequisite section](https://github.com/Darkk-kami/Terra-Eks/wiki/2.-Prerequisites) to review the essential software installations, AWS CLI setup, and permissions required for this project. Following the prerequisites will help streamline the deployment process and minimize potential setup issues.

