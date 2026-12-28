# Ansible Roles

## 1. Introduction

Ansible roles provide a standardized way to organize,
reuse and maintain automation code.

Instead of placing all variables, tasks, templates and
handlers inside a single playbook, roles separate these
components into dedicated directories.

Roles are particularly useful when:

- Automating multiple applications.
- Managing large infrastructure environments.
- Reusing automation across different projects.
- Separating infrastructure responsibilities.
- Maintaining automation as a team.
- Supporting environment-specific configurations.

## 2. Playbooks Without Roles

A traditional playbook may contain everything
inside a single YAML file.

```yaml
---
- name: Configure Nginx
  hosts: all
  become: true

  vars:
    nginx_port: 8085

  tasks:
    - name: Install Nginx
      ansible.builtin.apt:
        name: nginx
        state: present

    - name: Start Nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

This approach is suitable for small automation tasks.

However, as automation grows, a single playbook
becomes increasingly difficult to maintain.

For example, a complete application deployment may
require:

- Database installation.
- Database configuration.
- Backend deployment.
- Frontend deployment.
- Reverse proxy configuration.
- Systemd services.
- Backup automation.
- Monitoring.

Placing all these responsibilities inside one
playbook creates unnecessary complexity.

## 3. Playbooks With Roles

A role-based application deployment could look like:

```yaml
---
- name: Deploy EmployeeHub
  hosts: all
  become: true

  roles:
    - postgresql
    - backend
    - frontend
    - nginx
    - backup
    - monitoring
```

Each role manages its own responsibility.

```text
deploy.yml
    |
    +-- postgresql
    |
    +-- backend
    |
    +-- frontend
    |
    +-- nginx
    |
    +-- backup
    |
    +-- monitoring
```

The main playbook determines which roles execute.

The roles contain the implementation details.

This is an illustrative architecture for our future
EmployeeHub deployment.

## 4. Creating an Ansible Role

Ansible provides the ansible-galaxy command to
initialize a standard role structure.

```bash
cd ~/ansible-lab

mkdir -p roles

ansible-galaxy role init roles/nginx
```

If the role already exists, initialization is not
required again.

Inspect the generated structure:

```bash
tree roles/nginx
```

Standard generated structure:

```text
roles/nginx/
├── defaults/
│   └── main.yml
├── files/
├── handlers/
│   └── main.yml
├── meta/
│   └── main.yml
├── tasks/
│   └── main.yml
├── templates/
├── tests/
│   ├── inventory
│   └── test.yml
├── vars/
│   └── main.yml
└── README.md
```

These directories follow Ansible's predefined
role conventions.

Not every directory must be used.

## 5. Understanding Role Directories

| Directory | Purpose |
|---|---|
| tasks/ | Contains automation tasks |
| defaults/ | Contains low-precedence default variables |
| vars/ | Contains higher-precedence role variables |
| handlers/ | Contains role handlers |
| templates/ | Contains Jinja2 templates |
| files/ | Contains static files |
| meta/ | Contains role metadata and dependencies |
| tests/ | Contains role testing resources |
| README.md | Contains role documentation |

### tasks/

Contains the actual automation operations.

Examples:

- Installing packages.
- Creating users.
- Managing services.
- Deploying configuration files.
- Executing commands.

The main.yml file acts as the default task entry point.

### defaults/

Contains default configuration values that users
of the role can easily override.

Example:

```yaml
nginx_port: 8085
```

### vars/

Contains variables with higher precedence than
role defaults.

Example:

```yaml
nginx_internal_config_directory: /etc/nginx
```

Variables defined here are harder to override
through ordinary inventory variables.

They are not immutable.

Extra variables can still override them.

### handlers/

Contains tasks that execute when notified.

Example:

```yaml
---
- name: Reload Nginx
  ansible.builtin.service:
    name: nginx
    state: reloaded
```

### templates/

Contains files that require Jinja2 rendering.

Example:

```text
templates/nginx.conf.j2
```

### files/

Contains static files that do not require
template rendering.

Example:

```text
files/index.html
```

### meta/

Contains role metadata and dependencies.

Example:

```yaml
---
dependencies:
  - role: common
