# Ansible System Automation

## 1. Overview

Ansible can automate operating system operations such as:

- Shell script deployment.
- Systemd service configuration.
- Scheduled execution using cron.
- Installation and removal of automation components.

The implementation uses a reusable role to deploy a periodic
system health check.

## 2. Architecture

```text
Ansible Control Node
        |
        v
Managed Host
        |
        v
Root Crontab
        |
        | Every 5 minutes
        v
Systemd Service
        |
        v
Health Check Script
        |
        v
Systemd Journal
```

Cron handles scheduling, systemd manages service execution,
and journald captures the script output.

## 3. Project Structure

```text
ansible-lab/
├── system-automation.yml
└── roles/
    └── system_automation/
        ├── defaults/
        │   └── main.yml
        ├── files/
        │   └── health-check.sh
        ├── templates/
        │   └── health-check.service.j2
        └── tasks/
            ├── main.yml
            ├── scripts.yml
            ├── systemd.yml
            ├── cron.yml
            └── cleanup.yml
```

## 4. Playbook

### system-automation.yml

```yaml
---
- name: Automate system operations
  hosts: "{{ target_hosts | default('local') }}"
  become: true

  roles:
    - system_automation
```

The target hosts can be selected dynamically during execution.

## 5. Role Variables

### defaults/main.yml

```yaml
---
system_automation_state: present

health_script_path: /usr/local/bin/ansible-health-check.sh
health_service_name: ansible-health-check

health_cron_minute: "*/5"
health_cron_state: present
```

| Variable | Purpose |
|---|---|
| system_automation_state | Controls deployment or removal of the role |
| health_script_path | Destination of the shell script |
| health_service_name | Name of the systemd service |
| health_cron_minute | Cron execution interval |
| health_cron_state | Controls presence of the cron entry |

These are user-defined role variables, not predefined Ansible
keywords.

## 6. Shell Script Automation

### files/health-check.sh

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

### tasks/scripts.yml

```yaml
---
- name: Deploy health check script
  ansible.builtin.copy:
    src: health-check.sh
    dest: "{{ health_script_path }}"
    owner: root
    group: root
    mode: '0755'
```

The copy module transfers the script from the role's files
directory to the managed host.

The destination is executable by all users but writable only
by its owner.

## 7. Systemd Service Automation

### templates/health-check.service.j2

```ini
[Unit]
Description=Ansible Health Check

[Service]
Type=oneshot
ExecStart={{ health_script_path }}
```

### Service Configuration

| Directive | Purpose |
|---|---|
| Description | Human-readable service description |
| Type=oneshot | Executes a finite operation and exits |
| ExecStart | Command executed when the service starts |

A oneshot service without RemainAfterExit normally becomes
inactive after successful execution.

This does not indicate a service failure.

### tasks/systemd.yml

```yaml
---
- name: Deploy systemd service
  ansible.builtin.template:
    src: health-check.service.j2
    dest: "/etc/systemd/system/{{ health_service_name }}.service"
    owner: root
    group: root
    mode: '0644'
  register: health_service_unit

- name: Reload systemd unit definitions
  ansible.builtin.systemd_service:
    daemon_reload: true
  when: health_service_unit.changed

- name: Validate deployment by executing health check service
  ansible.builtin.systemd_service:
    name: "{{ health_service_name }}.service"
    state: started
```

### Execution Behaviour

1. Render and deploy the service unit.
2. Reload systemd if the unit file changes.
3. Execute the service to validate the deployment.

daemon_reload instructs systemd to reload its unit definitions.
It does not restart the service itself.

The final task executes the oneshot service on each normal
playbook run because the service returns to an inactive state
after completion.

## 8. Cron Automation

### tasks/cron.yml

```yaml
---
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

### Cron Module Arguments

| Argument | Purpose |
|---|---|
| name | Unique identifier used by Ansible |
| user | User whose crontab is managed |
| minute | Minute schedule |
| hour | Hour schedule |
| day | Day of the month |
| month | Month schedule |
| weekday | Day of the week |
| job | Command executed by cron |
| state | Presence or absence of the entry |

### Generated Crontab Entry

```cron
#Ansible: Ansible periodic health check
*/5 * * * * /usr/bin/systemctl start ansible-health-check.service
```

Ansible uses the name argument to identify and manage the
existing cron entry without creating duplicates.

The root crontab is managed because the operation requires
system-level privileges.

## 9. Lifecycle Management

Lifecycle management allows the same role to deploy or remove
its managed components.

```yaml
system_automation_state: present
```

This variable is evaluated by conditional tasks.

It is not a global Ansible state setting.

Different modules support different operations:

| Module | Removal mechanism |
|---|---|
| cron | state: absent |
| file | state: absent |
| systemd_service | state: stopped |
| copy | Remove destination using file module |
| template | Remove destination using file module |

### tasks/main.yml

```yaml
---
- name: Validate lifecycle state
  ansible.builtin.assert:
    that:
      - system_automation_state in ['present', 'absent']
    fail_msg: Invalid system automation state
  tags:
    - always

