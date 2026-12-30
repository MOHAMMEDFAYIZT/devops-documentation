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
The following shows the core deployment block and rescue logic. It is a presentation-oriented version of the lab's implementation, not a complete standalone playbook; combine with the preceding play's variables and tasks.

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
