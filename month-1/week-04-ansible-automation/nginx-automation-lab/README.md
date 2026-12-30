# Ansible Practical Lab — Dynamic Nginx Deployment

## 1. Project Overview

This project implements automated Nginx deployment
and configuration management using Ansible.

The objective is to develop a reusable playbook
that supports multiple managed hosts, different
operating systems, dynamic configuration generation,
service management and failure recovery.

Unlike a basic package installation playbook,
this implementation considers the existing system
state, configuration validity, service availability
and recovery requirements.

## 2. Project Objectives

- Manage local and remote machines using Ansible.
- Select target hosts dynamically.
- Detect the operating system using Ansible facts.
- Support different package managers.
- Control package states through variables.
- Generate Nginx configuration using Jinja2.
- Manage service startup and boot-time availability.
- Reload Nginx only when configuration changes.
- Validate configuration before applying changes.
- Create configuration backups when required.
- Attempt rollback when configuration deployment fails.
- Preserve recovery backups after unsuccessful deployments.
- Maintain idempotent automation where possible.

## 3. Lab Environment

| Component | Configuration |
|---|---|
| Control node | Local Ubuntu laptop |
| Local managed node | localhost |
| Remote managed node | Partner laptop |
| Operating system | Ubuntu |
| Ansible connection | Local and SSH |
| Remote authentication | Passwordless SSH |
| Privilege escalation | sudo |
| Credential protection | Ansible Vault |
| Web server | Nginx |
| Demonstration port | 8085 |
| Configuration engine | Jinja2 |

The existing EmployeeHub application uses Nginx
on port 80.

The demonstration uses a separate configuration
file and port 8085 to avoid replacing the
EmployeeHub site configuration.

Both configurations still share the same Nginx
service and main configuration.

## 4. Project Directory Structure

```text
ansible-lab/
│
├── ansible.cfg
├── inventory.ini
├── nginx.yml
├── deploy-nginx.yml
│
├── host_vars/
│   ├── localhost.yml
│   └── partner.yml
│
└── templates/
    └── nginx.conf.j2
```

### File Responsibilities

| File | Purpose |
|---|---|
| ansible.cfg | Project-level Ansible settings |
| inventory.ini | Managed host definitions |
| nginx.yml | Initial basic Nginx playbook |
| deploy-nginx.yml | Advanced Nginx deployment |
| host_vars/localhost.yml | Encrypted local host variables |
| host_vars/partner.yml | Encrypted remote host variables |
| templates/nginx.conf.j2 | Dynamic Nginx configuration template |

The Vault password file is stored separately
from the project directory.

```text
~/.config/ansible/vault-pass
```

This prevents the password file from being
accidentally committed with the project.

## 5. Ansible Configuration

File:

```text
ansible.cfg
```

Contents:

```ini
[defaults]
inventory = ./inventory.ini
vault_password_file = ~/.config/ansible/vault-pass
```

### Configuration Behaviour

The inventory setting allows Ansible to use
inventory.ini without requiring the -i option
for every command.

The vault_password_file setting allows Ansible
to decrypt encrypted variable files without
requiring the --vault-password-file option
for every execution.

Before configuring ansible.cfg:

```bash
ansible-playbook -i inventory.ini nginx.yml \
  --vault-password-file ~/.config/ansible/vault-pass
```

After configuring ansible.cfg:

```bash
ansible-playbook nginx.yml
```

Verify the active configuration:

```bash
ansible --version
```

Display explicitly configured settings:

```bash
ansible-config dump --only-changed
```

Execute commands from the project directory
to ensure the intended ansible.cfg is discovered.

## 6. Inventory Configuration

File:

```text
inventory.ini
```

Contents:

```ini
[local]
localhost ansible_connection=local ansible_python_interpreter=/home/mohammedfayizt/.local/bin/python3.12

[remote]
partner ansible_host=PARTNER_IP ansible_user=fayiz
```

Replace PARTNER_IP with the actual reachable
IP address of the partner laptop.

### Local Connection

```ini
ansible_connection=local
```

Ansible executes operations directly on the
control machine without establishing an SSH
connection.

### Remote Connection

```ini
ansible_host=PARTNER_IP
ansible_user=fayiz
```

Ansible connects to the partner laptop using
SSH and authenticates as the fayiz user.

### Inventory Groups

```text
all
│
├── local
│   └── localhost
│
└── remote
    └── partner
```

Available target patterns include:

- localhost
- partner
- local
- remote
- all

### Verify Inventory

```bash
ansible-inventory --graph
```

### Verify Connectivity

```bash
ansible all -m ansible.builtin.ping
```

Expected successful result:

```text
localhost | SUCCESS
partner   | SUCCESS
```

The Ansible ping module verifies Ansible
connectivity and module execution.

It is not an ICMP network ping.

## 7. Host-Specific Privilege Escalation

The local and remote machines use different
sudo passwords.

A single interactive become password supplied
using -K is not sufficient when both machines
require different credentials.

Therefore, host-specific variables are used.

```text
host_vars/
├── localhost.yml
└── partner.yml
```

Conceptual decrypted content of localhost.yml:

```yaml
ansible_become_password: "LOCAL_SUDO_PASSWORD"
```

Conceptual decrypted content of partner.yml:

```yaml
ansible_become_password: "REMOTE_SUDO_PASSWORD"
```

These are placeholders, not actual credentials.

Both files are encrypted using Ansible Vault.

### Create Vault Password File

```bash
mkdir -p ~/.config/ansible
chmod 700 ~/.config/ansible

vim ~/.config/ansible/vault-pass

chmod 600 ~/.config/ansible/vault-pass
```

The password file contains the Vault encryption
password, not the individual machine sudo
passwords.

### Create Encrypted Host Variables

```bash
mkdir -p host_vars
```

```bash
EDITOR=vim ansible-vault create host_vars/localhost.yml \
  --vault-password-file ~/.config/ansible/vault-pass
```

```bash
EDITOR=vim ansible-vault create host_vars/partner.yml \
  --vault-password-file ~/.config/ansible/vault-pass
```

### Edit Existing Encrypted Variables

```bash
EDITOR=vim ansible-vault edit host_vars/localhost.yml
```

```bash
EDITOR=vim ansible-vault edit host_vars/partner.yml
```

