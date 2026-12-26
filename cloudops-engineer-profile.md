# Anu Mohan — CloudOps Engineer

**AWS · Linux · Terraform · GitAction · Kubernetes**

Infrastructure professional with 13 years of Linux administration experience, moving into cloud operations and DevOps. I focus on keeping cloud environments reliable, secure, and cost-effective through monitoring, automation, and Infrastructure as Code. MBA with a specialization in IT Operations.

---

## Roles and Responsibilities

### 1. Deployment and Provisioning
- Provision AWS infrastructure (EC2, VPC, subnets, security groups, S3, RDS, ELB, ECS, EKS, Fargate) using Terraform and CloudFormation
- Maintain CI/CD pipelines for infrastructure and application changes with GitHub Actions
- Manage AMIs, launch templates, and configuration management with Ansible and Systems Manager
- Keep dev, staging, and production environments consistent and prevent configuration drift

### 2. Monitoring and Observability
- Build CloudWatch metrics, alarms, and dashboards for EC2 and application health
- Configure the CloudWatch Agent to capture memory, disk, and custom metrics that basic monitoring does not cover
- Collect and analyze logs with CloudWatch Logs
- Tune alerts to reduce noise and write runbooks for on-call response

### 3. Incident Response and Troubleshooting
- Respond to alerts and diagnose issues across compute, network, storage, and permissions
- Investigate problems such as 502 errors behind load balancers, IAM access denied errors, and connectivity failures
- Perform root cause analysis and document post-incident reviews
- Automate fixes so recurring issues do not need manual intervention

### 4. Reliability, Scaling, and Availability
- Configure Auto Scaling Groups with target tracking policies and load balancers
- Design for Multi-AZ availability and remove single points of failure
- Plan capacity and validate it with load and stress tests
- Implement backup, snapshot, replication, and disaster recovery procedures

### 5. Security and Compliance
- Manage IAM users, roles, and least-privilege policies, including trust policies and `sts:AssumeRole`
- Enforce encryption (KMS, EBS, S3, RDS) and secrets handling with Secrets Manager and Parameter Store
- Harden instances with IMDSv2 and restrict access with security groups and private endpoints
- Use SSM Session Manager and EC2 Instance Connect for access without exposing management ports
- Support audits with CloudTrail, AWS Config, and Security Hub; keep systems patched

### 6. Networking
- Manage VPCs, subnets, route tables, internet gateways, NAT gateways, and VPC endpoints
- Use gateway endpoints (S3, DynamoDB) and interface endpoints (PrivateLink) for private service access
- Understand hybrid connectivity: Site-to-Site VPN, Direct Connect, and Transit Gateway
- Manage DNS with Route 53, including alias records and Resolver endpoints

### 7. Cost Optimization
- Set up billing alarms and AWS Budgets
- Enforce tagging and clean up unused resources
- Right-size instances and evaluate Graviton, Savings Plans, and Reserved Instances
- Choose appropriate S3 storage classes and lifecycle rules

### 8. Automation
- Script routine tasks with Bash, Python, and the AWS CLI
- Build event-driven remediation: CloudWatch alarm → SNS/EventBridge → Lambda or SSM Automation
- Automate patching, backups, and routine maintenance

### 9. Governance and Documentation
- Work within multi-account structures using AWS Organizations, Control Tower, and SCPs
- Maintain architecture diagrams, runbooks, and change records
- Follow change management and review processes

### 10. Collaboration
- Work with developers, security, and network teams
- Support migration of on-prem and VMware workloads to AWS
- Communicate cost, availability, and risk to stakeholders

---
