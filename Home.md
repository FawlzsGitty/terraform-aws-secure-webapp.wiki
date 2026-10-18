# AWS Cloud Security Lab – Terraform

## Terraformed Recreation of Below Architecture Created in SYS-360: 

[SYS-360 AWS Architecture Final Project](https://github.com/FawlzsGitty/SYS-360-01/wiki/Final-%E2%80%90-Documentation-%E2%80%90-PART-1)

## Project Objectives: 

1. Build a hardened, monitored AWS environment with Terraform

2. Host a deliberately vulnerable web app (OWASP Juice Shop)

3. Implement & Validate security controls by attacking

4. Trace detections


***

## Project Evolution 

### Starting Idea: 

- An Infrastructure-as-Code rebuild of the above architecture + LAMP stack creation: a WordPress web server in a public subnet, MySQL in a private subnet, and an SSH jumpbox. 

### Pivot: 

- A security-focused design aimed at security engineering roles. Replaced the jumpbox with SSM Session Manager, put an ALB in front of the app, and added a plan for WAF, threat detection, logging and CI security scanning.