These commands use the configured Vault password
file when executed from the project directory.

### Credential Flow

```text
Vault password file
         |
         v
Decrypt host-specific variable files
         |
         +-----------------------+
         |                       |
 localhost.yml              partner.yml
         |                       |
 Local sudo password       Remote sudo password
         |                       |
         v                       v
 Local privilege           Remote privilege
 escalation                escalation
```

The Vault password and sudo passwords serve
different purposes.

Ansible Vault protects stored variables.

The become mechanism uses the decrypted sudo
credentials to obtain elevated privileges.

The Vault password file itself is plaintext
and must be protected from unauthorized access.

## 8. Initial Basic Nginx Playbook

File:

```text
nginx.yml
```

Contents:

```yaml
---
- name: Configure nginx
  hosts: all
  become: true

  tasks:
    - name: Ensure nginx is installed
      ansible.builtin.apt:
        name: nginx
        state: present

    - name: Ensure nginx is running and enabled
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

Execute:

```bash
ansible-playbook nginx.yml
```

### Limitations

The initial implementation:

- Uses a fixed host pattern.
- Assumes a Debian-based operating system.
- Does not generate configuration files.
- Does not support runtime configuration parameters.
- Does not validate Nginx configuration.
- Does not implement change-triggered reloads.
- Does not implement configuration rollback.

The advanced deployment playbook addresses
these limitations.

The original nginx.yml is retained as a basic
reference implementation.

## 9. Nginx Configuration Template

Create the template directory:

```bash
mkdir -p templates
```

Create the template:

```bash
vim templates/nginx.conf.j2
```

Contents:

```jinja2
server {
    listen {{ nginx_port }};
    server_name {{ nginx_server_name }};

    location / {
        default_type text/plain;
        return 200 "Welcome to {{ inventory_hostname }}";
    }
}
```

### Template Variables

| Variable | Purpose |
|---|---|
| nginx_port | Nginx listening port |
| nginx_server_name | Virtual server name |
| inventory_hostname | Current Ansible inventory host identifier |

The first two variables are user-defined.

The inventory_hostname variable is automatically
provided by Ansible.

### Generated Configuration on localhost

Using the default variable values:

```nginx
server {
    listen 8085;
    server_name localhost;

    location / {
        default_type text/plain;
        return 200 "Welcome to localhost";
    }
}
```

### Generated Configuration on partner

```nginx
server {
    listen 8085;
    server_name localhost;

    location / {
        default_type text/plain;
        return 200 "Welcome to partner";
    }
}
```

The same template produces host-specific
configuration content.

### Destination File

```text
/etc/nginx/conf.d/ansible-demo.conf
```

The generated configuration is included by
the main Nginx configuration on installations
that include conf.d/*.conf.

## 10. Final Advanced Nginx Playbook

File:

```text
deploy-nginx.yml
```

Contents:

```yaml
---
- name: Deploy and configure Nginx
  hosts: "{{ target_hosts | default('local') }}"
  become: true
  gather_facts: true

  vars:
    package_state: present
    nginx_port: 8085
    nginx_server_name: localhost
    nginx_config: /etc/nginx/conf.d/ansible-demo.conf

  tasks:
    # Install Nginx based on operating system
    - name: Install Nginx on Debian systems
      ansible.builtin.apt:
        name: nginx
        state: "{{ package_state }}"
        update_cache: true
        cache_valid_time: 3600
      when: ansible_facts['os_family'] == "Debian"

    - name: Install Nginx on Red Hat systems
      ansible.builtin.dnf:
        name: nginx
        state: "{{ package_state }}"
        update_cache: true
      when: ansible_facts['os_family'] == "RedHat"

    - name: Install Nginx on other systems
      ansible.builtin.package:
        name: "{{ custom_package | default('nginx') }}"
        use: "{{ custom_manager | default('auto') }}"
        state: "{{ package_state }}"
      when: ansible_facts['os_family'] not in ["Debian", "RedHat"]

    # Configure and deploy
    - name: Configure Nginx
      when: package_state != "absent"
      block:
        - name: Ensure Nginx is running and enabled
          ansible.builtin.service:
            name: nginx
            state: started
            enabled: true

        - name: Check existing configuration
          ansible.builtin.stat:
            path: "{{ nginx_config }}"
          register: existing_config

        - name: Deploy and validate configuration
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

            - name: Execute notified handlers
              ansible.builtin.meta: flush_handlers

          rescue:
            - name: Restore previous configuration
              ansible.builtin.copy:
                src: "{{ nginx_template.backup_file }}"
                dest: "{{ nginx_config }}"
                remote_src: true
                owner: "{{ existing_config.stat.uid }}"
                group: "{{ existing_config.stat.gid }}"
                mode: "{{ existing_config.stat.mode }}"
              when:
                - existing_config.stat.exists
                - nginx_template is defined
                - nginx_template.backup_file is defined

            - name: Remove newly created invalid configuration
              ansible.builtin.file:
                path: "{{ nginx_config }}"
                state: absent
              when:
                - not existing_config.stat.exists
                - nginx_template is defined
                - nginx_template.changed | default(false)

            - name: Validate configuration after rollback
              ansible.builtin.command: nginx -t
              changed_when: false

            - name: Reload Nginx after rollback
              ansible.builtin.service:
                name: nginx
                state: reloaded
              when:
                - nginx_template is defined
                - nginx_template.changed | default(false)

            - name: Stop deployment
              ansible.builtin.fail:
                msg: >-
                  Nginx deployment failed.
                  Rollback attempted.
                  Check Nginx configuration and service status.

        # Clean up only after successful deployment
        - name: Remove backup after successful deployment
          ansible.builtin.file:
            path: "{{ nginx_template.backup_file }}"
            state: absent
          when:
            - nginx_template is defined
            - nginx_template.backup_file is defined

  handlers:
    - name: Reload Nginx
      ansible.builtin.service:
        name: nginx
        state: reloaded
```

## 11. Playbook Execution Architecture

```text
Start playbook
      |
      v
Load Ansible configuration
      |
      v
Load inventory and host variables
      |
      v
Decrypt encrypted variables
      |
      v
Resolve target hosts
      |
      v
Establish local or SSH connection
      |
      v
