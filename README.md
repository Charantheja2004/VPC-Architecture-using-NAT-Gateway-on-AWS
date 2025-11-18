# VPC-Architecture-using-NAT-Gateway-on-AWS
📌 Project Title

VPC Architecture Using NAT Gateway on AWS

📘 Overview
This project demonstrates how to design and deploy a secure and scalable Virtual Private Cloud (VPC) architecture in AWS using a NAT Gateway.
The architecture ensures that private EC2 instances can access the internet securely (for updates, package installation, etc.) without exposing them to public traffic.

This setup is commonly used in real-world production-grade cloud environments.

🏗 Architecture Summary

The project includes the following AWS components:

✔ VPC (10.0.0.0/16)

A logically isolated AWS cloud network.

✔ Public Subnet

Contains:NAT Gateway

Internet-accessible resources (if needed)

✔ Private Subnet

Contains:Backend EC2 instances

Internal application workloads

✔ Internet Gateway

Allows public subnets to communicate with the internet.

✔ NAT Gateway

Enables private instances to initiate outbound internet communication via a public Elastic IP.

✔ Route Tables

Public Route Table → IGW

Private Route Table → NAT Gateway

🎯 Objective

Build a secure multi-tier AWS environment where:

Private workloads stay isolated

Outbound internet access is controlled

Best security practices are followed

Networking is optimized for performance and scalability

📝 Key Features

Highly secure private subnet architecture

Internet access enabled through NAT Gateway

No direct public IPs for backend servers

Follows AWS Well-Architected Framework

Supports high-availability (multi-AZ optional)

🚀 Steps to Deploy

Create a VPC with CIDR: 10.0.0.0/16

Create Public and Private subnets

Create and attach an Internet Gateway

Launch a NAT Gateway in Public Subnet

Create a Public Route Table → Route 0.0.0.0/0 → IGW

Create a Private Route Table → Route 0.0.0.0/0 → NAT Gateway

Launch EC2 instance(s) in Private Subnet

Test outbound internet access from private instance (e.g., ping, yum update)
