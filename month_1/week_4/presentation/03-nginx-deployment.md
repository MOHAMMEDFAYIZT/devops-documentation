# 03 — End-to-End Dynamic Nginx Deployment

## Objective
Automate package installation, service startup, dynamic virtual-host configuration, syntax validation, reload and recovery. Port 8085 was chosen to avoid replacing EmployeeHub's Nginx site on port 80.

## Lab 1: OS-aware installation and service management
```yaml
---
- name: Deploy and configure Nginx
  hosts: "{{ target_hosts | default('local') }}"
  become: true
  gather_facts: true

  vars:
    package_state: present
    nginx_port: 8085
    nginx_config: /etc/nginx/conf.d/ansible-demo.conf

  tasks:
    - name: Manage Nginx on Debian systems
      ansible.builtin.apt:
        name: nginx
        state: "{{ package_state }}"
      when: ansible_facts['os_family'] == 'Debian'

    - name: Manage Nginx on Red Hat systems
      ansible.builtin.dnf:
        name: nginx
        state: "{{ package_state }}"
      when: ansible_facts['os_family'] == 'RedHat'

    - name: Manage Nginx on other systems
      ansible.builtin.package:
        name: nginx
        state: "{{ package_state }}"
      when: ansible_facts['os_family'] not in ['Debian', 'RedHat']

    - name: Ensure Nginx is running and enabled
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
      when: package_state != 'absent'
```

This demonstrates OS facts, conditional execution and reusable variables. Cross-platform branches were written; the confirmed lab host was Ubuntu.

## Lab 2: Advanced Jinja2 configuration
Variables added to the play:

```yaml
nginx_server_names:
  - localhost
  - demo.local
nginx_enable_access_log: true
nginx_headers:
  - name: X-Application
    value: Ansible-Demo
  - name: X-Environment
    value: Development
```

`templates/nginx.conf.j2`:

```jinja2
server {
    listen {{ nginx_port }};
    server_name {{ nginx_server_names | join(' ') }};

    {% if nginx_enable_access_log | bool %}
    access_log /var/log/nginx/ansible-demo-access.log;
    {% else %}
    access_log off;
    {% endif %}

    {% for header in nginx_headers %}
    add_header {{ header.name }} "{{ header.value }}";
    {% endfor %}

    location / {
        default_type text/plain;
        return 200 "Welcome to {{ inventory_hostname }}";
    }
}
```

Demonstrated `{{ }}` expressions, `{% if %}`, `{% for %}`, `join` and `bool` filters. `server_name` matches hostnames but does not create DNS records.

## Lab 3: Deploy, validate and recover
The following shows the core deployment block and rescue logic. It is a condensed version of the lab's implementation, not a complete standalone playbook; combine with the preceding play's variables and tasks.

```yaml
    - name: Check existing configuration
      ansible.builtin.stat:
        path: "{{ nginx_config }}"
      register: existing_config

    - name: Deploy configuration safely
      block:
        - name: Generate Nginx configuration
          ansible.builtin.template:
            src: templates/nginx.conf.j2
            dest: "{{ nginx_config }}"
            owner: root
            group: root
            mode: '0644'
            backup: true
          register: nginx_template
          notify: Reload Nginx

        - name: Validate Nginx configuration
          ansible.builtin.command: nginx -t
          changed_when: false

        - name: Apply pending reload
          ansible.builtin.meta: flush_handlers

      rescue:
        - name: Restore previous configuration if backed up
          ansible.builtin.copy:
            remote_src: true
            src: "{{ nginx_template.backup_file }}"
            dest: "{{ nginx_config }}"
            owner: root
            group: root
            mode: '0644'
          when:
            - nginx_template is defined
            - nginx_template.backup_file is defined

        - name: Remove invalid new configuration if no previous file existed
          ansible.builtin.file:
            path: "{{ nginx_config }}"
            state: absent
          when:
            - not existing_config.stat.exists
            - nginx_template is defined
            - nginx_template.changed | default(false)

        - name: Reload after rollback
          ansible.builtin.service:
            name: nginx
            state: reloaded
          when:
            - nginx_template is defined
            - nginx_template.changed | default(false)

        - name: Report failed deployment
          ansible.builtin.fail:
            msg: "Nginx deployment failed; rollback attempted."

  handlers:
    - name: Reload Nginx
      ansible.builtin.service:
        name: nginx
        state: reloaded
```

