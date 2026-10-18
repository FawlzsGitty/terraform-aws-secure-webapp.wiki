# AWS Cloud Security Lab – Terraform

### Terraformed Recreation of Below Architecture Created in SYS-360: 

[SYS-360 AWS Architecture Final Project](https://github.com/FawlzsGitty/SYS-360-01/wiki/Final-%E2%80%90-Documentation-%E2%80%90-PART-1)

### Project Objectives: 
_**1.**_ _Build a hardened, monitored AWS environment with Terraform_

_**2.**_ _Host a deliberately vulnerable web app (OWASP Juice Shop)_

_**3.**_ _Implement & Validate security controls by attacking_

_**4.**_ _Trace detections_


***

### Project 

Evolution Started as an Infrastructure-as-Code rebuild of a college LAMP stack project: a WordPress web server in a public subnet, MySQL in a private subnet, and an SSH jumpbox. Pivoted to a security-focused design aimed at security engineering roles. Replaced the jumpbox with SSM Session Manager, put an ALB in front of the app, and added a plan for WAF, threat detection, logging and CI security scanning.