```

Ansible can execute role dependencies before
the dependent role.

### tests/

Contains resources for testing the role.

The generated test files are starting points.

Their presence does not mean the role is
automatically tested.

### README.md

Documents the role's purpose, variables,
requirements and usage.

## 6. Role Naming Conventions

The role name is user-defined.

Examples:

```text
nginx
postgresql
backend
frontend
backup
monitoring
```

The standard internal directory names are
predefined Ansible conventions.

Examples:

```text
tasks/
defaults/
vars/
handlers/
templates/
files/
meta/
```

Additional task filenames are user-defined.

Examples:

```text
install.yml
service.yml
configure.yml
rollback.yml
```

Ansible does not automatically execute every YAML
file inside the tasks directory.

Additional files must be explicitly imported
or included.

## 7. Refactoring Our Existing Nginx Playbook

Our existing Nginx automation supports:

- Dynamic target hosts.
- Multiple operating system families.
- Configurable package state.
- Package manager selection.
- Service management.
- Jinja2 configuration generation.
- Configuration validation.
- Configuration backups.
- Failure recovery.
- Conditional service reload.
- Backup cleanup.

We separated these responsibilities into
individual task files.

Final project structure:

```text
ansible-lab/
├── ansible.cfg
├── inventory.ini
├── host_vars/
│   ├── localhost.yml
│   └── partner.yml
├── deploy-nginx.yml
├── deploy-nginx-role.yml
└── roles/
    └── nginx/
        ├── defaults/
        │   └── main.yml
        ├── vars/
        │   └── main.yml
        ├── tasks/
        │   ├── main.yml
        │   ├── install.yml
        │   ├── service.yml
        │   ├── configure.yml
        │   └── rollback.yml
        ├── templates/
        │   └── nginx.conf.j2
        ├── handlers/
        │   └── main.yml
        ├── files/
        ├── meta/
        │   └── main.yml
        ├── tests/
        └── README.md
```

The original deploy-nginx.yml can be retained
for reference.

The new deploy-nginx-role.yml invokes the
role-based implementation.

## 8. Variable Precedence

Variable precedence determines which value Ansible
uses when the same variable is defined in
multiple locations.

For example:

Role default:

```yaml
nginx_port: 8085
```

Host variable:

```yaml
nginx_port: 9090
```

Extra variable:

```bash
ansible-playbook deploy-nginx-role.yml \
  -e "nginx_port=8086"
```

Ansible uses 8086 because extra variables have
higher precedence.

### Simplified Variable Precedence

From lowest to highest:

```text
Role defaults
      |
      v
Inventory group variables
      |
      v
Inventory host variables
      |
      v
Playbook variables
      |
      v
Role variables
      |
      v
Extra variables (-e)
```

This is a simplified precedence hierarchy covering
the variable sources used in our current project.

Ansible has additional variable precedence levels,
including task variables, registered variables,
role parameters and included variables.

## 9. Role Defaults

File:

```text
roles/nginx/defaults/main.yml
```

Create or edit:

```bash
vim roles/nginx/defaults/main.yml
```

Contents:

```yaml
---
package_state: present

nginx_port: 8085

nginx_config: /etc/nginx/conf.d/ansible-demo.conf

nginx_server_names:
  - localhost
  - demo.local

nginx_enable_access_log: true

nginx_headers:
  - name: X-Application
    value: Ansible-Demo

  - name: X-Environment
    value: Development

nginx_package_name: nginx
nginx_service_name: nginx

custom_manager: auto
```

### Variable Responsibilities

| Variable | Purpose |
|---|---|
| package_state | Desired package state |
| nginx_port | Nginx listening port |
| nginx_config | Generated configuration destination |
| nginx_server_names | Supported virtual server names |
| nginx_enable_access_log | Controls access logging |
| nginx_headers | Dynamic HTTP response headers |
| nginx_package_name | Package name used during installation |
| nginx_service_name | Service name used during service management |
| custom_manager | Package manager selection for fallback systems |

All these variables are user-defined.

### Why Use Defaults?

These values may differ between:

- Managed hosts.
- Development environments.
- Production environments.
- Operating system distributions.
- Application deployments.

Role defaults allow users to customize the
role without modifying its implementation.

## 10. Configurable Package and Service Names

Previously, we directly specified the package name:

```yaml
ansible.builtin.apt:
  name: nginx
  state: present