**Design considerations:** `register` stores module results; `stat` checks prior state; `backup: true` saves the previous destination when replaced; `block/rescue` handles task failure; `flush_handlers` applies notified changes after validation. The rescue path attempts recovery, not an unconditional guarantee of restoration. For stronger safety, validate the candidate template before replacing the live file.

## Lab 4: Execute and verify
```bash
ansible-playbook deploy-nginx.yml --syntax-check
ansible-playbook deploy-nginx.yml -e 'target_hosts=local'
sudo nginx -t
curl -i http://127.0.0.1:8085/
curl -i -H 'Host: demo.local' http://127.0.0.1:8085/
sudo cat /etc/nginx/conf.d/ansible-demo.conf
```

**Observed result (29 Dec):** Local run showed package/service tasks `ok`, configuration template `changed`, `nginx -t` `ok` and reload handler execution. A full intentionally broken-config rollback test was not established in the available record.

## Concepts covered
Facts, conditional modules, Jinja2, template, stat, register, handlers, notifications, `changed_when`, `block/rescue`, backup, rollback, idempotence and validation.

## Understanding the deployment sequence

### 1. Gather facts and choose a package manager

`gather_facts: true` makes values such as `ansible_facts['os_family']` available. Ubuntu belongs to the Debian family, so the `apt` task executes and the `dnf` branch is skipped. The generic `package` branch is a fallback for other supported platforms; writing it does not mean it was tested on every Linux distribution.

### 2. Generate a host-specific configuration

The Jinja2 template is rendered using the selected host's variables. The `join(' ')` filter turns the list of names into a valid space-separated Nginx `server_name` directive. The `if` controls whether access logging appears; the `for` loop generates one `add_header` directive per configured header.

A rendered result looks like:

```nginx
server {
    listen 8085;
    server_name localhost demo.local;
    access_log /var/log/nginx/ansible-demo-access.log;
    add_header X-Application "Ansible-Demo";
    add_header X-Environment "Development";
    location / {
        default_type text/plain;
        return 200 "Welcome to localhost";
    }
}
```

Nginx sees this **rendered configuration**, not the original `.j2` template. Both `localhost` and `demo.local` can select the same server block, provided the request reaches Nginx with the corresponding hostname.

### 3. Detect changes and notify the handler

`register: nginx_template` saves the template task's result. If the file content changes, Ansible marks the task `changed` and notifies `Reload Nginx`. A notified handler normally runs later, not immediately at the point of notification. `meta: flush_handlers` forces pending handlers to run at that point, after validation.

### 4. Validate before reloading

`nginx -t` checks Nginx configuration syntax and certain configuration validity constraints. `changed_when: false` prevents this read-only check from appearing as a modification. Validation is important because reloading a broken config could disrupt a working service.

### 5. Recover when a task fails

The `rescue` section runs when a task inside the `block` fails in a way Ansible can rescue. If a previous file was backed up, it attempts to restore it. If the file was newly created and invalid, it attempts to remove it. Finally it reports that deployment failed. **This is attempted rollback, not a guarantee**: restore and reload can themselves fail.

### What was verified

The local run on 29 December showed `Generate Nginx configuration: changed`, `Validate Nginx configuration: ok`, and the reload handler executing. That confirms the normal change-and-apply path. A deliberately invalid template should be tested separately to prove the rescue path.

### Useful follow-up checks

