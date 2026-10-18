Objective: Build a hardened, monitored AWS environment with Terraform that hosts a deliberately vulnerable web app (OWASP Juice Shop), then validate the security controls by attacking it and tracing the detections.

Project Evolution
Started as an Infrastructure-as-Code rebuild of a college LAMP stack project: a WordPress web server in a public subnet, MySQL in a private subnet, and an SSH jumpbox.
Pivoted to a security-focused design aimed at security engineering roles. Replaced the jumpbox with SSM Session Manager, put an ALB in front of the app, and added a plan for WAF, threat detection, logging and CI security scanning.

Environment Setup
Terraform: Windows AMD64 binary v1.16.6, stored in C:\terraform and added to the user PATH.
AWS account: Free plan, which gives credits and no charges for up to 6 months.
IAM:
Enabled MFA on the root user.
Created an IAM user terraform with AdministratorAccess and CLI access keys. Root access keys were not used because root can’t be restricted by IAM policies.
AWS CLI: v2.38.1, configured with the terraform user. Region us-west-2 (Oregon) was chosen for lowest latency from Seattle at the same pricing as us-east-1. Verified with aws sts get-caller-identity → user/terraform.
Git/GitHub:
Local repo pushed to a public GitHub repo.
.gitignore excludes .terraform/, *.tfstate, *.tfstate.* and *.tfvars, because state files can contain sensitive data and tfvars holds my home IP.
.terraform.lock.hcl is committed to pin provider versions.

Project Structure
<img width="685" height="336" alt="image" src="https://github.com/user-attachments/assets/1a3247b5-ecf0-4791-9454-6344a7b62560" />

Architecture
`Internet (my IP only)
      │ HTTP :80
      ▼
[ ALB ] ── public subnets 10.10.10.0/24 (us-west-2a), 10.10.11.0/24 (us-west-2b)
      │ :3000
      ▼
[ EC2: Juice Shop in Docker ] ── private subnet 10.10.15.0/24 (us-west-2a)
      │ outbound 80/443 only
      ▼
[ NAT Gateway ] → [ Internet Gateway ]

Admin access: AWS SSM Session Manager (no SSH, no jumpbox)`

Starting and Stopping Instances: 
Stop All Instances: terraform destroy
Start All Instances: terraform apply
Check home IP, update terraform.tfvars if necessary 



