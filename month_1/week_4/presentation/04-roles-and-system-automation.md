# 4. Roles and System Automation

## Reusable Ansible roles
Nginx automation was reorganized from a long playbook into a standard role layout:

```text
roles/nginx/
├── defaults/main.yml
├── tasks/main.yml
├── handlers/main.yml
└── templates/nginx.conf.j2
```

The role separates configurable defaults, task orchestration, change-triggered handlers and Jinja2 templates.

### Task reuse
- `import_tasks`: static task inclusion during parsing.
- `include_tasks`: dynamic inclusion at execution time, useful for runtime choices and loops.
- Tags: run selected portions of automation for targeted operations.

## System health-check automation
A separate `system_automation` role managed three components:

```text
Root crontab (every 5 minutes)
          ↓
systemctl start ansible-health-check.service
          ↓
systemd oneshot service
          ↓
/usr/local/bin/ansible-health-check.sh
          ↓
journal output
```

| Component | Purpose |
|---|---|
| Shell script | Report hostname, time, uptime, memory and disk usage |
| systemd oneshot unit | Run the check as a managed service |
| Cron entry | Schedule execution every five minutes |
| Cleanup tasks | Remove managed artifacts when removal is requested |

The role used `copy`, `template`, `systemd_service` and `cron` modules. A service start task validated that the deployed unit could execute.

## Verification commands
```bash
systemctl status ansible-health-check.service
journalctl -u ansible-health-check.service
sudo crontab -l
```

**Key takeaway:** Roles made the automation maintainable, while cron and systemd demonstrated how Ansible can configure recurring operational jobs without needing to remain running.