Perform privilege escalation
      |
      v
Gather system facts
      |
      v
Select appropriate package task
      |
      v
Manage Nginx package
      |
      v
Check requested package state
      |
      +---------------------------+
      |                           |
   absent                  present / latest
      |                           |
Skip configuration                v
                         Ensure service running
                                  |
                                  v
                         Inspect existing config
                                  |
                                  v
                         Deploy Jinja2 template
                                  |
                                  v
                         Validate configuration
                                  |
                         +--------+--------+
                         |                 |
                       Valid             Invalid
                         |                 |
                         v                 v
                  Flush handlers       Attempt rollback
                         |                 |
                         v                 v
                  Remove backup       Report failure
                         |
                         v
                  Complete deployment
```

This represents the intended execution flow.

Handler failures and unexpected execution errors
have additional limitations described later.

## 12. Dynamic Host Selection

The playbook uses:

```yaml
hosts: "{{ target_hosts | default('local') }}"
```

This allows the target host pattern to be
provided during execution.

### Default Execution

```bash
ansible-playbook deploy-nginx.yml
```

Effective target:

```text
local
```

### Target Partner Laptop

```bash
ansible-playbook deploy-nginx.yml \
  -e "target_hosts=partner"
```

### Target Remote Group

```bash
ansible-playbook deploy-nginx.yml \
  -e "target_hosts=remote"
```

### Target All Hosts

```bash
ansible-playbook deploy-nginx.yml \
  -e "target_hosts=all"
```

### Verify Host Selection Before Execution

```bash
ansible-playbook deploy-nginx.yml \
  -e "target_hosts=all" \
  --list-hosts
```

### Using --limit

Ansible also supports limiting an existing
host selection.

```bash
ansible-playbook deploy-nginx.yml \
  -e "target_hosts=all" \
  --limit partner
```

The --limit option narrows the hosts already
selected by the play.

It cannot expand the original host selection.

For example, using --limit partner without
overriding the default local target will not
automatically add partner to the play.

## 13. Operating System Detection

The playbook gathers system information using:

```yaml
gather_facts: true
```

The relevant fact is:

```yaml
ansible_facts['os_family']
```

For Ubuntu:

```text
Debian
```

For a typical Red Hat-based distribution:

```text
RedHat
```

The operating system family determines which
package management task executes.

```text
                 OS family
                     |
       +-------------+-------------+
       |             |             |
     Debian        RedHat        Other
       |             |             |
       v             v             v
      apt           dnf         package
```

Each host evaluates its own operating system
facts independently.

Therefore, different managed hosts can execute
different package management tasks within
the same playbook.

## 14. Package Management Strategy

### Debian Branch

```yaml
ansible.builtin.apt:
  name: nginx
  state: "{{ package_state }}"
  update_cache: true
  cache_valid_time: 3600
```

The package cache is refreshed when required
according to the configured cache validity.

The cache validity is specified in seconds.

```text
3600 seconds = 1 hour
```

### Red Hat Branch

```yaml
ansible.builtin.dnf:
  name: nginx
  state: "{{ package_state }}"
  update_cache: true
```

The dnf module handles package management
on compatible Red Hat-based systems.

### Generic Fallback

```yaml
ansible.builtin.package:
  name: "{{ custom_package | default('nginx') }}"
  use: "{{ custom_manager | default('auto') }}"
  state: "{{ package_state }}"
```

The fallback allows automatic package manager
selection or an explicitly supplied module.

Example:

```bash
ansible-playbook deploy-nginx.yml \
  -e "target_hosts=other_host" \
  -e "custom_package=nginx custom_manager=community.general.pacman"
```

This is an illustrative command.

The target must exist in the inventory and
the corresponding package manager module
must be available.

The fallback variables apply only to the
generic package management task.

### Compatibility Limitation

The fallback does not automatically handle
differences in service names, configuration
paths, repositories or security policies.

The current laptops are Ubuntu-based.

The Red Hat and generic fallback branches
require testing on appropriate systems.

## 15. Runtime Package State

Default variable:

```yaml
package_state: present
```

Supported intended values:

| State | Behaviour |
|---|---|
| present | Ensure Nginx is installed |
| latest | Install or upgrade to the latest available package |
| absent | Remove the Nginx package |

Default installation:

```bash
ansible-playbook deploy-nginx.yml
```

Request latest available version:

```bash
ansible-playbook deploy-nginx.yml \
  -e "package_state=latest"
```

Package removal is technically supported
by the package management tasks.

However, it must not be tested casually
on the existing EmployeeHub host.

Removing Nginx could interrupt EmployeeHub
and other applications using the same service.

The current playbook is not a complete
application-specific uninstall procedure.

## 16. Conditional Configuration Block

The configuration block uses:

```yaml
- name: Configure Nginx
  when: package_state != "absent"
  block:
    ...
```

When package_state is present or latest,
the configuration tasks can execute.

When package_state is absent, the configuration
tasks are skipped.

```text
Package operation completed
           |
           v
package_state != "absent"?
           |
     +-----+-----+
     |           |
    Yes          No
     |           |
Configure      Skip
Nginx          configuration
```

This prevents Ansible from attempting to
configure and start Nginx after requesting
its removal.

## 17. Service Management

The playbook ensures that Nginx is running
and enabled.

```yaml
- name: Ensure Nginx is running and enabled
  ansible.builtin.service:
    name: nginx
    state: started
    enabled: true
```

Equivalent conceptual Linux operations:

```bash
sudo systemctl start nginx
sudo systemctl enable nginx
```

However, Ansible checks the desired service
state and avoids unnecessary changes.

### started

Ensures the service is currently running.

### enabled

Ensures the service is configured to start
automatically through the system's service
management mechanism.

Starting and enabling a service are separate
operations.

A service can be running without being enabled.

A service can also be enabled without currently
being active.

## 18. Inspecting Existing Configuration

Before deployment, the playbook checks whether
the destination configuration exists.

```yaml
- name: Check existing configuration
  ansible.builtin.stat:
    path: "{{ nginx_config }}"
  register: existing_config
```

The stat module retrieves filesystem information.

The register keyword stores the result in
existing_config.

### Existing Configuration

Illustrative result:

```yaml
existing_config:
  changed: false
  stat:
    exists: true
    uid: 0
    gid: 0
    mode: "0644"
