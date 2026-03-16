Oracle Database Health Checks Using Ansible

Overview:

This projects performs user provisioning and  health checks of a oracle database using Ansible

Architecture:
Ansible-> Single instance of oracle 23ai database running locally

Prerequisites:
Anisble with ansbile vault configured
inventory file with hosts configured

Ansiblefiles:
inventory.ini --> Targets
health_check.yaml --> Main anisble playbook file for the health checks
templates/reports.html.j2 -> The jinja template use for generation html report
vars/main.yaml -> The variable declaration file
vars/secrets.yaml -> The file which is used to store encrypted ansible vault credentials

How to run:
    ansible-playbook health_check.yaml -i inventory.ini --ask-vault-pass

Screeshot of the Report:
![Health Check HTML Report](<Screenshot from 2026-03-16 10-53-43.png>) 
![Health Check HTML Report](<Screenshot from 2026-03-16 10-53-17.png>)

Production Considerations:
Configure Harshicorp Vault/AWS Secrets manager for retrieving password
Doing it more modular for multiple targets
Sending emails for critical Database Alerts
Using More retrictive user rather than sys
vars/security contains the encrypted password values ensure the valut password or .valut_pass to github
You also should consider using ansible oracle modules instead of shell

