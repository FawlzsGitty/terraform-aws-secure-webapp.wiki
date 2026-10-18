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