```

### Missing Configuration

Illustrative result:

```yaml
existing_config:
  changed: false
  stat:
    exists: false
```

The information is used to distinguish
between replacing an existing file and
creating a new file.

The original ownership and permission mode
are also recorded for recovery.

## 19. Template Deployment

The configuration is generated using:

```yaml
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
```

### Deployment Operations

```text
Read source template
         |
         v
Resolve host-specific variables
         |
         v
Render Nginx configuration
         |
         v
Compare with existing destination
         |
    +----+----+
    |         |
Unchanged   Changed
    |         |
    |         v
    |    Create backup if required
    |         |
    |         v
    |    Deploy configuration
    |         |
    |         v
    |    Notify reload handler
    |         |
    +----+----+
         |
         v
Store module result
```

### Destination Ownership

```yaml
owner: root
group: root
mode: '0644'
```

Expected file permissions:

```text
-rw-r--r-- root root ansible-demo.conf
```

The root user can read and modify the file.

Group members and other users can read it.

The leading zero indicates that no special
permission bits are enabled.

## 20. Automatic Configuration Backup

The template module supports:

```yaml
backup: true
```

When an existing destination's contents
are replaced, Ansible creates a backup
of the previous contents.

Example backup filename:

```text
/etc/nginx/conf.d/ansible-demo.conf.12345.2026-12-28@10:30:00~
```

The actual filename is generated by Ansible.

The backup is created on the managed host,
not necessarily on the control node.

### Accessing the Backup Path

Because the template result is registered:

```yaml
register: nginx_template
```

The backup path can be accessed using:

```jinja2
{{ nginx_template.backup_file }}
```

### Why the Separate nginx_backup Variable Was Removed

The initial implementation manually defined:

```yaml
nginx_backup: /etc/nginx/conf.d/ansible-demo.conf.bak
```

It also required a separate task to copy
the existing configuration to that path.

The revised implementation uses the template
module's built-in backup functionality.

```yaml
backup: true
```

Therefore, the backup path is obtained
from the registered module result instead
of being manually defined.

### Important Behaviour

A backup is not guaranteed to be created
during every execution.

For example:

- The destination does not previously exist.
- The destination contents are unchanged.
- Only file metadata changes.
- The task fails before returning backup information.

The backup_file field must be checked before
it is accessed.

## 21. Configuration Validation

After generating the configuration, the
playbook executes:

```yaml
- name: Validate Nginx configuration
  ansible.builtin.command: nginx -t
  changed_when: false
```

Equivalent manual command:

```bash
sudo nginx -t
```

The command checks the complete Nginx
configuration, including included files.

### Successful Validation

```text
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

### Failed Validation

Nginx returns a non-zero exit code and
reports the configuration error.

Ansible normally marks the command task
as failed.

Because validation is inside the inner
deployment block, an ordinary validation
failure triggers the rescue section.

### Why changed_when Is False

The validation command does not intentionally
modify the configuration.

Therefore, it should not report an
unnecessary change.

```yaml
changed_when: false
```

This changes Ansible's change reporting.

It does not suppress command failures.

## 22. Handler-Based Service Reload

The template task contains:

```yaml
notify: Reload Nginx
```

The handler is defined as:

```yaml
handlers:
  - name: Reload Nginx
    ansible.builtin.service:
      name: nginx
      state: reloaded
```

When the template task reports changed,
the handler is notified.

When the template task reports ok,
no new notification is generated.

### Execution Flow

```text
Template task
      |
      v
Did configuration change?
      |
 +----+----+
 |         |
Yes        No
 |         |
Notify     No new
handler    notification
 |         |
 +----+----+
      |
      v
Validate configuration
      |
      v
Execute pending handlers
```

Nginx is reloaded rather than restarted
because ordinary configuration changes
normally do not require a complete
service restart.

## 23. Explicit Handler Execution

The playbook uses:

```yaml
- name: Execute notified handlers
  ansible.builtin.meta: flush_handlers
```

Normally, notified handlers execute at
predefined handler execution points.

In our deployment, the backup should
not be deleted before the reload has
been attempted.

### Without flush_handlers

```text
Generate configuration
          |
          v
Validate configuration
          |
          v
Delete backup
          |
          v
Reload handler executes later
```

### With flush_handlers

```text
Generate configuration
          |
          v
Validate configuration
          |
          v
Execute pending reload handler
          |
          v
Delete backup after success
```

The flush_handlers action executes pending
notified handlers at that point.

It does not force every handler to execute.

It also does not execute only the Nginx
handler if other handlers are pending.

## 24. Nested Block Design

The playbook contains two logical blocks.

### Outer Configuration Block

```text
Configure Nginx
│
├── Ensure service is running
├── Inspect existing configuration
├── Inner deployment block
└── Remove backup after success
```

The outer block is conditional on the
requested package state.

### Inner Deployment Block

```text
Deploy and validate configuration
│
├── block
│   ├── Generate configuration
│   ├── Validate configuration
│   └── Flush handlers
│
└── rescue
    ├── Restore previous configuration
    ├── Remove newly created configuration
    ├── Validate resulting configuration
    ├── Reload Nginx when appropriate
    └── Report deployment failure
```

### Why Nested Blocks Are Used

Starting the service and inspecting the
existing configuration are prerequisites.

If these operations fail before configuration
deployment begins, there may be nothing
to roll back.

By placing them outside the inner block,
the recovery logic is focused on the
configuration deployment operations.

This reduces the possibility of recovery
tasks attempting to use unavailable
filesystem information.

## 25. Rollback Scenario A — Existing Configuration

Suppose the managed host already contains:

```text
/etc/nginx/conf.d/ansible-demo.conf
```

The template module replaces the contents
and creates a backup.

The new configuration then fails validation.

### Filesystem State Before Recovery

```text
/etc/nginx/conf.d/
│
├── ansible-demo.conf
│   └── New invalid configuration
│
└── ansible-demo.conf.<timestamp>~
    └── Previous configuration
```

The rescue section attempts restoration:

