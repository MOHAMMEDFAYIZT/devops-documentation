# 04 — Roles, Task Reuse, Systemd and Cron

## Lab 1: Refactor Nginx into a role
```bash
ansible-galaxy role init roles/nginx
tree roles/nginx
```

```text
roles/nginx/
├── defaults/main.yml
├── tasks/
│   ├── main.yml
│   ├── install.yml
│   ├── service.yml
│   ├── configure.yml
│   └── rollback.yml
├── handlers/main.yml
└── templates/nginx.conf.j2
```

Role defaults (example):
```yaml
nginx_package_name: nginx
nginx_service_name: nginx
nginx_port: 8085
package_state: present
custom_manager: auto
```

Playbook entry point:
```yaml
---
- name: Configure Nginx
  hosts: "{{ target_hosts | default('local') }}"
  become: true
  roles:
    - nginx
```

The role encapsulates reusable tasks, handlers, defaults and templates. `custom_manager: auto` is an optional variable for generic package-manager selection, not a built-in Ansible variable.

## Lab 2: Static imports, dynamic includes and tags
```yaml
# roles/nginx/tasks/main.yml
- name: Install Nginx
  ansible.builtin.import_tasks: install.yml
  tags: [install]

- name: Configure Nginx
  ansible.builtin.include_tasks: configure.yml
  when: package_state != 'absent'
  tags: [configure]
```

```bash
ansible-playbook deploy.yml --list-tags
ansible-playbook deploy.yml --tags install
ansible-playbook deploy.yml --skip-tags configure
```

`import_tasks` is statically expanded at parsing; `include_tasks` loads tasks at execution. Dynamic includes have distinct tag propagation behavior; use `apply:` or tag the included tasks when needed.

## Lab 3: Health-check automation role
```text
roles/system_automation/
├── defaults/main.yml
├── files/health-check.sh
├── templates/health-check.service.j2
└── tasks/
    ├── main.yml
    ├── scripts.yml
    ├── systemd.yml
    ├── cron.yml
    └── cleanup.yml
```

Defaults:
```yaml
system_automation_state: present
health_script_path: /usr/local/bin/ansible-health-check.sh
health_service_name: ansible-health-check
health_cron_minute: "*/5"
health_cron_state: present
```

Script `files/health-check.sh`:
```bash
#!/bin/bash
set -euo pipefail
echo "============================"
date
hostname
uptime
free -h
df -h /
echo "============================"
```

Script deployment:
```yaml
- name: Deploy health check script
  ansible.builtin.copy:
    src: health-check.sh
    dest: "{{ health_script_path }}"
    owner: root
    group: root
    mode: '0755'
```

Service template `templates/health-check.service.j2`:
```ini
[Unit]
Description=Ansible Health Check

[Service]
Type=oneshot
ExecStart={{ health_script_path }}
```

Systemd tasks:
```yaml
- name: Deploy systemd unit
  ansible.builtin.template:
    src: health-check.service.j2
    dest: "/etc/systemd/system/{{ health_service_name }}.service"
    owner: root
    group: root
    mode: '0644'
  register: health_service_unit

- name: Reload systemd when unit changes
  ansible.builtin.systemd_service:
    daemon_reload: true
  when: health_service_unit.changed

- name: Validate by running the oneshot service
  ansible.builtin.systemd_service:
    name: "{{ health_service_name }}.service"
    state: started
```

Cron task:
```yaml
- name: Schedule periodic health check
  ansible.builtin.cron:
    name: Ansible periodic health check
    user: root
    minute: "{{ health_cron_minute }}"
    hour: "*"
    day: "*"
    month: "*"
    weekday: "*"
    job: "/usr/bin/systemctl start {{ health_service_name }}.service"
    state: "{{ health_cron_state }}"
```

**Flow:** Cron triggers systemd every five minutes; systemd runs the oneshot script; output is available in the journal. A successful oneshot service normally becomes inactive after completion.

## Lab 4: Validation and cleanup
```bash
ansible-playbook system-automation.yml --syntax-check
ansible-playbook system-automation.yml
systemctl status ansible-health-check.service
journalctl -u ansible-health-check.service --no-pager -n 30
sudo crontab -l
```

Removal requires more than changing a single state variable: cleanup tasks must remove the cron entry, unit file and script, and reload systemd after unit removal.

