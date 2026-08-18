# Deployment / Recreation Notes

## Important

The original AWS deployment has been terminated.

This document is a conceptual recreation guide, not a claim that the original environment can be reproduced byte-for-byte from the preserved project files.

## Historical Architecture

The original project used:

- Region: `ap-south-1`
- Custom VPC
- Multiple Availability Zones
- Public/private subnets
- Internet Gateway
- NAT Gateway
- Application Load Balancer
- Target Group
- EC2
- Auto Scaling
- Security Groups
- IAM
- CloudWatch
- S3
- EFS
- Route 53
- HTTPS/ACM
- VPC Endpoints

## Before Recreating

The original diagram contains a historical overlapping subnet CIDR:

`10.0.0.0/19`

is shown for both Public Subnet A and Private Data Subnet C.

Do **not** copy that CIDR allocation directly.

Design and validate a new non-overlapping subnet plan before creating the VPC.

## High-Level Recreation Sequence

1. Design a valid non-overlapping VPC CIDR/subnet plan.
2. Create the VPC.
3. Create public and private subnets across the required Availability Zones.
4. Configure routing and the Internet Gateway.
5. Configure NAT connectivity for private resources where required.
6. Create appropriate Security Groups and NACLs.
7. Provision EC2 application instances.
8. Install/configure the web application.
9. Create a Target Group.
10. Register healthy EC2 targets.
11. Create/configure the Application Load Balancer.
12. Configure Auto Scaling.
13. Configure S3/EFS according to the intended use.
14. Configure VPC Endpoints where required.
15. Configure Route 53 and HTTPS/ACM if recreating the DNS/TLS layer.
16. Configure IAM permissions.
17. Configure CloudWatch monitoring.
18. Test the application through the load balancer.
19. Record the configuration and evidence.
20. Terminate resources when finished if the environment is only for training.

Exact historical values should not be assumed from this guide.