```yaml
- name: Restore previous configuration
  ansible.builtin.copy:
    src: "{{ nginx_template.backup_file }}"
    dest: "{{ nginx_config }}"
    remote_src: true
    owner: "{{ existing_config.stat.uid }}"
    group: "{{ existing_config.stat.gid }}"
    mode: "{{ existing_config.stat.mode }}"
  when:
    - existing_config.stat.exists
    - nginx_template is defined
    - nginx_template.backup_file is defined
```

### Recovery Conditions

The restoration task executes only when:

1. The configuration existed before deployment.
2. The template result is available.
3. The generated backup path is available.

### Why remote_src Is True

The backup already exists on the managed
machine.

```yaml
remote_src: true
```

This instructs the copy module to read
the source from the managed host rather
than the control node.

### Restoring File Metadata

The original numeric owner ID, group ID
and permission mode were recorded by
the stat module.

These values are used to restore the
previous ownership and permissions.

This does not guarantee restoration of
every possible filesystem attribute.

## 26. Rollback Scenario B — First Deployment

Suppose the configuration does not exist
before execution.

The template module creates a new file.

The generated configuration fails validation.

There is no previous file to restore.

The appropriate recovery operation is
to remove the newly created invalid file.

```yaml
- name: Remove newly created invalid configuration
  ansible.builtin.file:
    path: "{{ nginx_config }}"
    state: absent
  when:
    - not existing_config.stat.exists
    - nginx_template is defined
    - nginx_template.changed | default(false)
```

### Recovery Conditions

The removal task executes only when:

1. The destination did not previously exist.
2. The template result is available.
3. The template task reported a change.

### Execution Flow

```text
Configuration did not exist
            |
            v
Generate new configuration
            |
            v
Validation fails
            |
            v
Remove newly created file
            |
            v
Validate remaining Nginx configuration
```

This attempts to restore the previous
filesystem state.

It does not remove the Nginx package
or reverse every earlier playbook operation.

## 27. Validation After Rollback

After attempting configuration recovery,
the playbook validates Nginx again.

```yaml
- name: Validate configuration after rollback
  ansible.builtin.command: nginx -t
  changed_when: false
```

This checks whether the resulting complete
configuration is valid.

If this validation fails, recovery itself
has failed and subsequent normal rescue
tasks do not continue.

### Reload After Rollback

```yaml
- name: Reload Nginx after rollback
  ansible.builtin.service:
    name: nginx
    state: reloaded
  when:
    - nginx_template is defined
    - nginx_template.changed | default(false)
```

The reload is attempted when the template
task reported a change.

The purpose is to apply the recovered
configuration to the running service.

The condition does not independently
prove that restoration succeeded.

Successful validation is required before
this task is reached.

## 28. Explicit Failure After Recovery

The final rescue task is:

```yaml
- name: Stop deployment
  ansible.builtin.fail:
    msg: >-
      Nginx deployment failed.
      Rollback attempted.
      Check Nginx configuration and service status.
```

### Why Explicit Failure Is Necessary

Ansible can continue execution after
a failed task is successfully handled
by a rescue section.

However, restoring the previous configuration
does not mean the requested deployment
succeeded.

```text
New configuration failed
           |
           v
Previous configuration restored
           |
           v
Service recovered
           |
           v
Deployment still unsuccessful
```

The fail module ensures the deployment
is reported as unsuccessful.

This distinction is important when the
playbook is executed by a CI/CD pipeline
or another automation system.

## 29. Backup Cleanup Strategy

The cleanup task executes after the inner
deployment block completes successfully.

```yaml
- name: Remove backup after successful deployment
  ansible.builtin.file:
    path: "{{ nginx_template.backup_file }}"
    state: absent
  when:
    - nginx_template is defined
    - nginx_template.backup_file is defined
```

### Successful Deployment

```text
Generate configuration
          |
          v
Validate configuration
          |
          v
Execute pending handlers
          |
          v
Remove temporary backup
```

### Failed Deployment

```text
Generate configuration
          |
          v
Deployment failure
          |
          v
Attempt rollback
          |
          v
Explicitly fail deployment
          |
          v
Backup cleanup not reached
```

### Why always Is Not Used

The initial implementation placed backup
cleanup inside always.

However, always can execute even when
recovery fails.

Deleting the backup after failed recovery
could remove the only available copy of
the previous configuration.

Therefore, backup cleanup is performed
only after successful deployment.

The backup is retained when deployment
fails, provided it was created.

### Backup Scope

These backups are temporary configuration
rollback resources.

They are not a complete long-term backup
or disaster recovery solution.

## 30. Complete Rollback Decision Flow

```text
Configuration deployment fails
              |
              v
Did the configuration previously exist?
              |
       +------+------+
       |             |
      Yes            No
       |             |
       v             v
Is backup         Did template
available?        report changed?
       |             |
   +---+---+     +---+---+
   |       |     |       |
  Yes      No   Yes      No
   |       |     |       |
Restore   Skip  Remove   Skip
backup    copy  file     removal
   |       |     |       |
   +-------+-----+-------+
              |
              v
Validate resulting configuration
              |
       +------+------+
       |             |
     Valid         Invalid
       |             |
       v             v
Reload if         Recovery
appropriate       fails
       |
       v
Explicitly report deployment failure
```

This is a best-effort configuration recovery
mechanism.

If the required backup or result information
is unavailable, complete restoration cannot
be guaranteed.

## 31. Runtime Configuration Parameters

The playbook supports the following variables.

| Variable | Default | Purpose |
|---|---|---|
| target_hosts | local | Select managed hosts |
| package_state | present | Desired package state |
| nginx_port | 8085 | Nginx listening port |
| nginx_server_name | localhost | Virtual server name |
| nginx_config | /etc/nginx/conf.d/ansible-demo.conf | Configuration destination |
| custom_package | nginx | Fallback package name |
| custom_manager | auto | Fallback package manager |

The custom_package and custom_manager
defaults are defined through Jinja2
default filters rather than the vars
section.

### Override Nginx Port

```bash
ansible-playbook deploy-nginx.yml \
  -e "nginx_port=8086"
```

### Override Server Name

```bash
ansible-playbook deploy-nginx.yml \
  -e "nginx_server_name=demo.local"
```

Changing server_name does not automatically
create a DNS record.

### Override Multiple Variables

```bash
ansible-playbook deploy-nginx.yml \
  -e "target_hosts=all nginx_port=8086 nginx_server_name=demo.local"
```

