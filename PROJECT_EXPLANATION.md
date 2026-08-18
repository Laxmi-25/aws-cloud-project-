# Project Explanation

## 1. Assignment

The original training assignment was:

> Design and Implement a Highly Available and Scalable Web Application Architecture on AWS.

The project was completed during AWS Cloud Computing training at CTTC Bhubaneswar.

## 2. What Was Built

A customer-facing static service-booking demonstration website for bathroom and toilet cleaning was used as the application.

The AWS architecture was actually created, deployed and tested during the training.

Three EC2 instances hosted the same web application.

## 3. Why Multiple EC2 Instances?

The purpose was to avoid depending on one application server.

The same application was placed on multiple EC2 instances so that the load balancer could route requests to healthy registered targets.

The instances should not be described as permanently active primary/backup servers. In an ALB Target Group, healthy registered instances can serve traffic according to the load balancer's configuration.

## 4. Why an Application Load Balancer?

The ALB provided:

- A common entry point
- Traffic distribution
- Health-based target routing
- Reduced dependency on one EC2 instance
- Better availability

A user accesses the load-balancer entry point rather than selecting an individual EC2 server.

## 5. Target Group

The Target Group was the logical collection of EC2 targets associated with the load balancer.

It allows the load balancer to evaluate registered targets and route traffic to healthy targets.

## 6. Auto Scaling

The Auto Scaling Group was used to manage EC2 capacity and support scalability.

The exact historical scaling parameters are not available, so this repository does not claim numerical thresholds or capacity values.

## 7. VPC

The VPC provided the network boundary for the AWS architecture.

The diagram documents VPC CIDR `10.0.0.0/16` in `ap-south-1`.

## 8. Public and Private Subnets

The design separated public-facing networking from private application resources.

The public tier contained the internet-facing networking components represented by the diagram, while the private application tier contained the EC2 instances.

## 9. Availability Zones

The architecture used:

- `ap-south-1a`
- `ap-south-1b`
- `ap-south-1c`

Using multiple AZs reduced dependence on one Availability Zone.

## 10. Internet Gateway

The Internet Gateway provided the VPC's connection to the internet-facing networking layer.

## 11. NAT Gateway

NAT Gateway was used for outbound connectivity from private resources according to the architecture.

No exact NAT Gateway IDs or routing rules are claimed.

## 12. S3 and EFS

S3 and EFS were used as part of the project architecture.

The exact storage configuration is not reproduced because the historical bucket/file-system identifiers and settings are not available.

Conceptually:

- S3 provides object storage.
- EFS provides shared file-system storage.

## 13. Route 53

Route 53 was used as the DNS component of the application architecture.

No historical domain name or DNS record is invented.

## 14. HTTPS and ACM

HTTPS was used for encrypted application-layer communication.

ACM was used as part of the HTTPS setup.

No certificate ARN, domain, validation method or TLS policy is claimed.

## 15. VPC Endpoints

VPC Endpoints were used to provide private connectivity to supported AWS services.

The supplied diagram specifically represents an S3 Gateway Endpoint.

## 16. IAM

IAM provided AWS identity and permission management.

The repository does not invent the historical users, roles or policies.

## 17. Security Groups and NACLs

Security Groups provided resource/instance-level network controls.

Network ACLs were also represented in the architecture for subnet-level control.

Exact rules are not claimed.

## 18. CloudWatch

CloudWatch was used for monitoring/observability.

The diagram represents metrics, logs and alarms, but no exact alarm thresholds or dashboard names are claimed.

## 19. Testing

The application was accessed through the AWS architecture during training to confirm that it was reachable and functioning.

No formal load-testing benchmark was retained.

## 20. Why Is the Project Not Live?

The AWS resources were intentionally terminated after the training project was completed.

The reason was cost management: training credits were limited, and resources such as EC2, load balancing and NAT infrastructure could continue generating charges. Remaining credits were needed for exploration of other AWS services.

This is intentional cleanup, not evidence that the project failed.

## 21. Database

Database integration was not completed.

The presence of a private data subnet tier in the architecture must not be interpreted as proof that RDS or another production database was connected to the application.

---

# Interview Questions and Answers

## What problem did you solve?

I designed an AWS architecture for a customer-facing web application where availability, redundancy and scalability were important. The goal was to avoid relying on one EC2 server and demonstrate how AWS networking, load balancing and Auto Scaling can support a resilient application.

## Why did you use AWS?

AWS provided the infrastructure services needed to demonstrate compute, networking, load balancing, scaling, storage, DNS, security and monitoring in one cloud environment.

