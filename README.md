# Secure Multi-Tier VPC Architecture on AWS

## Overview
Designed and deployed a production-style multi-tier network on AWS using a custom VPC. 
Separated public and private resources across 2 Availability Zones with secure Bastion 
Host SSH access.

## AWS Services Used
`VPC` `EC2` `IAM` `Internet Gateway` `NAT Gateway` `Route Tables` `Security Groups`

## Architecture
- Custom VPC (CIDR: 10.0.0.0/16) with 2 public + 2 private subnets across 2 AZs
- Internet Gateway for public subnet access
- NAT Gateway for private instance outbound traffic
- Bastion Host EC2 in public subnet for secure SSH tunneling to private instances
- Strict Security Group rules per tier — no direct internet exposure to backend

## Key Achievements
- Isolated 100% of backend EC2 instances from direct internet access
- Configured least-privilege IAM roles — no hardcoded credentials
- Validated end-to-end connectivity: public EC2 ↔ internet, private EC2 ↔ NAT ↔ internet

## Skills Demonstrated
Cloud Networking | Subnetting | IAM Security | Linux Administration | AWS CLI