### JSON Extra Variables

```bash
ansible-playbook deploy-nginx.yml \
  -e '{"target_hosts":"local","nginx_port":8085}'
```

JSON input preserves the numeric type
of nginx_port.

The key=value form supplies values
as strings.

Both forms are suitable for the current
simple template substitution.

### Configuration Destination Warning

The nginx_config variable controls a
privileged filesystem destination.

Only trusted and appropriate paths
should be supplied.

The current playbook does not implement
strict input validation for this variable.

## 32. Execution Procedure

Navigate to the project directory:

```bash
cd ~/ansible-lab
```

### Step 1 — Verify Ansible Configuration

```bash
ansible --version
```

```bash
ansible-config dump --only-changed
```

### Step 2 — Verify Inventory

```bash
ansible-inventory --graph
```

### Step 3 — Verify Connectivity

```bash
ansible all -m ansible.builtin.ping
```

### Step 4 — Validate Playbook Syntax

```bash
ansible-playbook deploy-nginx.yml --syntax-check
```

### Step 5 — Verify Target Hosts

```bash
ansible-playbook deploy-nginx.yml \
  -e "target_hosts=all" \
  --list-hosts
```

### Step 6 — Deploy Locally

```bash
ansible-playbook deploy-nginx.yml
```

### Step 7 — Verify Local Deployment

```bash
sudo nginx -t
```

```bash
systemctl is-active nginx
```

```bash
systemctl is-enabled nginx
```

```bash
curl --fail http://127.0.0.1:8085/
```

### Step 8 — Deploy Remotely

```bash
ansible-playbook deploy-nginx.yml \
  -e "target_hosts=partner"
```

### Step 9 — Deploy to Both Hosts

```bash
ansible-playbook deploy-nginx.yml \
  -e "target_hosts=all"
```

These steps are the recommended verification
procedure for the advanced playbook.

They should not be interpreted as a record
that every test has already been completed.

## 33. Inspecting the Generated Configuration

On the local machine:

```bash
sudo cat /etc/nginx/conf.d/ansible-demo.conf
```

Expected default content:

```nginx
server {
    listen 8085;
    server_name localhost;

    location / {
        default_type text/plain;
        return 200 "Welcome to localhost";
    }
}
```

### Inspect Remote Configuration Through Ansible

```bash
ansible partner \
  -m ansible.builtin.command \
  -a "cat /etc/nginx/conf.d/ansible-demo.conf"
```

Expected response body in the configuration:

```nginx
return 200 "Welcome to partner";
```

### Inspect File Permissions

```bash
ls -l /etc/nginx/conf.d/ansible-demo.conf
```

Expected ownership and permissions:

```text
-rw-r--r-- root root
```

## 34. HTTP Verification

### Local Machine

```bash
curl -i http://127.0.0.1:8085/
```

Expected response:

```http
HTTP/1.1 200 OK
Content-Type: text/plain

Welcome to localhost
```

Additional HTTP headers may be present.

### Remote Machine

From the control node:

```bash
curl --fail http://PARTNER_IP:8085/
```

Expected response:

```text
Welcome to partner
```

Direct remote access requires network
connectivity and appropriate firewall
configuration.

### Verify Remotely Through Ansible

```bash
ansible partner \
  -m ansible.builtin.uri \
  -a "url=http://127.0.0.1:8085/ return_content=true status_code=200"
```

In this command, 127.0.0.1 refers to
the partner laptop because the module
executes on that managed host.

### Verify Both Machines

```bash
ansible all \
  -m ansible.builtin.uri \
  -a "url=http://127.0.0.1:8085/ return_content=true status_code=200"
```

Each managed host checks its own local
Nginx endpoint.

The uri module is used here for external
verification of the playbook.

It is not currently included as a task
inside deploy-nginx.yml.

## 35. Verify Listening Ports

On the local machine:

```bash
sudo ss -tlnp | grep nginx
```

The output should include the expected
Nginx listening ports.

Conceptual example:

```text
LISTEN 0 511 0.0.0.0:80
LISTEN 0 511 0.0.0.0:8085
```

Port 80 is used by the existing
EmployeeHub deployment.

Port 8085 is used by the Ansible
demonstration configuration.

Both ports can be served by the same
Nginx service.

```text
                 Nginx
                   |
          +--------+--------+
          |                 |
       Port 80           Port 8085
          |                 |
      EmployeeHub       Ansible Demo
```

The demonstration server listens on
available IPv4 interfaces by default.

The server_name localhost setting does
not restrict access to loopback.

To restrict the demonstration to local
connections, the listen directive would
need an explicit loopback address.

## 36. Idempotency Verification

Execute the same deployment twice using
identical variables.

First execution:

```bash
ansible-playbook deploy-nginx.yml
```

Second execution:

```bash
ansible-playbook deploy-nginx.yml
```

### Expected First Execution

If the configuration does not exist:

- Nginx is installed if required.
- Service is started and enabled if required.
- Configuration file is created.
- Reload handler is notified.
- Configuration is validated.
- Pending reload handler executes.

### Expected Repeated Execution

If the desired state already exists:

- Package installation requires no change.
- Service state requires no change.
- Template content requires no change.
- Configuration validation still executes.
- No new reload notification is generated.
- No new configuration backup is required.

Illustrative recap:

```text
localhost : ok=N changed=0 unreachable=0 failed=0
```

The exact task counts depend on execution
conditions.

Package cache refreshes or other necessary
operations may still report changes.

### Important Distinction

Idempotency does not mean that every
task is skipped after the first execution.

Ansible continues checking the desired
system state.

Only unnecessary state modifications
should be avoided.

## 37. Dynamic Configuration Change Test

Deploy using the default port:

```bash
ansible-playbook deploy-nginx.yml
```

Verify:

```bash
curl --fail http://127.0.0.1:8085/
```

Change the port:

```bash
ansible-playbook deploy-nginx.yml \
  -e "nginx_port=8086"
```

The rendered configuration should now
contain:

```nginx
listen 8086;
```

Verify:

```bash
curl --fail http://127.0.0.1:8086/
```

### Expected Behaviour

