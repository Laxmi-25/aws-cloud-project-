# Troubleshooting Notes

These are general troubleshooting areas relevant to the architecture. They are not claims about specific historical incidents.

## Website Not Loading

Check:

- EC2 web server is running.
- Web-server service is running.
- Application files are present.
- Target Group health status.
- Load Balancer configuration.
- Security Group rules.
- Route tables.
- Internet Gateway/public routing where applicable.

## Unhealthy Target

Check:

- Web server process.
- Application file path.
- Health-check path.
- Security Group connectivity.
- Target registration.
- Subnet routing.

Do not assume a historical health-check path or port unless it is documented.

## Private Instance Connectivity

Check:

- Private subnet route table.
- NAT Gateway availability where outbound internet access is required.
- Network ACLs.
- Security Groups.
- VPC Endpoint configuration for supported AWS services.

## Auto Scaling Issues

Check:

- Auto Scaling Group configuration.
- Launch configuration/template.
- Target Group registration.
- Health checks.
- Scaling policies.

The original project's exact historical policy values are not preserved here.

## HTTPS Issues

Check:

- ACM certificate status.
- DNS configuration.
- Load Balancer HTTPS listener.
- Domain/record configuration.

Do not assume the original certificate or domain values.

## AWS Costs

NAT Gateway and continuously running compute/load-balancing resources can incur charges.

For training environments, review resources regularly and terminate them when they are no longer required.