```

We replaced the hardcoded value with a variable:

```yaml
ansible.builtin.apt:
  name: "{{ nginx_package_name }}"
  state: "{{ package_state }}"
```

The default value is:

```yaml
nginx_package_name: nginx
```

Similarly, service management uses:

```yaml
ansible.builtin.service:
  name: "{{ nginx_service_name }}"
  state: started
```

The default service name is:

```yaml
nginx_service_name: nginx
```

Package names and service names are not necessarily
identical across applications and distributions.

Keeping them separate provides flexibility.

### Important Limitation

Changing these variables does not convert the
entire Nginx role into a generic application role.

The package and service management tasks are
parameterized.

However, the configuration template, validation
command and configuration paths remain specific
to Nginx.

For example:

```yaml
ansible.builtin.command: nginx -t
```

A PostgreSQL deployment would require its own
configuration and validation logic.

## 11. Understanding custom_manager

Our role defaults contain:

```yaml
custom_manager: auto
```

This is a user-defined variable.

It is passed to the package module:

```yaml
ansible.builtin.package:
  name: "{{ nginx_package_name }}"
  use: "{{ custom_manager }}"
  state: "{{ package_state }}"
```

The use argument is a predefined argument
of the package module.

The auto value allows Ansible to automatically
select the appropriate package manager.

Conceptually:

```text
custom_manager: auto
         |
         v
ansible.builtin.package
         |
         v
Detect appropriate package manager
         |
         v
Execute package operation
```

We can also explicitly select a supported
package manager when required.

Example:

```yaml
custom_manager: apt
```

However, the selected package manager must be
available and appropriate for the managed host.

In our implementation, custom_manager is only
used by the fallback installation task.

Debian systems explicitly use apt.

Red Hat systems explicitly use dnf.

The auto behavior is already the default behavior
of the package module.

Defining custom_manager explicitly makes that
behavior configurable.

## 12. Role Variables

File:

```text
roles/nginx/vars/main.yml
```

Contents:

```yaml
---
```

We intentionally leave this file empty.

All current configuration values are placed
inside defaults/main.yml because we want
them to be easily overridden.

There is no requirement to populate every
role directory.

### defaults vs vars

| Feature | defaults/main.yml | vars/main.yml |
|---|---|---|
| Precedence | Low | Higher |
| Inventory overrides | Supported | Normally overridden by role vars |
| Extra variable overrides | Supported | Supported |
| Typical purpose | Configurable settings | Internal role variables |

Role variables should not be treated as
immutable constants.

## 13. Installation Task File

File:

```text
roles/nginx/tasks/install.yml
```

Create:

```bash
vim roles/nginx/tasks/install.yml
```

Contents:

```yaml
---
- name: Manage Nginx on Debian systems
  ansible.builtin.apt:
    name: "{{ nginx_package_name }}"
    state: "{{ package_state }}"
    update_cache: true
    cache_valid_time: 3600
  when: ansible_facts['os_family'] == "Debian"

- name: Manage Nginx on Red Hat systems
  ansible.builtin.dnf:
    name: "{{ nginx_package_name }}"
    state: "{{ package_state }}"
    update_cache: true
  when: ansible_facts['os_family'] == "RedHat"

- name: Manage Nginx on other systems
  ansible.builtin.package:
    name: "{{ nginx_package_name }}"
    use: "{{ custom_manager }}"
    state: "{{ package_state }}"
  when: ansible_facts['os_family'] not in ["Debian", "RedHat"]
```

This file is responsible only for package
management.

### Execution Logic

```text
Identify operating system family
             |
             v
      Debian family?
       /          \
     Yes           No
      |             |
     apt       Red Hat family?
                /          \
              Yes           No
               |             |
              dnf      package module
```

The appropriate task executes based on
the managed host's operating system family.

The other tasks are skipped.

### Package Cache Management

```yaml
update_cache: true
cache_valid_time: 3600
```

For the apt module, cache_valid_time allows
reuse of sufficiently recent package metadata.

The value is expressed in seconds.

3600 seconds equals one hour.

### Compatibility Limitation

The fallback package module does not guarantee
that every operating system is supported.

The package must exist in the target system's
repositories, and the selected package manager
must support the requested operation.

## 14. Service Management Task File

File:

```text
roles/nginx/tasks/service.yml
```

Create:

```bash
vim roles/nginx/tasks/service.yml
```

Contents:

```yaml
---
- name: Ensure Nginx is running and enabled
  ansible.builtin.service:
    name: "{{ nginx_service_name }}"
    state: started
    enabled: true
