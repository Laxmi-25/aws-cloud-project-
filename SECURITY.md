# Security

## Security Approach

This was a Cloud Computing training project. The architecture incorporated AWS security concepts, but this repository does not claim that the system was production-hardened.

## Controls Represented or Confirmed

- Amazon VPC isolation
- Public/private subnet separation
- Security Groups
- Network ACLs
- IAM
- HTTPS/TLS
- KMS representation in the architecture
- VPC Endpoints

## Security Groups

Security Groups were used as resource/instance-level network access controls.

Historical port and protocol rules are not reproduced because the exact rules are not available in the preserved evidence.

## Network ACLs

Network ACLs are represented in the architecture as subnet-level controls.

No historical rule set is invented.

## IAM

IAM was used for AWS identity and access management.

No historical user, role, policy ARN or permission set is invented.

## HTTPS / ACM

HTTPS was used for encrypted application-layer communication, with ACM used as part of the HTTPS configuration.

Certificate details are not reproduced.

## KMS

KMS is represented in the architecture for encryption at rest.

The repository does not invent KMS key IDs, key policies or resource-specific encryption configuration.

## VPC Endpoints

VPC Endpoints were used for private connectivity to supported AWS services. The supplied diagram specifically represents an S3 Gateway Endpoint.

## Important Security Rule

Never add AWS credentials, access keys, secret keys, private keys, tokens or passwords to this repository.

The `.gitignore` is configured to reduce the risk of accidentally committing common secret-file formats.