## Why EC2?

EC2 provided virtual servers on which I could host the static web application and configure multiple identical application instances.

## Why three EC2 instances?

Three identical instances provided redundancy and allowed the Application Load Balancer to route requests among multiple healthy targets instead of depending on one server.

## Why an Application Load Balancer?

It provided a common entry point and distributed requests to registered healthy targets.

## What is a Target Group?

A Target Group is the collection of registered targets that the load balancer can route traffic to. In this project the targets were EC2 application instances.

## What happens if one EC2 instance fails?

If a registered target becomes unhealthy, the load balancer's health checks can detect that condition and stop routing traffic to that unhealthy target while healthy targets remain available.

## Why were all applications identical?

So the user receives the same application regardless of which healthy EC2 target handles the request.

## What is Auto Scaling?

Auto Scaling manages compute capacity according to configured scaling behavior and can help maintain application capacity as demand changes.

## Why multiple Availability Zones?

To reduce dependence on a single Availability Zone and improve resilience.

## What is a VPC?

A VPC is an isolated virtual network in AWS in which cloud resources can be organized into subnets and controlled through routing and security mechanisms.

## Why public and private subnets?

To separate public-facing networking components from application/private resources and reduce unnecessary exposure.

## What is an Internet Gateway?

It provides connectivity between a VPC and the internet for appropriately routed public resources.

## Why NAT Gateway?

It allows resources in private subnets to initiate outbound internet connections without making those resources directly internet-addressable.

## Why S3?

S3 provides durable object storage and was part of the project architecture.

## Why EFS?

EFS provides a shared file-system model and was part of the project architecture.

## Why Route 53?

Route 53 was used as the DNS layer for the application.

## Why HTTPS?

HTTPS provides encrypted application-layer communication between clients and the configured HTTPS endpoint.

## What is ACM?

AWS Certificate Manager manages certificates used by AWS services for TLS/HTTPS configurations.

## Why VPC Endpoints?

They provide private connectivity from a VPC to supported AWS services without requiring the same public-internet path.

## What are Security Groups?

Security Groups are stateful resource-level network access controls associated with AWS resources such as EC2.

## What is IAM?

IAM manages AWS identities and permissions.

## What is CloudWatch?

CloudWatch provides AWS monitoring and observability capabilities such as metrics, logs and alarms.

## Was the project actually deployed?

Yes. The AWS architecture was actually created, deployed and tested during the training.

## Why is it not live now?

I intentionally terminated the infrastructure after completing the project because the AWS training credits were limited and I needed to control costs while continuing to explore other AWS services.

## Did you use a database?

A database was not connected to the web application. Database integration was not completed.

## What would you improve?

I would validate and redesign the historical subnet CIDR plan, add a production backend/database, strengthen application security, automate infrastructure with IaC, improve monitoring/alerting, and implement CI/CD.

## What is the difference between availability, scalability and fault tolerance?

- **Availability:** keeping the application accessible when failures occur.
- **Scalability:** increasing or decreasing capacity as demand changes.
- **Fault tolerance:** continuing operation despite failures of individual components.

---

# 60–90 Second Spoken Explanation

"This project was part of my AWS Cloud Computing training. The assignment was to design and implement a highly available and scalable web application architecture on AWS. I used a static bathroom and toilet cleaning service website as the demonstration application. I deployed the same website on three EC2 instances and placed them behind an Application Load Balancer and Target Group. The infrastructure used a custom VPC with public and private subnets across three Availability Zones. I also worked with Auto Scaling, Internet Gateway, NAT Gateway, VPC Endpoints, S3, EFS, Route 53, HTTPS with ACM, IAM, Security Groups and CloudWatch. The main idea was that users access the application through the load balancer instead of directly accessing a specific EC2 instance. The load balancer can route traffic to healthy targets, so the architecture is not dependent on one server. I tested the application during training. After completing the project, I intentionally terminated the AWS infrastructure because my training credits were limited and I needed them to explore other AWS services. So it is not live today, but the architecture was genuinely implemented and tested."

---

# Resume Entry

**Highly Available and Scalable Web Application Architecture on AWS**

Designed and deployed a highly available web application architecture during AWS Cloud Computing training using EC2, Application Load Balancer, Target Groups, Auto Scaling, VPC, multi-AZ networking, S3, EFS, Route 53, HTTPS/ACM, VPC Endpoints, IAM, Security Groups and CloudWatch. Hosted identical application instances behind the load balancer and tested the architecture before intentionally terminating resources for cost management.