```

Responsibilities:

- Ensure the service is running.
- Ensure automatic startup at boot.

The service module is idempotent for the
started state.

If the service is already running, an
unnecessary restart is not performed.

## 15. Configuration Task File

File:

```text
roles/nginx/tasks/configure.yml
```

Create:

```bash
vim roles/nginx/tasks/configure.yml
```

Contents:

```yaml
---
- name: Check existing configuration
  ansible.builtin.stat:
    path: "{{ nginx_config }}"
  register: existing_config

- name: Deploy and validate Nginx configuration
  block:
    - name: Generate Nginx configuration
      ansible.builtin.template:
        src: nginx.conf.j2
        dest: "{{ nginx_config }}"
        owner: root
        group: root
        mode: '0644'
        backup: true
      register: nginx_template

    - name: Validate Nginx configuration
      ansible.builtin.command: nginx -t
      changed_when: false

    - name: Reload Nginx
      ansible.builtin.service:
        name: "{{ nginx_service_name }}"
        state: reloaded
      when: nginx_template.changed

  rescue:
    - name: Execute rollback
      ansible.builtin.import_tasks: rollback.yml

- name: Remove backup after successful deployment
  ansible.builtin.file:
    path: "{{ nginx_template.backup_file }}"
    state: absent
  when:
    - nginx_template is defined
    - nginx_template.backup_file is defined
```

### Configuration Workflow

1. Inspect the existing configuration file.
2. Render the Jinja2 template.
3. Create a backup when replacing existing content.
4. Deploy the generated configuration.
5. Validate the complete Nginx configuration.
6. Reload Nginx if the template task changed
   the destination.
7. Execute rollback if a task inside the block fails.
8. Remove the backup after successful deployment.

## 16. Understanding Role Template Resolution

Previously, the template task used:

```yaml
src: templates/nginx.conf.j2
```

Inside the role, we use:

```yaml
src: nginx.conf.j2
```

Ansible automatically searches the role's
templates directory.

```text
roles/nginx/
    |
    +-- tasks/configure.yml
    |
    +-- templates/nginx.conf.j2
```

Similarly, the copy module can locate static
source files inside the role's files directory.

Example:

```yaml
- name: Deploy static HTML
  ansible.builtin.copy:
    src: index.html
    dest: /var/www/html/index.html
```

The corresponding role file would be:

```text
roles/nginx/files/index.html
```

These conventions simplify source file
references inside roles.

## 17. Rollback Task File

File:

```text
roles/nginx/tasks/rollback.yml
```

Create:

```bash
vim roles/nginx/tasks/rollback.yml
```

Contents:

```yaml
---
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
    name: "{{ nginx_service_name }}"
    state: reloaded
  when:
    - nginx_template is defined
    - nginx_template.changed | default(false)

- name: Report deployment failure
  ansible.builtin.fail:
    msg: >-
      Nginx deployment failed.
      Rollback attempted.
      Check Nginx configuration and service status.
```

### Rollback Responsibilities

If an existing configuration was replaced:

- Restore the previous configuration from its backup.
- Restore its recorded ownership and permissions.
- Validate the restored configuration.
- Reload Nginx when required.

If the configuration did not previously exist:

- Remove the newly created invalid configuration.
- Validate the remaining Nginx configuration.
- Reload Nginx when required.

Finally, report the deployment as failed.

### Why remote_src Is Required

The backup file is created on the managed host.

```yaml
remote_src: true
```

This instructs the copy module to use a source
file already located on the managed host.

Without remote_src, Ansible would normally
search for the source on the control node.

### Why Report Failure After Rollback?

A successful rollback does not mean that the
requested deployment succeeded.

Without an explicit failure, a successfully
rescued block may allow playbook execution
to continue.

The fail module ensures that the unsuccessful
deployment is reported as a failure.

### Backup Preservation

The backup cleanup task is outside the
deployment block.

Because the rescue logic explicitly fails,
normal execution on that host stops before
backup cleanup.

The backup is therefore retained when
deployment fails, if one was created.

## 18. Explicit Reload Instead of Handlers

Our earlier implementation used:

```yaml
notify: Reload Nginx
```

With a corresponding handler:

```yaml
handlers:
  - name: Reload Nginx
    ansible.builtin.service:
      name: nginx
      state: reloaded
