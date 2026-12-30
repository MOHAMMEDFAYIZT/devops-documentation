# Week 4 — Ansible: Practical Documentation

## Weekly objective
Automate repeatable Linux administration using Ansible, progressing from host connectivity and basic playbooks to configurable Nginx deployment, reusable roles, system automation and execution strategies.

## Lab environment
Ubuntu 22.04.5 control node; system Python 3.10; Ansible 14.7.0 / ansible-core 2.21.7 in a pipx environment using Python 3.12 installed with uv. Managed nodes: localhost and a partner laptop over SSH. Nginx lab used port 8085 to avoid interfering with EmployeeHub on port 80.

## Documentation index

| Section | Labs / code demonstrated | Evidence to show |
|---|---|---|
| [01 — Setup and fundamentals](01-environment-and-fundamentals.md) | Python/pipx/uv, inventory, ping, basic playbook, modules, ad-hoc commands | Version, inventory graph, ping, play recap |
| [02 — Inventory and security](02-inventory-security-and-permissions.md) | Dynamic hosts, ansible.cfg, host/group vars, Vault, SSH, user/group/sudo examples | Inventory and Vault commands; user/group checks |
| [03 — Nginx deployment](03-nginx-deployment.md) | OS conditions, template, handler, validation, backup, rescue/rollback | Generated Nginx config, nginx -t, curl, play recap |
| [04 — Roles and system automation](04-roles-and-system-automation.md) | Role structure, import/include, tags, script + systemd + cron, cleanup | tree, journalctl, crontab, service execution |
| [05 — Advanced execution](05-execution-and-outcomes.md) | delegate_to, run_once, serial, forks, strategy, throttle | Delegation output and host-batch behavior |
| [06 — Employee permissions](06-employee-permissions.md) | Linux employee permissions and example Ansible automation | id, getent, stat, sudo -l; original playbook pending |

## End-to-end work
1. Prepared an isolated Ansible runtime.
2. Configured local and SSH-connected managed hosts with inventory and encrypted host variables.
3. Practiced modules, variables, conditionals, loops, registers, facts, error handling and idempotence.
4. Built dynamic Nginx configuration management with Jinja2, validation, handlers and recovery.
5. Refactored automation into roles and task files.
6. Deployed a periodic system health check with a shell script, systemd oneshot unit and cron.
7. Tested host execution controls and delegation.

## Documentation approach
Each section includes relevant code, commands, validation and results without unnecessary line-by-line explanation. For each lab, cover **goal → code → execution → validation → outcome**. Original long-form learning notes remain at `month_1/week_4/`.

## Verified vs illustrative
Local Nginx deployment, template validation and reload were observed in the training run. Local/partner connectivity and delegation were exercised. Some code in this folder is a representative reconstruction of practiced concepts rather than a verbatim copy of the local lab repository. The original employee-permission YAML is not available in this GitHub branch and is clearly identified separately.
