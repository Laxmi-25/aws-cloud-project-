# Design and Implement a Highly Available and Scalable Web Application Architecture on AWS

> **AWS Cloud Computing Training Project — CTTC Bhubaneswar**

[![AWS](https://img.shields.io/badge/AWS-Cloud%20Architecture-orange?logo=amazon-aws)](https://aws.amazon.com/)
[![Status](https://img.shields.io/badge/AWS%20Infrastructure-Terminated-lightgrey)](#current-status)

## Project Overview

This project was completed as part of AWS Cloud Computing training. The assignment was to **design and implement a highly available and scalable web application architecture on AWS** for a customer-facing application.

The architecture was **actually built, deployed and tested on AWS during the training**. It was not only a theoretical design.

The application used for the demonstration was a static bathroom and toilet cleaning service website. The same web application was hosted on three EC2 application instances and placed behind an Application Load Balancer.

The AWS infrastructure was intentionally terminated after the training project was completed because the available AWS training credits were limited and were also needed to explore additional AWS services. This repository therefore preserves the project documentation, architecture diagram and supporting evidence rather than a currently running deployment.

---

## Original Assignment

**"Design and Implement a Highly Available and Scalable Web Application Architecture on AWS."**

The assignment required an architecture capable of demonstrating:

- High availability
- Fault tolerance
- Scalability
- AWS networking
- Load balancing
- Security
- Monitoring
- Reliable application access
- Cost-aware cloud deployment

---

## Application

The demonstration application was a static front-end service-booking website for **UC Services — Bathroom & Toilet Cleaning**.

The application included:

- Homepage
- Cleaning service packages
- Combo services
- Service-selection/cart-style interactions
- Demonstration payment page
- Order-confirmation page

The application was deployed identically on the EC2 application instances.

### Important limitation

This was a **front-end demonstration**, not a production e-commerce or payment platform.

There was:

- No backend application
- No connected production database
- No real payment gateway
- No real transaction processing
- No real customer-data processing

The payment interface should therefore be treated as a demonstration only.

---

## AWS Architecture

The training architecture used a custom VPC spanning multiple Availability Zones.

![AWS Architecture](architecture/aws-architecture.png)

### High-level traffic flow

```text
Internet User
     |
     v
Route 53 / DNS
     |
     v
Application Load Balancer
     |
     v
Target Group
     |
     +----------------+----------------+
     |                |                |
     v                v                v
   EC2 #1           EC2 #2           EC2 #3
     |                |                |
     +----------------+----------------+
                      |
             Same Web Application
```

The three EC2 instances hosted the same application. The Application Load Balancer provided a common entry point and routed requests to healthy registered targets.

If an instance became unhealthy, the load balancer could stop routing requests to that target and continue using the remaining healthy targets.

---

## AWS Services Used

| AWS service / component | Role in the project |
|---|---|
| Amazon EC2 | Hosted the web application on multiple application instances |
| Application Load Balancer | User-facing traffic distribution and health-based routing |
| Target Group | Registered the EC2 application targets |
| Auto Scaling Group | Managed EC2 capacity and supported scalability |
| Amazon VPC | Network isolation and architecture foundation |
| Public Subnets | Public-facing networking components |
| Private Subnets | Application/private resource isolation |
| Multiple Availability Zones | Improved availability and resilience |
| Internet Gateway | Internet connectivity for the VPC's public networking layer |
| NAT Gateway | Outbound connectivity for private resources |
| Amazon S3 | Object storage used as part of the project architecture |
| Amazon EFS | Shared file storage used as part of the project architecture |
| Amazon Route 53 | DNS layer used for the application |
| HTTPS | Encrypted application-layer communication |
| AWS Certificate Manager (ACM) | Certificate management associated with the HTTPS setup |
| VPC Endpoints | Private connectivity to supported AWS services |
| Security Groups | Resource/instance-level network access control |
| Network ACLs | Subnet-level network access control represented in the architecture |
| IAM | AWS identity and access management |
| Amazon CloudWatch | Monitoring/metrics and project observability |

### Configuration-value policy

The repository deliberately does **not** invent configuration values that are no longer available.

Examples of values not invented unless directly evidenced:

- EC2 instance types
- Auto Scaling minimum/maximum/desired capacity
- Scaling thresholds
- Target-tracking percentages
- ALB listener details
- Health-check intervals
- Security Group ports
- NACL rules
- Route 53 records
- ACM certificate ARN/domain
- S3 bucket names
- EFS IDs or throughput settings
- VPC Endpoint IDs
- CloudWatch alarm thresholds
- KMS key IDs

---

## High Availability

High availability was addressed through:

- Multiple Availability Zones
- Multiple identical EC2 application instances
- Application Load Balancer
- Target Group health checks
- Routing toward healthy targets
- Auto Scaling capability

The architecture avoided depending on a single EC2 instance for application access.

No specific uptime percentage or failover time is claimed because those measurements were not retained.

---

## Scalability

Scalability was addressed using:

- Application Load Balancer
- Multiple EC2 instances
- Auto Scaling Group
- Multi-AZ architecture

The Auto Scaling Group was used to manage EC2 capacity according to the configured scaling behavior.

Exact scaling-policy values are not claimed because the historical configuration was not retained in the available project evidence.

---

## Networking

The architecture used a custom VPC.

The supplied architecture diagram documents:

- **VPC CIDR:** `10.0.0.0/16`
- **Region:** `ap-south-1` (Mumbai)
- **Availability Zones:** `ap-south-1a`, `ap-south-1b`, `ap-south-1c`
- Public subnet tier
- Private application subnet tier
- Private data subnet tier
- Internet Gateway
- NAT Gateways
- VPC Endpoints

The design separated public-facing networking from private application resources.

### Historical CIDR note

The original architecture diagram contains a historical inconsistency:

`10.0.0.0/19` appears as both a public subnet and the final private data subnet.

This repository **does not invent a replacement CIDR**.

If the architecture is recreated in AWS in the future, the subnet CIDR allocation must be redesigned and validated before deployment.

See [`ARCHITECTURE.md`](ARCHITECTURE.md) for the detailed audit.

---

## Security

The project used AWS security concepts including:

- VPC isolation
- Public/private subnet separation
- Security Groups
- Network ACLs
- IAM
- HTTPS/TLS
- KMS representation in the architecture

This was a training implementation, not a claim of production-grade security.

No unsupported port rules, IAM policies, certificate details or encryption-key details are claimed.

See [`SECURITY.md`](SECURITY.md).

---

## Monitoring

Amazon CloudWatch was part of the project architecture for monitoring/observability.

The architecture diagram represents metrics, logs and alarms, but this repository does not invent specific alarm names, thresholds, dashboards or retention periods.

---

## Testing

The application was accessed through the AWS architecture during training to confirm that it was reachable and functioning.

No formal performance benchmark is claimed.

Specifically, this repository does not claim:

- Requests per second
- Response-time benchmarks
- Uptime percentage
- CPU-performance benchmarks
- Load-test results
- Failover timing

---

## Current Status

> ⚠️ **AWS infrastructure is not currently running.**

The project was genuinely deployed and tested during AWS Cloud Computing training.

After completing the project, the AWS resources were intentionally terminated as part of cost management. The available training credits were limited, and keeping resources such as EC2, load balancing and NAT-related infrastructure running could continue to generate charges. The remaining credits were also needed to explore additional AWS services during the training.

This was intentional cleanup after completing the project, not a project failure.

**Current state:**

- Original AWS deployment: **Real**
- AWS testing: **Completed**
- Current AWS infrastructure: **Terminated**
- Current live URL: **None**
- GitHub purpose: **Preserve project documentation, architecture and evidence**

---

## Limitations

1. The AWS infrastructure is no longer running.
2. There is no current live URL.
3. The application is a static demonstration rather than a production backend.
4. No real payment processing was implemented.
5. Database integration was not completed.
6. Historical AWS configuration values are not all available.
7. No formal performance/load benchmark was retained.
8. The original architecture diagram contains one overlapping historical subnet CIDR that is explicitly documented rather than silently changed.

---

## Future Improvements

Possible future improvements include:

- Connect the application to a real backend.
- Add a production database such as Amazon RDS.
- Implement real authentication and authorization.
- Add a real payment provider in a controlled production environment.
- Recreate the VPC with validated, non-overlapping subnet CIDRs.
- Add infrastructure as code.
- Add CI/CD automation.
- Strengthen monitoring and alerting.
- Add WAF/CDN capabilities where appropriate.
- Improve application logging and recovery procedures.

These are future improvements, not claims about the historical implementation.

---

## Learning Outcomes

This project provided hands-on experience with:

- AWS VPC design
- Public/private subnet architecture
- Multi-AZ networking
- EC2 provisioning
- Application Load Balancer
- Target Groups
- Auto Scaling
- NAT Gateway
- VPC Endpoints
- S3 and EFS
- Route 53
- HTTPS/ACM
- IAM
- Security Groups and NACL concepts
- CloudWatch
- Cloud cost management and cleanup

---

## Resume-Ready Description

**Highly Available and Scalable Web Application Architecture on AWS**

Designed and deployed a highly available web application architecture during AWS Cloud Computing training using Amazon EC2, Application Load Balancer, Target Groups, Auto Scaling, VPC, multi-AZ networking, S3, EFS, Route 53, HTTPS/ACM, VPC Endpoints, IAM, Security Groups and CloudWatch. Hosted identical application instances behind the load balancer and tested the architecture before intentionally terminating AWS resources for cost management.

---

## 60–90 Second Interview Explanation

> "This project was part of my AWS Cloud Computing training, where the assignment was to design and implement a highly available and scalable web application architecture on AWS. I used a static bathroom and toilet cleaning service website as the application. I deployed the same application on three EC2 instances and placed them behind an Application Load Balancer and Target Group. The architecture used a custom VPC with public and private subnets across multiple Availability Zones. I also worked with Auto Scaling, NAT Gateway, Internet Gateway, VPC Endpoints, S3, EFS, Route 53, HTTPS with ACM, IAM, Security Groups and CloudWatch. The main idea was that users access the application through the load balancer instead of directly accessing an EC2 instance, so traffic can be routed to healthy targets and the architecture does not depend on one server. I tested the application during the training. After finishing the project, I terminated the AWS infrastructure because my training credits were limited and I needed them for exploring other AWS services. So the deployment is not live now, but the project was genuinely implemented and tested."

---

## Repository Structure

```text
.
├── README.md
├── PROJECT_EXPLANATION.md
├── ARCHITECTURE.md
├── DEPLOYMENT.md
├── SECURITY.md
├── COST_AND_CLEANUP.md
├── TROUBLESHOOTING.md
├── LICENSE
├── .gitignore
│
└── architecture/
    └── aws-architecture.png
```

The repository is intentionally documentation/evidence focused. It does not require GitHub Pages or a currently running AWS deployment.

---

## Evidence

The repository contains the supplied architecture diagram. Application screenshots can be added under a `screenshots/` directory using clear filenames such as:

```text
screenshots/
├── homepage.png
├── payment-page.png
└── success-page.png
```

Only genuine screenshots should be added.

---

## License

See [`LICENSE`](LICENSE).
