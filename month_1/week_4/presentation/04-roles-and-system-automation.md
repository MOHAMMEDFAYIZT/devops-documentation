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
