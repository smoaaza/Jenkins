# Terraform Jenkins CI/CD Project

This project provisions a Jenkins-based CI/CD environment on AWS using Terraform. It creates the core networking and access layer, deploys a Jenkins server on an EC2 instance, places Jenkins behind an Application Load Balancer, and configures supporting AWS services such as Route 53 and ACM for DNS and HTTPS access.

The overall goal of this project is to automate the deployment workflow for a Python Flask REST API application. Jenkins acts as the automation server that can pull application code, run build or validation steps, and coordinate deployment into AWS infrastructure managed with Terraform.

## Related Repositories

- [Python REST based application using Flask](https://github.com/smoaaza/python-rest-based-application_flask) - Flask REST API application code that can be built, tested, and deployed through the Jenkins pipeline.
- [AWS infrastructure using Terraform](https://github.com/smoaaza/aws_infrastructure_using_terraform) - Terraform configuration for provisioning the AWS infrastructure used by the application.

## Project Overview

This repository focuses on the Jenkins infrastructure layer. It uses Terraform modules to create reusable AWS resources, including:

- VPC, public subnets, and private subnets
- Security groups for SSH, HTTP, HTTPS, and Jenkins access
- Jenkins EC2 instance with automated installation through user data
- Application Load Balancer and target group for Jenkins traffic
- Route 53 hosted zone records for Jenkins DNS
- ACM certificate configuration for HTTPS
- S3 remote backend support for Terraform state

Together with the Flask application repository and the AWS infrastructure repository, this project forms an end-to-end DevOps workflow:

1. Application code is maintained in the Flask REST API repository.
2. AWS infrastructure is defined and provisioned with Terraform.
3. Jenkins is provisioned with this repository and used to automate CI/CD tasks.
4. Code changes can be pulled, validated, and deployed through Jenkins into the AWS environment.

## Purpose

The project demonstrates how to combine Terraform, AWS, Jenkins, and a Python Flask application into a practical DevOps pipeline. It separates application code, infrastructure code, and CI/CD tooling into dedicated repositories while keeping them connected as part of one deployment workflow.