```

Handlers normally execute at predefined
handler execution points.

Multiple notifications to the same handler
are normally consolidated.

This is useful when several independent tasks
modify a service's configuration.

However, our current deployment has a tightly
controlled execution sequence:

```text
Generate configuration
         |
         v
Validate configuration
         |
         v
Reload service
         |
         v
Clean up backup
```

We want the reload operation to execute
directly inside the protected block.

Therefore, we use:

```yaml
- name: Reload Nginx
  ansible.builtin.service:
    name: "{{ nginx_service_name }}"
    state: reloaded
  when: nginx_template.changed
```

Advantages in our implementation:

- Predictable execution order.
- Immediate reload after validation.
- Reload task failures can trigger rescue.
- Backup cleanup occurs after the reload.
- No pending handler notifications.

This is a design decision for our specific
deployment workflow.

Handlers remain useful in other automation
scenarios.

The handlers directory is retained but is
not used by this implementation.

## 19. Main Role Task File

File:

```text
roles/nginx/tasks/main.yml
```

Create:

```bash
vim roles/nginx/tasks/main.yml
```

Contents:

```yaml
---
- name: Manage Nginx package
  ansible.builtin.import_tasks: install.yml

- name: Manage Nginx configuration and service
  when: package_state != "absent"
  block:
    - name: Manage service
      ansible.builtin.import_tasks: service.yml

    - name: Manage configuration
      ansible.builtin.import_tasks: configure.yml
```

This file acts as the task entry point
of the role.

It determines:

- Which task files are loaded.
- Their execution order.
- Conditions applied to groups of tasks.

### import_tasks

```yaml
ansible.builtin.import_tasks: install.yml
```

Statically imports tasks from another YAML file.

Ansible processes static imports while
parsing the playbook.

The imported tasks execute in their
specified position.

### Block-Level Condition

```yaml
when: package_state != "absent"
```

This condition applies to tasks inside
the block.

When package_state is present:

```text
install.yml   -> Execute applicable tasks
service.yml   -> Execute
configure.yml -> Execute
```

When package_state is absent:

```text
install.yml   -> Remove package
service.yml   -> Skip
configure.yml -> Skip
```

Package removal does not automatically
remove every custom configuration file.

Complete application cleanup would require
additional removal tasks.

## 20. Task File vs Playbook

An independent playbook contains a play.

Example:

```yaml
---
- name: Configure Nginx
  hosts: all
  become: true

  tasks:
    - name: Install Nginx
      ansible.builtin.apt:
        name: nginx
        state: present
```

A role task file contains a list of tasks.

Example:

```yaml
---
- name: Install Nginx
  ansible.builtin.apt:
    name: nginx
    state: present
```

The role task file does not need its own:

- hosts
- tasks wrapper
- gather_facts
- play-level become setting

These settings are inherited from the
play invoking the role.

Individual tasks can still define supported
task-level execution settings.

A task file is not an independent playbook
and cannot normally be executed directly
using ansible-playbook.

## 21. Role Template

Copy the existing advanced Jinja2 template:

```bash
cp templates/nginx.conf.j2 roles/nginx/templates/
```

File:

```text
roles/nginx/templates/nginx.conf.j2
```

Contents:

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

The template uses variables defined in
the role defaults.

These variables can be overridden through
higher-precedence variable sources.

The template remains responsible only for
generating configuration content.

## 22. Main Playbook

File:

```text
deploy-nginx-role.yml
```

Create:

```bash
vim deploy-nginx-role.yml
```

Contents:

```yaml
---
- name: Deploy and configure Nginx
  hosts: "{{ target_hosts | default('local') }}"
  become: true
  gather_facts: true

  roles:
    - nginx
```

The roles keyword is a predefined Ansible
playbook keyword.

The nginx value is the user-defined role name.

Ansible locates the role using its configured
role search paths.

Our role is located in the roles directory
adjacent to the playbook.

The playbook automatically loads the role's
standard components.

## 23. Complete Execution Architecture

```text
deploy-nginx-role.yml
          |
          v