- name: Deploy system automation
  when: system_automation_state == "present"
  block:
    - name: Deploy scripts
      ansible.builtin.import_tasks: scripts.yml
      tags:
        - scripts

    - name: Configure systemd
      ansible.builtin.import_tasks: systemd.yml
      tags:
        - systemd

    - name: Configure cron
      ansible.builtin.import_tasks: cron.yml
      tags:
        - cron

- name: Remove system automation
  ansible.builtin.import_tasks: cleanup.yml
  when: system_automation_state == "absent"
  tags:
    - cleanup
```

### tasks/cleanup.yml

```yaml
---
- name: Remove scheduled health check
  ansible.builtin.cron:
    name: Ansible periodic health check
    user: root
    state: absent

- name: Check whether service exists
  ansible.builtin.stat:
    path: "/etc/systemd/system/{{ health_service_name }}.service"
  register: health_unit

- name: Stop health check service
  ansible.builtin.systemd_service:
    name: "{{ health_service_name }}.service"
    state: stopped
  when: health_unit.stat.exists

- name: Remove systemd unit file
  ansible.builtin.file:
    path: "/etc/systemd/system/{{ health_service_name }}.service"
    state: absent
  register: unit_removed

- name: Reload systemd unit definitions
  ansible.builtin.systemd_service:
    daemon_reload: true
  when: unit_removed.changed

- name: Remove health check script
  ansible.builtin.file:
    path: "{{ health_script_path }}"
    state: absent
```

### Removal Order

```text
Remove cron entry
        |
        v
Stop service
        |
        v
Remove service unit
        |
        v
Reload systemd
        |
        v
Remove shell script
```

The scheduler is removed first to prevent new service
executions during cleanup.

The stat module checks whether the service unit exists before
attempting to stop it.

## 10. Execution

### Validate Syntax

```bash
ansible-playbook system-automation.yml --syntax-check
```

### Deploy Locally

```bash
ansible-playbook system-automation.yml
```

### Deploy Remotely

```bash
ansible-playbook system-automation.yml \
  -e "target_hosts=remote"
```

### Change Execution Interval

```bash
ansible-playbook system-automation.yml \
  -e "health_cron_minute=*/10"
```

### Remove Deployment

```bash
ansible-playbook system-automation.yml \
  -e "system_automation_state=absent"
```

## 11. Verification

### Verify Script

```bash
ls -l /usr/local/bin/ansible-health-check.sh
```

### Verify Service

```bash
systemctl cat ansible-health-check.service
systemctl status ansible-health-check.service
```

### Execute Service Manually

```bash
sudo systemctl start ansible-health-check.service
```

### Verify Cron Entry

```bash
sudo crontab -l
```

### View Service Logs

```bash
sudo journalctl -u ansible-health-check.service
```

### Monitor Service Logs

```bash
sudo journalctl -u ansible-health-check.service -f
```

## 12. Filesystem Locations

| Location | Purpose |
|---|---|
| /usr/local/bin/ | Locally installed executable scripts |
| /etc/systemd/system/ | Administrator-managed systemd units |
| /var/spool/cron/crontabs/ | User crontabs on Ubuntu |
| /var/log/journal/ | Persistent systemd journal storage |
| /run/log/journal/ | Volatile systemd journal storage |

Crontab files should be managed using crontab commands or
automation modules rather than edited directly.

Systemd journal files use a binary format and should be
accessed using journalctl.

A separate application log file is unnecessary in this
implementation because systemd captures the script output.

## 13. Implementation Notes

- Cron is responsible for periodic execution.
- Systemd is responsible for service execution and logging.
- The oneshot service does not need to be enabled at boot.
- Repeated deployment does not create duplicate cron entries.
- Executing the oneshot service is an intentional repeated
  operation.
- Cleanup preserves historical journal logs.
- Systemd timers are an alternative to cron but are not used
  in this implementation.