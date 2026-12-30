# Week 4 — Ansible Automation | Mentor Review

## Overview
This week focused on moving from manual Linux administration to reusable, controlled Ansible automation. The practical work covered local/remote host management, configuration deployment, reusable roles, scheduled system operations, and execution control.

## Work completed
| Area | Practical work | Key outcome |
|---|---|---|
| Ansible setup | Installed Ansible through pipx with Python 3.12 managed using uv | Isolated automation tooling from system Python |
| Inventory and access | Configured localhost and partner host, SSH connectivity, Vault-encrypted host variables | Reusable host targeting and credential handling |
| Linux permissions | Practiced user/group access, sudo rules and permission concepts | Understood least-privilege administration |
| Nginx deployment | Automated package, service, Jinja2 config, validation and rollback | Repeatable configuration deployment |
| Reusable structure | Organized Nginx automation into roles and task files | Easier maintenance and reuse |
| System automation | Deployed a health-check script, systemd oneshot unit and cron schedule | Periodic system checks managed as code |
| Execution control | Practiced delegation, run_once, serial, forks and execution strategy | Understood host/task execution at scale |

## Presentation flow
1. [Environment and Ansible fundamentals](01-environment-and-fundamentals.md)
2. [Inventory, security and permissions](02-inventory-security-and-permissions.md)
3. [Nginx configuration deployment](03-nginx-deployment.md)
4. [Roles, task organization and system automation](04-roles-and-system-automation.md)
5. [Advanced execution and outcomes](05-execution-and-outcomes.md)
6. [Employee/user permission automation](06-employee-permissions.md)

## Main takeaway
Ansible made repeated infrastructure operations declarative and largely idempotent. The most substantial lab was dynamic Nginx deployment with template generation, validation and attempted rollback; the system automation lab demonstrated script, systemd and cron integration.

> Scope: These are hands-on training exercises, not a claim of production deployment. See the original Week 4 files for expanded learning notes.