Load nginx role
          |
          +-- defaults/main.yml
          |
          +-- vars/main.yml
          |
          v
tasks/main.yml
          |
          v
tasks/install.yml
          |
          v
Is package_state absent?
       /          \
     Yes           No
      |             |
     End            v
             tasks/service.yml
                    |
                    v
             tasks/configure.yml
                    |
                    v
             Inspect existing file
                    |
                    v
             Render Jinja2 template
                    |
                    v
             Deploy configuration
                    |
                    v
             Validate configuration
                    |
                    v
             Reload if changed
                    |
               Successful?
               /         \
             Yes          No
              |            |
       Backup cleanup   rollback.yml
              |            |
           Success       Restore or
                         remove config
                              |
                         Validate
                              |
                         Reload if
                         required
                              |
                         Report failure
```

A failure inside the protected deployment
block can trigger rollback.

Failures before entering that block or
during backup cleanup are not handled
by its rescue section.

## 24. Role Execution

### Syntax Validation

```bash
ansible-playbook deploy-nginx-role.yml \
  --syntax-check
```

Checks playbook syntax and statically
imported task files.

### List Tasks

```bash
ansible-playbook deploy-nginx-role.yml \
  --list-tasks
```

Displays the tasks that Ansible can
determine before execution.

### Execute Locally

```bash
ansible-playbook deploy-nginx-role.yml
```

The default target group is local.

### Execute on Both Machines

```bash
ansible-playbook deploy-nginx-role.yml \
  -e "target_hosts=all"
```

### Execute on Remote Machine

```bash
ansible-playbook deploy-nginx-role.yml \
  -e "target_hosts=remote"
```

### Execute Using Vault Password File

If the Vault password file is not already
configured in ansible.cfg:

```bash
ansible-playbook deploy-nginx-role.yml \
  --vault-password-file ~/.config/ansible/vault-pass
```

The existing encrypted host-specific
credentials can be reused.

## 25. Override Role Defaults

### Override Port

```bash
ansible-playbook deploy-nginx-role.yml \
  -e "nginx_port=8086"
```

### Disable Access Logging

```bash
ansible-playbook deploy-nginx-role.yml \
  -e "nginx_enable_access_log=false"
```

### Override Multiple Variables

```bash
ansible-playbook deploy-nginx-role.yml \
  -e '{"nginx_port":8086,"nginx_enable_access_log":false}'
```

### Override Server Names

```bash
ansible-playbook deploy-nginx-role.yml \
  -e '{"nginx_server_names":["localhost","app.local"]}'
```

The role implementation remains unchanged.

Only the input configuration changes.

## 26. Environment-Specific Configuration

Roles can be reused across environments
with different inventory variables.

Illustrative structure:

```text
ansible-project/
├── inventories/
│   ├── development/
│   │   ├── inventory.ini
│   │   └── group_vars/
│   │       └── all.yml
│   └── production/
│       ├── inventory.ini
│       └── group_vars/
│           └── all.yml
├── roles/
│   └── nginx/
└── deploy.yml
```

Development variables:

```yaml
nginx_port: 8085

nginx_server_names:
  - dev.example.com

nginx_enable_access_log: true
```

Production variables:

```yaml
nginx_port: 80

nginx_server_names:
  - app.example.com

nginx_enable_access_log: true
```

Execute against development:

```bash
ansible-playbook \
  -i inventories/development/inventory.ini \
  deploy.yml
```

Execute against production:

```bash
ansible-playbook \
  -i inventories/production/inventory.ini \
  deploy.yml
```

The same role can consume different
environment-specific variables.

This is an illustrative architecture.

Our current lab continues to use its
existing inventory structure.

## 27. Deployment Verification

Check service status:

```bash
systemctl is-active nginx
```

Check automatic startup:

```bash
systemctl is-enabled nginx
```

Validate configuration:

```bash
sudo nginx -t
```

Inspect generated configuration:

```bash
sudo cat /etc/nginx/conf.d/ansible-demo.conf
```

Verify listening port:

```bash
sudo ss -tlnp | grep nginx
```

Verify HTTP response:

```bash
curl -i http://127.0.0.1:8085/
```

Expected response includes:

```http
HTTP/1.1 200 OK
Content-Type: text/plain
X-Application: Ansible-Demo
X-Environment: Development

