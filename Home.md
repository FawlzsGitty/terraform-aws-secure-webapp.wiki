# AWS Cloud Security Lab – Terraform

> ### Terraformed Recreation of Below Architecture Created in SYS-360: 


***


[SYS-360 AWS Architecture Final Project](https://github.com/FawlzsGitty/SYS-360-01/wiki/Final-%E2%80%90-Documentation-%E2%80%90-PART-1)

[Resources/Documentation](https://github.com/FawlzsGitty/terraform-aws-secure-webapp/wiki/Documentation-Source)

## Project Objectives: 

1. Use Terraform to build a hardened and monitored AWS environment

2. Host a deliberately vulnerable web app (OWASP Juice Shop)

3. Attack

4. Trace detections

5. Implement & validate security controls

## Project Evolution 

### Starting Idea: 

- An Infrastructure-as-Code rebuild
- LAMP stack creation: a WordPress web server in a public subnet
- MySQL in a private subnet
- SSH jumpbox 

### Pivot: 

- Security-focused design
- Replaced the jumpbox with SSM Session Manager
- Replaced LAMP Stack with an ALB in front of the app
- Added a plan for WAF, threat detection, logging and CI security scanning

[Documentation](Home#Documentation)
