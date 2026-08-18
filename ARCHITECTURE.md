# Architecture Audit

## 1. Purpose

This document records the AWS architecture shown in the supplied CTTC training-project diagram and separates:

1. User-confirmed project facts
2. Components visibly represented in the diagram
3. Exact values visible in the diagram
4. Historical inconsistencies
5. Configuration details that are not available

The goal is to preserve the historical project accurately rather than silently redesigning it.

## 2. Region and VPC

The supplied diagram shows:

- Region: `ap-south-1` (Mumbai)
- VPC CIDR: `10.0.0.0/16`

## 3. Availability Zones

The diagram shows:

- `ap-south-1a`
- `ap-south-1b`
- `ap-south-1c`

This multi-AZ structure supports the project's high-availability design.

## 4. Public Subnets

The diagram shows:

| Subnet | CIDR |
|---|---|
| Public Subnet A | `10.0.0.0/19` |
| Public Subnet B | `10.0.32.0/19` |
| Public Subnet C | `10.0.64.0/19` |

The diagram associates NAT Gateway components with the public subnet tier.

## 5. Private Application Subnets

The diagram shows:

| Subnet | CIDR |
|---|---|
| Private App Subnet A | `10.0.96.0/19` |
| Private App Subnet B | `10.0.128.0/19` |
| Private App Subnet C | `10.0.160.0/19` |

The three EC2 application instances are shown in this private application tier.

## 6. Private Data Subnets

The diagram shows:

| Subnet | CIDR |
|---|---|
| Private Data Subnet A | `10.0.192.0/19` |
| Private Data Subnet B | `10.0.224.0/19` |
| Private Data Subnet C | `10.0.0.0/19` |

### Historical inconsistency

`10.0.0.0/19` is also shown as Public Subnet A.

Therefore the original diagram contains an overlapping CIDR entry.

This repository intentionally preserves the historical value and does **not** invent a replacement.

For any future recreation, the subnet plan must be redesigned and validated before deployment.

## 7. Application Traffic

The intended logical flow is:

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
       +----------+----------+
       |          |          |
       v          v          v
     EC2-1      EC2-2      EC2-3
       |          |          |
       +----------+----------+
                  |
          Same web application
```

The three EC2 instances were identical application instances, not three different websites.

The load balancer provided the common application entry point and could route requests to healthy registered targets.

## 8. Auto Scaling

An Auto Scaling Group was used/configured as part of the project.

The available evidence does not preserve every historical scaling parameter.

Therefore this repository does not claim:

- Minimum capacity
- Maximum capacity
- Desired capacity
- Target percentage
- Cooldown period
- Exact scaling policy

## 9. Storage

The diagram visibly represents:

- Amazon S3
- Amazon EFS

The user also explicitly confirmed that both were used.

The repository therefore includes them in the implemented-project documentation without inventing bucket names, EFS IDs, mount targets or performance settings.

## 10. VPC Endpoints

VPC Endpoints are visibly represented.

The diagram specifically shows an Amazon S3 Gateway Endpoint and an endpoint associated with AWS private connectivity.

Only the supported conceptual role is documented; endpoint IDs and route-table details are not invented.

## 11. Security and Identity

The diagram represents:

- IAM
- Security Groups
- Network ACLs
- Public/private separation
- HTTPS/TLS
- KMS representation

The user also explicitly confirmed IAM, Security Groups, HTTPS and ACM usage.

Exact security rules and encryption configuration are not claimed unless independently evidenced.

## 12. Route 53 and ACM

The user explicitly confirmed:

- Route 53 was used.
- HTTPS was used.
- ACM was used as part of the HTTPS setup.

Route 53 and ACM are therefore included in the project documentation.

They are **not** described as separate boxes visible in the supplied architecture diagram because they are not visibly represented as such.

## 13. CloudWatch

CloudWatch is visibly represented in the architecture for monitoring/metrics/logging/alarms.

No specific dashboard, alarm threshold, retention period or metric set is invented.

## 14. Database

The architecture contains a private data subnet tier, but the project did not have a production database connected to the web application.

**Database integration was not completed.**

RDS is therefore not presented as a deployed service.

## 15. High Availability

The architecture's high-availability approach is based on:

- Multiple Availability Zones
- Multiple EC2 application instances
- Application Load Balancer
- Target Group health checks
- Healthy-target routing
- Auto Scaling capability

No uptime percentage or failover duration is claimed.

## 16. Diagram vs. Documentation Rule

When a service is confirmed by the user but not separately visible in the diagram, it is documented as:

> Used during the project; not separately represented in the supplied diagram.

When an exact configuration value is visible in the diagram, it can be documented as a historical diagram value.

When a value is inconsistent, it is flagged.

When a configuration cannot be verified, it is not invented.

---

## Architecture Evidence

The original supplied architecture diagram is stored at:

`architecture/aws-architecture.png`