Welcome to localhost
```

If the port was overridden, use the
corresponding port during verification.

## 28. Idempotency Verification

Execute the same playbook twice without
changing any variables.

```bash
ansible-playbook deploy-nginx-role.yml
```

```bash
ansible-playbook deploy-nginx-role.yml
```

When the desired state is already satisfied:

- Package installation should not repeat.
- Service startup should not repeat.
- Configuration content should remain unchanged.
- Service reload should be skipped.
- Backup cleanup should be skipped when no
  backup was created.

Expected result under stable conditions:

```text
changed=0
failed=0
```

Package cache updates or external system
changes may affect the changed count.

Idempotency must be verified through
actual execution.

## 29. Role Design Principles

### Separation of Responsibilities

Each task file should have a clear purpose.

```text
install.yml   -> Package management
service.yml   -> Service management
configure.yml -> Configuration deployment
rollback.yml  -> Failure recovery
main.yml      -> Task orchestration
```

### Configurability

Place customizable settings in role defaults.

Avoid unnecessary hardcoded values.

### Reusability

Avoid embedding machine-specific IP addresses,
credentials and environment-specific settings
inside the role.

### Idempotency

Use desired-state modules whenever possible.

Avoid unnecessary service restarts and reloads.

### Failure Handling

Validate configuration before applying it
to the running service.

Keep recovery operations together with
the corresponding deployment workflow.

### Security

- Store sensitive variables using Ansible Vault.
- Avoid plaintext credentials.
- Apply appropriate file ownership and permissions.
- Use privilege escalation only where required.
- Use trusted configuration inputs.

### Maintainability

Use descriptive task names and meaningful
variable names.

Avoid splitting every individual task into
a separate file unnecessarily.

Task separation should reflect responsibilities,
not arbitrary file size limits.

## 30. Current Implementation Limitations

The current role is a structured learning
implementation, not a complete production-grade
Nginx deployment system.

Known limitations:

- Package installation is outside the
  configuration rollback mechanism.

- Service startup occurs before deployment
  of the new configuration.

- Existing invalid Nginx configuration may
  prevent initial service startup.

- Rollback depends on available backup files.

- Metadata-only changes may not generate
  a configuration backup.

- Rollback operations can themselves fail.

- Unreachable hosts and invalid task definitions
  are not reliably recoverable through rescue.

- Configuration rollback does not restore
  the entire machine to its previous state.

- Package removal does not guarantee complete
  removal of custom configuration files.

- The role assumes trusted template inputs.

- Cross-distribution compatibility requires
  independent verification.

- Comprehensive check-mode support has not
  been implemented.

- Concurrent deployments are not coordinated.

The rollback mechanism is best-effort recovery,
not a fully transactional deployment.

## 31. Implementation Status

| Feature | Status |
|---|---|
| Standard role structure | Prepared |
| Role defaults | Implemented in role code |
| Variable precedence | Covered |
| Package management separation | Implemented in role code |
| Service management separation | Implemented in role code |
| Configuration deployment | Implemented in role code |
| Rollback task separation | Implemented in role code |
| Jinja2 template integration | Implemented in role code |
| Explicit service reload | Implemented in role code |
| Main playbook integration | Implemented in role code |
| Environment-specific architecture | Covered conceptually |
| Runtime verification | Pending confirmation |
| Failure recovery testing | Pending confirmation |

## 32. Learning Outcomes

- Understanding the purpose of Ansible roles.
- Creating roles using ansible-galaxy.
- Understanding standard role directories.
- Differentiating role defaults and role variables.
- Understanding variable precedence.
- Parameterizing package and service names.
- Understanding automatic package manager selection.
- Separating automation responsibilities.
- Importing additional task files.
- Understanding role task entry points.
- Understanding role template resolution.
- Reusing configuration and rollback logic.
- Invoking roles from a main playbook.
- Overriding role defaults.
- Designing reusable infrastructure automation.
- Understanding role implementation limitations.

The next stage covers static and dynamic task
imports, selective execution using tags and
advanced role execution behavior.