```bash
sudo nginx -T | grep -A15 'listen 8085'
curl -i -H 'Host: demo.local' http://127.0.0.1:8085/
sudo systemctl status nginx
```

`nginx -T` prints the effective parsed configuration. The curl command tests hostname matching without requiring a DNS record for `demo.local`.

## Implementation history — how the Nginx playbook evolved

Rather than treating the final playbook as a single starting point, the stages below show **which capabilities were added and why**. The code excerpts show the additions at each stage; the complete integrated implementation is covered in the labs above.

### Stage 1 — Basic package and service management

The initial playbook managed Nginx on the selected machine with two tasks:

```yaml
---
- name: Configure Nginx
  hosts: all
  become: true

  tasks:
    - name: Ensure Nginx is installed
      ansible.builtin.apt:
        name: nginx
        state: present

    - name: Ensure Nginx is running and enabled
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

This established the desired-state approach: `present` installs the package only when needed; `started` and `enabled` handle the current service state and boot-time activation.

### Stage 2 — Dynamic host selection and configuration

Initially, `hosts: all` meant the playbook applied to all matching inventory hosts. We made the target selectable:

```yaml
hosts: "{{ target_hosts | default('local') }}"
```

```bash
ansible-playbook deploy-nginx.yml -e 'target_hosts=local'
```

This kept the playbook reusable while allowing explicit selection of local or remote inventory groups.

### Stage 3 — OS-specific package handling

The initial `apt` module was Ubuntu/Debian-specific. We enabled fact gathering and added `when` conditions for Debian, Red Hat and a generic fallback. See **Lab 1** above for the full task code.

```yaml
when: ansible_facts['os_family'] == 'Debian'
```

Ansible evaluates the condition before running the task; unmatched branches show as `skipping`. This code was developed for portability, while the confirmed run was on Ubuntu.

### Stage 4 — Generate configuration with Jinja2

Next we introduced `nginx_port`, `nginx_server_names`, logging controls and custom headers. A template replaced hardcoded configuration:

```jinja2
listen {{ nginx_port }};
server_name {{ nginx_server_names | join(' ') }};
```

Later we expanded the template with `if` and `for` statements. This let the same template generate different Nginx configurations for different variables or hosts.

### Stage 5 — Track changes and reload only when necessary

The template task gained `register` and `notify`, and a handler was introduced:

```yaml
- name: Generate Nginx configuration
  ansible.builtin.template:
    src: templates/nginx.conf.j2
    dest: "{{ nginx_config }}"
    backup: true
  register: nginx_template
  notify: Reload Nginx
```

A handler is queued only when its notifying task reports `changed`. This avoids unnecessary reloads on unchanged configurations.

### Stage 6 — Validation, backup and recovery

We added `nginx -t`, `block/rescue`, file existence checks with `stat`, backup restoration and removal of invalid newly created files. The purpose was to avoid applying an invalid configuration and to attempt restoration when deployment fails.

```yaml
- name: Validate Nginx configuration
  ansible.builtin.command: nginx -t
  changed_when: false
```

The full recovery block appears in **Lab 3**. Note that a rescue block is not equivalent to guaranteed rollback: recovery tasks can also fail.

### Stage 7 — Refactor into reusable roles

After the playbook grew, we separated package installation, service management, configuration and rollback into task files under `roles/nginx/`. Role defaults hold configurable values; handlers and templates remain in their dedicated directories.

This refactoring changed **code organization**, not the intended Nginx behavior. See [Roles and system automation](04-roles-and-system-automation.md) for the structure and commands.

### Verification across stages

```bash
ansible-playbook deploy-nginx.yml --syntax-check
ansible-playbook deploy-nginx.yml -e 'target_hosts=local'
sudo nginx -t
curl -i http://127.0.0.1:8085/
```

The confirmed local run showed a changed template, successful syntax validation and a reload. The rollback failure path remains a separate test to perform.