```yaml
- name: Remove scheduled check
  ansible.builtin.cron:
    name: Ansible periodic health check
    user: root
    state: absent

- name: Remove service unit
  ansible.builtin.file:
    path: "/etc/systemd/system/{{ health_service_name }}.service"
    state: absent

- name: Reload systemd
  ansible.builtin.systemd_service:
    daemon_reload: true

- name: Remove script
  ansible.builtin.file:
    path: "{{ health_script_path }}"
    state: absent
```

**Outcome:** Implemented a role-based scheduled health check and learned to distinguish deployment, validation, execution and cleanup.

## Why the role structure matters

A long playbook mixes installation, configuration, service management and recovery into one file. A role splits these responsibilities into predictable directories. `tasks/main.yml` acts as the entry point; `defaults/main.yml` holds values that callers can override; `handlers/main.yml` holds change-triggered actions; and `templates/` holds Jinja2 sources.

`import_tasks` is useful when the task structure is known at parse time. `include_tasks` is useful when selecting a file dynamically at runtime. Neither automatically makes a task reusable across arbitrary environments; the tasks still need appropriate variables and assumptions.

## How the health-check automation works

There are **three distinct layers**:

1. **Ansible** installs and configures the script, unit and cron entry. It does not need to remain running.
2. **Cron** wakes up on the specified schedule and issues `systemctl start ansible-health-check.service`.
3. **systemd** executes the shell script as a oneshot service and records its output in the journal.

The cron expression `*/5 * * * *` means at minutes 0, 5, 10, 15 and so on in every hour. It is not “five minutes after the previous run finished.”

### Why use systemd instead of running the script directly in cron?

Cron could invoke the script directly, but a systemd unit provides a named execution interface, standard service status, journald integration and a place to define future execution constraints. The service is `Type=oneshot` because the health check runs and exits, unlike a continuously running web server.

### What happens during deployment

The `copy` task places the executable script in `/usr/local/bin` with mode `0755`. The `template` task creates a unit under `/etc/systemd/system`. If that unit changes, `daemon_reload` makes systemd reread the definitions. Starting the service immediately validates that the deployed unit can execute. The `cron` task then ensures a single managed crontab entry exists.

### How to interpret the results

```bash
systemctl is-active ansible-health-check.service
systemctl show ansible-health-check.service -p Result -p ExecMainStatus
journalctl -u ansible-health-check.service --since '30 minutes ago'
sudo crontab -l
```

A oneshot service can be `inactive` after a successful run. Check `Result`, exit status and journal entries rather than treating inactivity as failure.

### Cleanup order

Remove the cron schedule first to stop future triggers, then stop/remove the service unit and script, and finally reload systemd. Setting only `health_cron_state: absent` removes the schedule but does not necessarily remove the installed unit or script. That is why the role's cleanup tasks are separate.

## Implementation history — from a script to scheduled automation

### Stage 1 — Start with a standalone health-check script

The first component was `health-check.sh`, which reported time, hostname, uptime, memory and root-filesystem usage. This made it possible to verify the health-check operation independently before adding any scheduling.

```bash
bash health-check.sh
```

### Stage 2 — Deploy the script through Ansible

We added an Ansible `copy` task to place the script in `/usr/local/bin` with executable permissions (`0755`). Ansible now controlled the installed script's content and permissions.

### Stage 3 — Wrap the script in a systemd oneshot unit

The `health-check.service.j2` template defined `Type=oneshot` and `ExecStart` pointing to the installed script. We added a `template` task, conditional `daemon_reload` and a service-start task for validation.

This created a standard service interface, allowing `systemctl start` and `journalctl -u` to be used for execution and inspection.

### Stage 4 — Schedule execution with cron

The `cron` module added a root crontab entry that runs `systemctl start ansible-health-check.service` every five minutes. The important distinction is that **cron schedules**, **systemd executes**, and **Ansible configures** both.

### Stage 5 — Organize into a role and add cleanup

The final structure separated script deployment, systemd, cron and cleanup into task files. Cleanup was needed because removing only the cron entry does not remove the unit or script.

```text
script → Ansible copy → systemd oneshot → cron schedule
                              ↑
                     Ansible-managed unit
```

The full source snippets, variables and verification commands are included in Labs 3–4 above.