```text
Existing configuration uses 8085
               |
               v
New variable specifies 8086
               |
               v
Template content changes
               |
               v
Backup previous configuration
               |
               v
Deploy updated configuration
               |
               v
Validate configuration
               |
               v
Reload Nginx
               |
               v
Remove temporary backup
```

Restore the default configuration:

```bash
ansible-playbook deploy-nginx.yml
```

Verify port 8085 again.

Before testing a new port, ensure it
is available and does not conflict
with another application.

## 38. Rollback Testing

Rollback tests intentionally introduce
configuration failures.

These tests should preferably be performed
on an isolated virtual machine or dedicated
test host.

Our local Nginx service also serves
EmployeeHub, so intentionally introducing
invalid configuration on the shared
service carries operational risk.

### Test A — Existing Configuration Recovery

On an isolated test host:

1. Deploy a valid configuration.
2. Verify the HTTP endpoint.
3. Preserve an independent known-good copy.
4. Introduce an invalid Nginx directive
   into the source template.
5. Execute the playbook.
6. Confirm that configuration validation fails.
7. Inspect the rescue task results.
8. Verify that the previous configuration
   has been restored.
9. Validate Nginx again.
10. Verify the original HTTP endpoint.
11. Restore the valid source template.

Example invalid directive for testing:

```nginx
invalid_test_directive true;
```

Expected deployment outcome:

```text
Deployment failed.
Rollback attempted.
```

The deployment should report failure even
if the previous configuration is restored.

### Test B — First Deployment Recovery

On an isolated test host where the
demonstration configuration does not exist:

1. Prepare an invalid source template.
2. Execute the playbook.
3. Confirm that validation fails.
4. Verify that the newly created invalid
   configuration is removed.
5. Validate the remaining Nginx configuration.
6. Restore the valid source template.

### Test C — Backup Retention

After a failed replacement deployment,
inspect the configuration directory.

```bash
sudo ls -la /etc/nginx/conf.d/
```

A backup should remain available if one
was created during the failed deployment.

### Test Status

These are planned verification scenarios.

Successful rollback execution has not
yet been established for every failure
path in the final playbook.

## 39. Troubleshooting

### SSH Connection Failure

Verify the remote IP address:

```bash
ssh fayiz@PARTNER_IP
```

Verify Ansible connectivity:

```bash
ansible partner -m ansible.builtin.ping
```

Check:

- Network connectivity.
- Current partner IP address.
- SSH service availability.
- SSH username.
- SSH key configuration.

### Incorrect Sudo Password

Check the encrypted host variable file:

```bash
ansible-vault view host_vars/partner.yml
```

This displays decrypted sensitive content.

Use it only in a private terminal session.

Verify that the appropriate sudo password
is stored for the corresponding host.

### Vault Decryption Failure

Check whether the configured Vault password
file is correct.

```bash
ansible-config dump --only-changed
```

Verify password file permissions:

```bash
ls -l ~/.config/ansible/vault-pass
```

Expected permission mode:

```text
-rw-------
```

Do not confuse the Vault encryption password
with the host sudo password.

### Template File Not Found

Verify the source:

```bash
ls -l templates/nginx.conf.j2
```

Check the src argument in deploy-nginx.yml.

### Invalid Nginx Configuration

```bash
sudo nginx -t
```

Inspect the generated configuration:

```bash
sudo cat /etc/nginx/conf.d/ansible-demo.conf
```

Check for invalid directives, incorrect
variable values and missing semicolons.

### Port Already in Use

```bash
sudo ss -tlnp
```

Inspect whether another application is
using the requested port.

A successful nginx -t does not guarantee
that a subsequent reload can bind every
newly requested listening socket.

### Service Failure

```bash
systemctl status nginx --no-pager
```

```bash
sudo journalctl -u nginx -n 50 --no-pager
```

Inspect Nginx error logs:

```bash
sudo tail -n 50 /var/log/nginx/error.log
```

### Configuration Changed but HTTP Response Is Unchanged

Check:

- Whether the handler was notified.
- Whether the handler executed.
- Whether the reload succeeded.
- Whether the requested port is correct.
- Whether Nginx selected the expected
  virtual server.
- Whether the running service is using
  the intended configuration.

### Backup File Not Found

A missing backup does not necessarily
indicate an error.

A backup may not be created when:

- The destination did not previously exist.
- The destination contents were unchanged.
- Only file metadata changed.
- The template task failed before returning
  backup information.

Do not attempt restoration using an
undefined backup path.

## 40. Known Limitations

### 40.1 Cross-Platform Compatibility

The playbook implements separate package
management paths for Debian, Red Hat
and other operating system families.

However, the current configuration
destination and service name are based
on our Nginx environment.

Other systems may require additional
platform-specific variables.

### 40.2 Handler Failure Recovery

The playbook uses:

```yaml
ansible.builtin.meta: flush_handlers
```

inside the deployment block.

A handler failure should not be assumed
to trigger the associated rescue section
in the same way as an ordinary failed task.

Therefore, complete recovery from every
possible reload failure is not guaranteed.

An alternative design is to replace
the handler-based reload with an explicit
reload task inside the deployment block.

```yaml
- name: Reload Nginx after validation
  ansible.builtin.service:
    name: nginx
    state: reloaded
  when:
    - nginx_template is defined
    - nginx_template.changed | default(false)
```

This would make reload an ordinary task
that participates in normal block and
rescue handling.

It is an alternative design rather than
an additional reload operation.

### 40.3 Validation Occurs After File Deployment

The generated configuration is installed
before nginx -t executes.

An invalid configuration can temporarily
exist on disk.

A separate service restart or reload
during this interval could encounter
the invalid configuration.

A more advanced implementation could
stage and validate a complete candidate
configuration before replacing live files.

### 40.4 No Automated HTTP Health Check

The current playbook validates Nginx
configuration and requests service reload.

It does not automatically verify the
resulting HTTP endpoint.

Configuration validity does not guarantee
that the application responds correctly.

A future improvement could use the
ansible.builtin.uri module.

### 40.5 Limited Rollback Scope

The rollback mechanism focuses on the
demonstration configuration file.

It does not automatically reverse:

- Package installation.
- Package upgrades.
- Service enablement.
- All filesystem metadata changes.
- Changes made by other automation processes.

The deployment is not a fully transactional
system.

### 40.6 Shared Nginx Service

EmployeeHub and the demonstration use
different ports and configuration files.

However, they share the same Nginx service.

A service-level failure can affect both.

### 40.7 Package Removal

The absent state can remove the Nginx
package used by other applications.

It is not an application-specific
uninstallation mechanism.

### 40.8 Input Validation

The current implementation does not
strictly validate runtime inputs such as:

- Allowed package states.
- Nginx port range.
- Port availability.
- Server name format.
- Configuration destination.

These checks can be introduced using
assert and other validation tasks.

### 40.9 Concurrent Deployment

The playbook does not implement locking
to prevent simultaneous configuration
deployments.

Concurrent executions could interfere
with configuration validation, backups
and service reload operations.

### 40.10 Backup Availability

The template module does not guarantee
a backup for every type of reported change.

If a deployment fails without returning
the required backup information, complete
configuration restoration may not be possible.

## 41. Security Considerations

- Use passwordless SSH with appropriately
  protected private keys.
- Keep SSH host key verification enabled.
- Encrypt host-specific sudo credentials.
- Protect the Vault password file with
  permission mode 0600.
- Keep the Vault password file outside
  version-controlled project directories.
- Do not commit decrypted credential files.
- Use privilege escalation only where required.
- Avoid exposing sensitive variables through
  debug output.
- Protect generated files containing secrets.
- Validate configuration before applying it.
- Restrict network access to demonstration
  endpoints when required.
- Use trusted values for privileged paths
  and runtime configuration parameters.

The current playbook uses play-level
become: true for simplicity.

A more restrictive implementation could
apply privilege escalation only to
tasks requiring elevated permissions.

## 42. Current Implementation Status

| Feature | Status |
|---|---|
| Local Ansible connection | Verified |
| Remote passwordless SSH | Verified |
| Host-specific sudo credentials | Verified |
| Ansible Vault integration | Verified |
| Basic Nginx deployment on both hosts | Verified |
| Project-level ansible.cfg | Configured |
| Dynamic host selection | Implemented |
| Debian package management | Implemented |
| Red Hat package management | Implemented, testing pending |
| Generic package fallback | Implemented, testing pending |
| Dynamic package state | Implemented |
| Jinja2 variable substitution | Implemented |
| Dynamic Nginx configuration | Implemented |
| Handler-based reload | Implemented |
| Configuration validation | Implemented |
| Automatic configuration backup | Implemented |
| Nested deployment blocks | Implemented |
| Existing configuration rollback | Implemented, verification pending |
| First deployment rollback | Implemented, verification pending |
| Backup retention on failure | Implemented, verification pending |
| Complete reload failure recovery | Known limitation |
| Automated HTTP health check | Future improvement |
| Jinja2 conditions and loops | Upcoming practical exercise |
| Ansible roles | Upcoming practical exercise |
| Ansible tags | Upcoming practical exercise |

The implementation status distinguishes
written automation logic from behaviour
that has been independently verified.

The final advanced playbook requires
complete runtime and failure-path testing.

## 43. Future Improvements

The next development stages include:

### Advanced Jinja2 Templates

- Conditional access logging.
- Multiple server names.
- Dynamic response headers.
- Repeated configuration sections.
- Additional template filters.

### Ansible Roles

Convert the standalone playbook into
a reusable Nginx role.

Planned structure:

```text
roles/
└── nginx/
    ├── defaults/
    │   └── main.yml
    ├── tasks/
    │   └── main.yml
    ├── handlers/
    │   └── main.yml
    └── templates/
        └── nginx.conf.j2
```

### Ansible Tags

Introduce selective task execution for
appropriate automation operations.

Examples:

```text
install
configure
verify
```

Dependent deployment, validation and
rollback operations must remain coordinated.

### Systemd Automation

Generate and deploy systemd service
definitions using Ansible templates.

Manage daemon reload, service startup
and service enablement.

### Cron and Backup Automation

Deploy database backup scripts and
configure scheduled execution using
Ansible.

### Full Three-Tier Application Deployment

Automate the existing EmployeeHub
application infrastructure.

Planned components:

```text
EmployeeHub Automation
│
├── Application dependencies
├── PostgreSQL
├── Database users and permissions
├── FastAPI backend
├── React frontend
├── Environment configuration
├── Systemd backend service
├── Nginx reverse proxy
├── Database backup automation
└── Application health verification
```

These improvements have not yet been
implemented as part of this Nginx lab.

## 44. Concepts Applied

| Concept | Practical Application |
|---|---|
| Inventory | Define local and remote machines |
| SSH | Connect to remote managed hosts |
| Ansible Vault | Protect host sudo credentials |
| ansible.cfg | Configure project defaults |
| become | Perform privileged operations |
| Facts | Detect operating system |
| Variables | Control deployment parameters |
| Extra variables | Supply runtime overrides |
| when | Select appropriate execution paths |
| apt | Manage Debian packages |
| dnf | Manage Red Hat packages |
| package | Generic package management |
| service | Manage Nginx service |
| stat | Inspect existing configuration |
| register | Store execution results |
| Jinja2 | Generate dynamic configuration |
| template | Deploy rendered configuration |
| backup | Preserve previous contents |
| notify | Request handler execution |
| handlers | Reload Nginx on changes |
| changed_when | Accurate validation change reporting |
| meta | Flush pending handlers |
| block | Group deployment operations |
| rescue | Attempt configuration recovery |
| copy | Restore previous configuration |
| file | Remove invalid files and temporary backups |
| fail | Report unsuccessful deployment |
| default | Supply fallback values |
| is defined | Check result availability |
| Idempotency | Avoid unnecessary state changes |

## 45. Final Summary

This lab demonstrates the progression from
basic package installation to adaptive
configuration management.

The implementation combines:

```text
Infrastructure connectivity
            +
Secure credential management
            +
Dynamic host selection
            +
Operating system detection
            +
Package and service management
            +
Jinja2 configuration generation
            +
Change-triggered service reload
            +
Configuration validation
            +
Best-effort failure recovery
```

The resulting playbook provides a foundation
for reusable infrastructure automation.

The next stage is to improve template
flexibility, organize automation into
roles and apply these concepts to the
complete EmployeeHub three-tier application.