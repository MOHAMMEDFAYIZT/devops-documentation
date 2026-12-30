# Ansible Templates and Handlers

## 1. Introduction

Ansible templates allow configuration files to be
generated dynamically using variables.

Handlers allow operations such as service reloads
and restarts to execute in response to changes.

Together, they allow Ansible to:

- Generate host-specific configuration files.
- Reuse configuration structures across environments.
- Detect configuration changes.
- Avoid unnecessary service restarts.
- Validate configuration before service reloads.
- Manage configuration deployment efficiently.

Our practical implementation uses these mechanisms
to automate Nginx configuration.

## 2. Understanding Templates

Consider two machines running Nginx.

Machine 1 requires:

```nginx
server {
    listen 8085;
    server_name localhost;
}
```

Machine 2 requires:

```nginx
server {
    listen 8086;
    server_name partner;
}
```

Both configuration files have the same structure.

Only certain values are different.

Instead of maintaining separate configuration files,
we can maintain a single reusable template.

```nginx
server {
    listen {{ nginx_port }};
    server_name {{ nginx_server_name }};
}
```

Ansible replaces the variable expressions with
the appropriate values during template rendering.

This is known as templating.

## 3. Jinja2 Template Engine

Jinja2 is a templating engine used by Ansible
to generate dynamic content.

It allows a text file to contain:

- Static content.
- Variable expressions.
- Conditional statements.
- Loops.
- Filters.
- Comments.

Jinja2 is not specific to Ansible.

It is also used in Python applications and
other software systems.

Ansible integrates Jinja2 with its variable
management and automation mechanisms.

### Jinja2 Syntax

| Syntax | Purpose |
|---|---|
| `{{ expression }}` | Evaluate and output an expression |
| `{% statement %}` | Execute template control logic |
| `{# comment #}` | Template comment |

Example:

```jinja2
{{ nginx_port }}
```

Outputs the value of nginx_port.

Example:

```jinja2
{% if enable_logging %}
...
{% endif %}
```

Conditionally generates content.

Example:

```jinja2
{% for server in servers %}
...
{% endfor %}
```

Generates repeated content.

Example:

```jinja2
{# This is a template comment #}
```

The comment is not included in the rendered output.

Our current practical implementation primarily
uses variable expressions.

Conditions and loops are introduced here for
reference and will be explored practically next.

## 4. Template Files

Jinja2 template files commonly use the .j2 extension.

Examples:

```text
nginx.conf.j2
employeehub.service.j2
app.env.j2
backup.sh.j2
```

The .j2 extension is a naming convention.

It helps identify files containing Jinja2 syntax.

The extension itself does not perform rendering.

Ansible renders the file when it is processed
through the template module.

### Template Directory

Our project uses the following structure:

```text
ansible-lab/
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

The templates directory keeps configuration
templates separate from playbook logic.

For standalone playbooks, templates is a
conventional organization pattern.

Inside Ansible roles, templates is a predefined
directory used for template lookup.

## 5. Variable Substitution

Variable substitution is the process of replacing
template expressions with actual values.

### Define Variables

```yaml
vars:
  nginx_port: 8085
  nginx_server_name: localhost
```

### Template

```jinja2
server {
    listen {{ nginx_port }};
    server_name {{ nginx_server_name }};
}
```

### Rendered Output

```nginx
server {
    listen 8085;
    server_name localhost;
}
```

The rendered file no longer contains the
Jinja2 variable expressions.

Nginx receives a normal configuration file.

### Execution Flow

```text
Playbook variables
        |
        v
Jinja2 template
        |
        v
Ansible template rendering
        |
        v
Generated configuration file
        |
        v
Deploy to managed host
        |
        v
Application reads configuration
```

Nginx does not interpret Jinja2 syntax.

Ansible resolves the template expressions
before deploying the generated configuration.

## 6. Template Module

The ansible.builtin.template module renders
Jinja2 templates and deploys the resulting files
to managed hosts.

### General Syntax

```yaml
- name: Generate configuration
  ansible.builtin.template:
    src: source.conf.j2
    dest: /etc/application/config.conf
    owner: root
    group: root
    mode: '0644'
```

### Module Arguments

| Argument | Purpose |
|---|---|
| src | Source template on the control node |
| dest | Destination file on the managed host |
| owner | Destination file owner |
| group | Destination file group |
| mode | Destination file permissions |
| backup | Preserve previous destination contents |
| validate | Validate generated candidate before installation |
| force | Control replacement of existing destination content |

The argument names are defined by the module.

The paths, ownership values and permission
modes are supplied by the user.

### Where Rendering Happens

Template rendering normally occurs on the
Ansible control node.

The generated content is transferred to the
managed host.

```text
Control Node
│
├── deploy-nginx.yml
├── Variables
└── templates/nginx.conf.j2
           |
           v
     Render template
           |
           | Transfer generated content
           v
Managed Node
│
└── /etc/nginx/conf.d/ansible-demo.conf
```

The managed machine does not need to process
the Jinja2 template itself.

### Rendering for Multiple Hosts

When a play targets multiple hosts, Ansible
renders the template using the variables
applicable to each host.

```text
                 nginx.conf.j2
                       |
           +-----------+-----------+
           |                       |
    localhost variables      partner variables
           |                       |
           v                       v
    Rendered configuration   Rendered configuration
           |                       |
           v                       v
       localhost                 partner
```

The source template remains the same.

The generated configuration can be different
for each managed host.

## 7. Practical Implementation — Nginx Template

### Objective

Generate an Nginx server configuration dynamically
without replacing the existing EmployeeHub site
configuration.

Our demonstration uses port 8085 rather than
the existing application port 80.

### Create Template Directory

```bash
cd ~/ansible-lab
mkdir -p templates
```

### Create Template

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

### Understanding the Template

#### listen

```jinja2
listen {{ nginx_port }};
```

Defines the port on which this Nginx server
configuration listens.

Variable:

```yaml
nginx_port: 8085
```

Rendered configuration:

```nginx
listen 8085;
```

#### server_name

```jinja2
server_name {{ nginx_server_name }};
```

Defines the server name used by Nginx when
selecting a virtual server.

Variable:

```yaml
nginx_server_name: localhost
```

Rendered configuration:

```nginx
server_name localhost;
```

The server_name directive does not configure DNS
or restrict network access to the local machine.

It is used for virtual server selection.

#### location

```nginx
location / {
    ...
}
```

Defines how requests matching the root URI
prefix should be handled.

#### default_type

```nginx
default_type text/plain;
```

Sets the default response content type to
plain text for this location.

#### return

```jinja2
return 200 "Welcome to {{ inventory_hostname }}";
```

Returns an HTTP response directly from Nginx.

- 200 represents a successful HTTP response.
- The string represents the response body.
- inventory_hostname identifies the current
  inventory host.

No backend application is required for this
demonstration response.

## 8. Using Ansible Special Variables in Templates

The inventory_hostname variable is automatically
provided by Ansible.

It represents the current host identifier
defined in the inventory.

Our inventory:

```ini
[local]
localhost ansible_connection=local

[remote]
partner ansible_host=PARTNER_IP ansible_user=fayiz
```

Template expression:

```jinja2
{{ inventory_hostname }}
```

For the local machine:

```text
localhost
```

For the remote machine:

```text
partner
```

### Local Rendered Configuration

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

### Remote Rendered Configuration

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

Both configurations use the same port and server
name by default.

The response body differs because inventory_hostname
is specific to each inventory host.

### Using System Facts

Templates can also access gathered system facts.

Example:

```jinja2
# Generated for {{ inventory_hostname }}
# Operating system: {{ ansible_facts['distribution'] }}
```

Possible rendered output:

```nginx
# Generated for localhost
# Operating system: Ubuntu
```

Facts must be available before rendering templates
that depend on them.

## 9. Deploying the Nginx Template

Variables:

```yaml
vars:
  nginx_port: 8085
  nginx_server_name: localhost
  nginx_config: /etc/nginx/conf.d/ansible-demo.conf
```

Template task:

```yaml
- name: Generate Nginx configuration
  ansible.builtin.template:
    src: templates/nginx.conf.j2
    dest: "{{ nginx_config }}"
    owner: root
    group: root
    mode: '0644'
```

### Source and Destination

```text
Source:
~/ansible-lab/templates/nginx.conf.j2

Destination:
/etc/nginx/conf.d/ansible-demo.conf
```

The source exists on the control node.

The destination exists on the managed host
after successful deployment.

### Why conf.d Is Used

A typical Nginx installation includes additional
configuration files through directives in its
main configuration.

For example:

```nginx
include /etc/nginx/conf.d/*.conf;
```

This allows separate configuration files to
be maintained without replacing nginx.conf.

Our demonstration creates:

```text
/etc/nginx/conf.d/ansible-demo.conf
```

The existing EmployeeHub configuration remains
separate.

However, both configurations still belong to
the same Nginx service.

An invalid demonstration configuration can
therefore affect validation or restarting of
the entire Nginx instance.

### Permission Configuration

```yaml
owner: root
group: root
mode: '0644'
```

Expected permissions:

```text
-rw-r--r-- root root ansible-demo.conf
```

The file owner can read and modify the file.

Group members and other users can read it.

No special permission bits are enabled.

## 10. Template Module vs Copy Module

Both modules can deploy files to managed hosts.

However, they serve different purposes.

### Copy Module

```yaml
- name: Copy configuration
  ansible.builtin.copy:
    src: files/nginx.conf
    dest: /etc/nginx/conf.d/demo.conf
```

The source file's contents are copied without
Jinja2 template rendering.

### Template Module

```yaml
- name: Generate configuration
  ansible.builtin.template:
    src: templates/nginx.conf.j2
    dest: /etc/nginx/conf.d/demo.conf
```

Ansible evaluates Jinja2 expressions and deploys
the generated content.

### Comparison

| Feature | copy | template |
|---|---|---|
| Transfer static files | Yes | Yes, for text templates |
| Render Jinja2 source files | No | Yes |
| Generate host-specific content | Not through source-file rendering | Yes |
| Set file ownership | Yes | Yes |
| Set permissions | Yes | Yes |
| Create backups | Yes | Yes |
| Validate candidate content | Yes | Yes |

### When to Use copy

Use copy for files whose contents should remain
unchanged during deployment.

Examples:

- Static shell scripts.
- Certificates.
- Static configuration files.
- Application assets.

### When to Use template

Use template for files whose contents depend
on deployment variables.

Examples:

- Nginx configuration.
- Systemd service definitions.
- Application environment files.
- Database configuration.
- Environment-specific shell scripts.

## 11. Template Idempotency

The template module compares the generated
configuration with the existing destination.

### First Deployment

```text
Destination does not exist
          |
          v
Render template
          |
          v
Create destination file
          |
          v
Task reports changed
```

### Repeated Deployment

```text
Destination already exists
          |
          v
Render template
          |
          v
Compare generated content and attributes
          |
          v
Everything matches
          |
          v
Task reports ok
```

### Configuration Change

Suppose the original variable is:

```yaml
nginx_port: 8085
```

The destination contains:

```nginx
listen 8085;
```

Now execute the playbook with:

```bash
ansible-playbook deploy-nginx.yml \
  -e "nginx_port=8086"
```

The newly rendered configuration contains:

```nginx
listen 8086;
```

The generated content differs from the existing
destination.

Ansible replaces the configuration and reports
changed.

### Important Consideration

Changes to file ownership, group or permissions
can also cause the template task to report changed,
even when the file contents remain identical.

Avoid including constantly changing values
in templates unless they are genuinely required.

For example, embedding the current deployment
timestamp can cause the generated file to change
on every execution.

This can result in unnecessary service reloads.

## 12. Understanding the Need for Handlers

Consider the following playbook tasks:

```yaml
tasks:
  - name: Generate Nginx configuration
    ansible.builtin.template:
      src: templates/nginx.conf.j2
      dest: /etc/nginx/conf.d/ansible-demo.conf

  - name: Reload Nginx
    ansible.builtin.service:
      name: nginx
      state: reloaded
```

The reload task executes whenever the playbook
reaches it.

Even when the configuration remains unchanged,
Nginx is instructed to reload.

### Problem

```text
First execution
    Configuration changed
    Nginx reloaded

Second execution
    Configuration unchanged
    Nginx reloaded again

Third execution
    Configuration unchanged
    Nginx reloaded again
```

These reloads are unnecessary.

A better implementation should reload Nginx
only when a relevant configuration change occurs.

Ansible provides handlers for this purpose.

## 13. Ansible Handlers

A handler is a task that normally executes only
when notified by another task that reports changed.

Handlers are commonly used for:

- Reloading services.
- Restarting services.
- Reloading systemd unit definitions.
- Applying configuration changes.
- Refreshing application state.

### General Syntax

```yaml
tasks:
  - name: Configure application
    module_name:
      argument: value
    notify: Apply configuration

handlers:
  - name: Apply configuration
    module_name:
      argument: value
```

### Nginx Example

```yaml
tasks:
  - name: Generate Nginx configuration
    ansible.builtin.template:
      src: templates/nginx.conf.j2
      dest: /etc/nginx/conf.d/ansible-demo.conf
      owner: root
      group: root
      mode: '0644'
    notify: Reload Nginx

handlers:
  - name: Reload Nginx
    ansible.builtin.service:
      name: nginx
      state: reloaded
```

### Fixed Keywords vs User-Defined Names

| Component | Type |
|---|---|
| handlers | Predefined Ansible keyword |
| notify | Predefined Ansible keyword |
| name | Predefined Ansible keyword |
| Reload Nginx | User-defined handler name |
| ansible.builtin.service | Ansible module |
| state | Service module argument |
| reloaded | Supported service state |

The notification name must identify the
appropriate handler name or listen topic.

## 14. Understanding notify

The notify keyword associates a task with
one or more handlers.

```yaml
notify: Reload Nginx
```

This does not immediately execute the handler.

It requests handler execution if the task
reports changed.

### Execution When Configuration Changes

```text
Template task executes
          |
          v
Configuration differs
          |
          v
Task reports changed
          |
          v
notify: Reload Nginx
          |
          v
Handler is queued
          |
          v
Handler execution point reached
          |
          v
Nginx is reloaded
```

### Execution When Configuration Is Unchanged

```text
Template task executes
          |
          v
Configuration matches
          |
          v
Task reports ok
          |
          v
No new notification
          |
          v
No reload required by this task
```

### Important Distinction

The handler is triggered by Ansible's reported
task change status.

It does not independently monitor configuration
files or detect external filesystem changes.

For example, manually modifying an Nginx
configuration outside Ansible does not directly
notify an Ansible handler.

Ansible handlers are not background monitoring
services.

## 15. Handler Execution Timing

Handlers normally execute at predefined points
during a play.

These include the completion of:

- pre_tasks.
- roles and normal tasks.
- post_tasks.

In a simple playbook containing only tasks
and handlers, notified handlers normally run
after the normal task section completes.

### Example

```yaml
tasks:
  - name: Generate configuration
    ansible.builtin.template:
      src: nginx.conf.j2
      dest: /etc/nginx/conf.d/demo.conf
    notify: Reload Nginx

  - name: Display deployment message
    ansible.builtin.debug:
      msg: Configuration generated

handlers:
  - name: Reload Nginx
    ansible.builtin.service:
      name: nginx
      state: reloaded
```

Execution order when the template changes:

```text
TASK [Generate configuration]
changed

TASK [Display deployment message]
ok

RUNNING HANDLER [Reload Nginx]
changed
```

The handler does not execute immediately
after the template task.

It executes at the appropriate handler
execution point.

## 16. Handler Deduplication

Multiple tasks can notify the same handler.

Example:

```yaml
tasks:
  - name: Deploy application configuration
    ansible.builtin.template:
      src: app.conf.j2
      dest: /etc/nginx/conf.d/app.conf
    notify: Reload Nginx

  - name: Deploy additional configuration
    ansible.builtin.template:
      src: api.conf.j2
      dest: /etc/nginx/conf.d/api.conf
    notify: Reload Nginx

handlers:
  - name: Reload Nginx
    ansible.builtin.service:
      name: nginx
      state: reloaded
```

Suppose both templates change.

```text
Deploy app.conf
       |
       | Notify Reload Nginx
       |
       +----------------------+
                              |
Deploy api.conf               |
       |                      |
       | Notify Reload Nginx  |
       |                      |
       +----------------------+
                              |
                              v
                    Reload Nginx once
```

The same handler normally executes once per
host at a given handler execution point,
even when multiple tasks notify it.

This prevents repeated reloads after related
configuration changes.

If handlers are flushed and subsequently
notified again, they can execute again during
the same play.

## 17. Notifying Multiple Handlers

A task can notify multiple handlers.

```yaml
- name: Deploy application configuration
  ansible.builtin.template:
    src: app.conf.j2
    dest: /etc/myapp/app.conf
  notify:
    - Restart application
    - Report configuration update
```

Handlers:

```yaml
handlers:
  - name: Restart application
    ansible.builtin.service:
      name: myapp
      state: restarted

  - name: Report configuration update
    ansible.builtin.debug:
      msg: Application configuration updated
```

If the template task reports changed,
both handlers are notified.

### Handler Execution Order

Handlers normally execute in the order
in which they are defined, rather than
the order in which they are listed under notify.

This matters when one handler depends on
another handler completing first.

## 18. Handler Topics — listen

Handlers can also subscribe to notification
topics using the listen keyword.

Example:

```yaml
tasks:
  - name: Deploy application configuration
    ansible.builtin.template:
      src: app.conf.j2
      dest: /etc/myapp/app.conf
    notify: application configuration changed

handlers:
  - name: Restart application service
    ansible.builtin.service:
      name: myapp
      state: restarted
    listen: application configuration changed

  - name: Report application update
    ansible.builtin.debug:
      msg: Application configuration changed
    listen: application configuration changed
```

Both handlers listen to the same topic.

When the task reports changed, Ansible
notifies the topic and queues the associated
handlers.

### notify vs listen

| Keyword | Purpose |
|---|---|
| notify | Sends a notification |
| listen | Associates a handler with a notification topic |

Notification topics allow multiple handlers
to respond to a shared event without requiring
the task to know every handler's name.

Our current Nginx implementation uses direct
handler names rather than listen topics.

The listen mechanism is included here as
additional reference material.

## 19. Service Reload vs Restart

Handlers commonly reload or restart services.

### Reload

```yaml
ansible.builtin.service:
  name: nginx
  state: reloaded
```

Equivalent systemd operation:

```bash
sudo systemctl reload nginx
```

A reload requests the running service to
re-read its configuration.

For Nginx, a successful reload normally starts
new workers using the new configuration and
gracefully shuts down old workers.

### Restart

```yaml
ansible.builtin.service:
  name: nginx
  state: restarted
```

Equivalent systemd operation:

```bash
sudo systemctl restart nginx
```

A restart stops and starts the service.

This can interrupt existing connections
or temporarily reduce application availability.

### Comparison

| Feature | Reload | Restart |
|---|---|---|
| Re-read configuration | Yes, if supported | Yes, through startup |
| Stop and start entire service | Normally no | Yes |
| Potential interruption | Usually lower | Usually higher |
| Requires reload support | Yes | No reload support required |

The exact behaviour depends on the service
and its implementation.

### Why Our Nginx Handler Uses Reload

Our configuration changes do not normally
require a complete Nginx restart.

Therefore:

```yaml
handlers:
  - name: Reload Nginx
    ansible.builtin.service:
      name: nginx
      state: reloaded
```

This is preferable to restarting the entire
service for ordinary configuration changes.

## 20. Configuration Validation Before Reload

Generating a configuration file does not
guarantee that its contents are valid.

For example:

```nginx
server {
    listen 8085;
    invalid_directive true;
}
```

Nginx does not recognize invalid_directive.

Attempting to apply this configuration can
cause a reload or startup failure.

### Manual Validation

```bash
sudo nginx -t
```

Typical successful output:

```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

### Ansible Validation

```yaml
- name: Validate Nginx configuration
  ansible.builtin.command: nginx -t
  changed_when: false
```

The command module executes nginx -t on
the managed host.

If the command returns a non-zero exit code,
the task normally fails.

The changed_when directive ensures validation
does not report an unnecessary change.

### Combined Implementation

```yaml
tasks:
  - name: Generate Nginx configuration
    ansible.builtin.template:
      src: templates/nginx.conf.j2
      dest: /etc/nginx/conf.d/ansible-demo.conf
      owner: root
      group: root
      mode: '0644'
    notify: Reload Nginx

  - name: Validate Nginx configuration
    ansible.builtin.command: nginx -t
    changed_when: false

handlers:
  - name: Reload Nginx
    ansible.builtin.service:
      name: nginx
      state: reloaded
```

Intended execution flow:

```text
Generate configuration
          |
          v
Queue reload if changed
          |
          v
Validate complete configuration
          |
     +----+----+
     |         |
   Valid     Invalid
     |         |
     v         v
  Reload     Task fails
             Normal handler
             execution suppressed
```

Under default handler behaviour, a later task
failure prevents previously notified handlers
from running on that failed host.

However, the invalid configuration may still
remain on disk.

This is why our advanced implementation
also includes configuration rollback.

## 21. Template Validation Using validate

The template module supports the validate
argument.

This allows generated content to be checked
before replacing the destination file.

### General Syntax

```yaml
- name: Deploy validated configuration
  ansible.builtin.template:
    src: application.conf.j2
    dest: /etc/myapp/application.conf
    validate: '/usr/local/bin/validate-config %s'
```

The %s placeholder is replaced with the
temporary candidate file's path.

Execution flow:

```text
Render template
      |
      v
Create temporary candidate
      |
      v
Run validation command
      |
  +---+---+
  |       |
Valid   Invalid
  |       |
Install  Reject candidate
file     Keep existing file
```

The validation command is executed without
normal shell processing.

Shell pipelines and redirection cannot simply
be included in validate as if it were a shell
command.

A dedicated validation script can be used
when more complex validation is required.

### Why We Did Not Directly Use nginx -t -c

Our template generates a server configuration
fragment.

```nginx
server {
    listen 8085;
    ...
}
```

It is not a complete Nginx main configuration.

The following approach is therefore not
appropriate for this fragment by itself:

```yaml
validate: 'nginx -t -c %s'
```

The -c option expects a main configuration
file with the appropriate configuration contexts.

A server block normally belongs inside the
http context.

### Our Current Approach

```text
Deploy configuration fragment
          |
          v
Run nginx -t against complete configuration
          |
          v
Reload on success
          |
          v
Rollback on deployment failure
```

This validates the configuration in its
actual Nginx context.

The trade-off is that an invalid fragment
can temporarily exist on disk before recovery.

A more advanced implementation could stage
and validate a complete candidate configuration
before replacing live files.

## 22. Immediate Handler Execution — flush_handlers

Handlers normally wait until a predefined
handler execution point.

Sometimes the handler must execute before
subsequent tasks continue.

For example:

```text
Generate Nginx configuration
          |
          v
Reload Nginx
          |
          v
Test HTTP endpoint
```

If the handler has not executed before
the HTTP test, the running service may
still use the previous configuration.

Ansible provides:

```yaml
ansible.builtin.meta: flush_handlers
```

### Example

```yaml
tasks:
  - name: Generate Nginx configuration
    ansible.builtin.template:
      src: templates/nginx.conf.j2
      dest: /etc/nginx/conf.d/ansible-demo.conf
    notify: Reload Nginx

  - name: Validate Nginx configuration
    ansible.builtin.command: nginx -t
    changed_when: false

  - name: Execute notified handlers
    ansible.builtin.meta: flush_handlers

  - name: Verify Nginx HTTP response
    ansible.builtin.uri:
      url: http://127.0.0.1:8085/
      status_code: 200

handlers:
  - name: Reload Nginx
    ansible.builtin.service:
      name: nginx
      state: reloaded
```

### Execution Flow

```text
Template task
      |
      v
Notify reload handler if changed
      |
      v
Validate configuration
      |
      v
flush_handlers
      |
      v
Execute pending handlers
      |
      v
Continue subsequent tasks
      |
      v
Verify HTTP response
```

### What flush_handlers Does

It executes pending notified handlers at
that point in the play.

### What flush_handlers Does Not Do

It does not:

- Automatically notify every handler.
- Force an unchanged template to report changed.
- Guarantee that every handler succeeds.
- Automatically perform rollback.
- Execute only a specifically named handler.

If no handlers are pending, there is
normally no handler operation to perform.

The HTTP verification task above is an
additional reference example. It is not
part of our current final rollback playbook.

## 23. Understanding the meta Module

The meta module performs special operations
that affect Ansible's execution behaviour.

Unlike modules such as apt and file,
it primarily controls Ansible's execution
rather than configuring an application resource.

### Common Meta Actions

| Action | Purpose |
|---|---|
| flush_handlers | Execute pending notified handlers |
| end_play | End the current play without failing hosts |
| end_host | End the current play for the current host |
| reset_connection | Reset the persistent connection |
| clear_facts | Clear gathered facts and applicable fact cache |
| clear_host_errors | Clear failed host state for subsequent plays |
| refresh_inventory | Request inventory refresh |

Our practical implementation uses:

```yaml
- name: Execute notified handlers
  ansible.builtin.meta: flush_handlers
```

Other meta actions are included here as
reference material.

## 24. Why flush_handlers Is Used in Our Deployment

Our advanced Nginx playbook creates a backup
when replacing an existing configuration.

The backup should not be removed before
configuration deployment has completed.

Without explicit handler execution:

```text
Generate configuration
          |
          v
Validate configuration
          |
          v
Remove backup
          |
          v
End of tasks
          |
          v
Reload handler executes
```

This creates a problem.

The backup may be deleted before the
service reload is attempted.

### Revised Execution Order

```text
Generate configuration
          |
          v
Create backup when required
          |
          v
Notify reload handler
          |
          v
Validate configuration
          |
          v
flush_handlers
          |
          v
Execute pending reload
          |
          v
Remove backup after success
```

Relevant implementation:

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

- name: Validate Nginx configuration
  ansible.builtin.command: nginx -t
  changed_when: false

- name: Execute notified handlers
  ansible.builtin.meta: flush_handlers
```

Backup cleanup:

```yaml
- name: Remove backup after successful deployment
  ansible.builtin.file:
    path: "{{ nginx_template.backup_file }}"
    state: absent
  when:
    - nginx_template is defined
    - nginx_template.backup_file is defined
```

The intended order is validation, reload
and then backup cleanup.

## 25. Handler Failure Behaviour

Handlers have important failure-handling
considerations.

### Failure Before Handler Execution

Suppose a template task reports changed
and notifies a handler.

A subsequent validation task fails.

```text
Generate configuration
          |
          v
Notify reload handler
          |
          v
Validation fails
          |
          v
Host marked failed
```

By default, pending handlers are normally
not executed on a host that has failed.

This helps avoid applying an invalid
configuration.

However, it does not restore the previous
configuration automatically.

### Force Handlers

Ansible supports forcing notified handlers
to execute even when later tasks fail.

Play-level configuration:

```yaml
force_handlers: true
```

Command-line option:

```bash
ansible-playbook deploy-nginx.yml --force-handlers
```

Configuration file option:

```ini
[defaults]
force_handlers = True
```

This can be useful when a configuration
change has already occurred and the service
must apply it despite an unrelated later
task failure.

### Why We Do Not Force Handlers

In our Nginx deployment, validation may
fail because the generated configuration
is invalid.

Forcing a reload despite failed validation
would undermine the intended deployment
safety mechanism.

Therefore, our current implementation
does not enable force_handlers.

Forced handlers are also not guaranteed
to execute when a host becomes unreachable.

## 26. Handlers and Rollback Limitations

Our current implementation places
flush_handlers inside the deployment block.

```yaml
block:
  - name: Generate Nginx configuration
    ansible.builtin.template:
      src: templates/nginx.conf.j2
      dest: "{{ nginx_config }}"
      backup: true
    register: nginx_template
    notify: Reload Nginx

  - name: Validate Nginx configuration
    ansible.builtin.command: nginx -t
    changed_when: false

  - name: Execute notified handlers
    ansible.builtin.meta: flush_handlers

rescue:
  ...
```

The ellipsis represents the rollback tasks
documented in the advanced playbook.

### Important Limitation

A handler failure should not be assumed
to trigger the enclosing rescue section
in the same way as an ordinary failed task.

Therefore, this design does not guarantee
complete rollback for every possible
service reload failure.

Also, a notification is not automatically
cancelled simply because a configuration
file is restored.

Failure recovery and pending handler
behaviour must be considered together.

### Alternative — Explicit Reload Task

For stricter control over the deployment
and recovery sequence, reload can be
implemented as an ordinary task.

```yaml
- name: Reload Nginx after validation
  ansible.builtin.service:
    name: nginx
    state: reloaded
  when: nginx_template.changed | default(false)
```

Placed inside the deployment block:

```text
Deployment block
│
├── Generate configuration
├── Validate configuration
└── Reload Nginx if changed

Rescue
│
├── Restore previous configuration
├── Validate restored configuration
├── Reload restored configuration
└── Report deployment failure
```

A failed reload task can then participate
in normal block and rescue handling.

### Design Decision

Our learning implementation retains
handlers and flush_handlers because
they are important Ansible concepts.

The explicit reload approach is an
alternative when tighter rollback control
is required.

These approaches should not be combined
unnecessarily, as doing so could cause
duplicate reload operations.

Neither approach alone guarantees a
fully transactional deployment.

## 27. Registering Template Results

The register keyword stores the template
module's execution result.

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

The registered result can be used to
inspect whether the configuration changed
and whether a backup was created.

### Example — Configuration Changed

```yaml
nginx_template:
  changed: true
  dest: /etc/nginx/conf.d/ansible-demo.conf
  backup_file: /etc/nginx/conf.d/ansible-demo.conf.12345.2026-12-28@10:30:00~
```

### Example — Configuration Unchanged

```yaml
nginx_template:
  changed: false
  dest: /etc/nginx/conf.d/ansible-demo.conf
```

These are simplified illustrative results.

The exact fields depend on the module's
execution outcome.

### Access Change Status

```yaml
when: nginx_template.changed | default(false)
```

### Access Backup Path

```yaml
"{{ nginx_template.backup_file }}"
```

### Defensive Backup Check

```yaml
when:
  - nginx_template is defined
  - nginx_template.backup_file is defined
```

The backup_file field is not guaranteed
to exist for every execution.

## 28. Jinja2 Filters

Filters transform or process values
inside Jinja2 expressions.

### General Syntax

```jinja2
{{ variable | filter }}
```

The pipe character passes the value
to the specified filter.

### default Filter

```jinja2
{{ nginx_port | default(8085) }}
```

If nginx_port is undefined, 8085 is used.

This filter was already used in our
dynamic host selection and package
manager fallback.

### int Filter

```jinja2
{{ nginx_port | int }}
```

Converts a compatible value into an integer.

This is useful because key=value extra
variables are supplied as strings.

Example:

```yaml
when: nginx_port | int > 1024
```

### lower Filter

```jinja2
{{ environment | lower }}
```

Input:

```text
PRODUCTION
```

Output:

```text
production
```

### upper Filter

```jinja2
{{ environment | upper }}
```

Input:

```text
production
```

Output:

```text
PRODUCTION
```

### join Filter

Variable:

```yaml
nginx_server_names:
  - localhost
  - employeehub.local
  - app.example.com
```

Template:

```jinja2
server_name {{ nginx_server_names | join(' ') }};
```

Rendered output:

```nginx
server_name localhost employeehub.local app.example.com;
```

### length Filter

```jinja2
{{ nginx_server_names | length }}
```

Returns the number of elements.

For the previous list:

```text
3
```

### Combining Filters

```jinja2
{{ nginx_port | default(8085) | int }}
```

Execution order:

```text
Read nginx_port
      |
      v
Apply default if undefined
      |
      v
Convert result to integer
      |
      v
Return final value
```

### Common Filters

| Filter | Purpose |
|---|---|
| default | Provide fallback values |
| int | Convert to integer |
| bool | Convert recognized values to Boolean |
| lower | Convert text to lowercase |
| upper | Convert text to uppercase |
| join | Combine list elements into a string |
| length | Return number of elements or characters |
| trim | Remove surrounding whitespace |
| replace | Replace text |
| sort | Sort values |
| unique | Remove duplicate values |

Except for filters already used in our
playbooks, these examples are reference
material for the upcoming practical
Jinja2 exercise.

## 29. Jinja2 Conditions — Reference

Jinja2 conditions control which content
appears in the rendered file.

### General Syntax

```jinja2
{% if condition %}
    Content when condition is true
{% endif %}
```

Example variable:

```yaml
nginx_enable_access_log: true
```

Template:

```jinja2
server {
    listen {{ nginx_port }};
    server_name {{ nginx_server_name }};

    {% if nginx_enable_access_log | bool %}
    access_log /var/log/nginx/ansible-demo-access.log;
    {% else %}
    access_log off;
    {% endif %}

    location / {
        default_type text/plain;
        return 200 "Welcome to {{ inventory_hostname }}";
    }
}
```

When logging is enabled:

```nginx
access_log /var/log/nginx/ansible-demo-access.log;
```

When logging is disabled:

```nginx
access_log off;
```

Only the selected branch appears in
the rendered configuration.

### if, elif and else

```jinja2
{% if environment == 'production' %}
    Production configuration
{% elif environment == 'development' %}
    Development configuration
{% else %}
    Default configuration
{% endif %}
```

The conditional statements themselves
are not included in the generated file.

### Jinja2 if vs Ansible when

| Mechanism | Purpose |
|---|---|
| Jinja2 if | Control generated template content |
| Ansible when | Control whether an automation task executes |

Example:

```yaml
when: configure_nginx
```

Controls whether the template task runs.

Example:

```jinja2
{% if nginx_enable_access_log %}
...
{% endif %}
```

Controls which configuration lines are
generated when the template task runs.

These mechanisms operate at different levels.

## 30. Jinja2 Loops — Reference

Jinja2 loops generate repeated content
inside a template.

### General Syntax

```jinja2
{% for item in items %}
    {{ item }}
{% endfor %}
```

### Nginx Response Header Example

Variables:

```yaml
nginx_headers:
  - name: X-Application
    value: EmployeeHub

  - name: X-Environment
    value: Development
```

Template:

```jinja2
{% for header in nginx_headers %}
add_header {{ header.name }} "{{ header.value }}";
{% endfor %}
```

Rendered output:

```nginx
add_header X-Application "EmployeeHub";
add_header X-Environment "Development";
```

The header variable is user-defined.

It represents the current list element
during template rendering.

### Jinja2 Loop vs Ansible Loop

| Mechanism | Behaviour |
|---|---|
| Ansible loop | Executes a task repeatedly |
| Jinja2 for | Generates repeated content in a template |

Ansible loop:

```yaml
- name: Create directories
  ansible.builtin.file:
    path: "{{ item }}"
    state: directory
  loop:
    - /opt/app/logs
    - /opt/app/config
```

The file module executes twice.

Jinja2 loop:

```jinja2
{% for header in nginx_headers %}
add_header {{ header.name }} "{{ header.value }}";
{% endfor %}
```

The template module can execute once
and generate multiple configuration lines.

### Mental Model

```text
Ansible loop
     |
     v
Multiple module executions

Jinja2 loop
     |
     v
Multiple generated content sections
     |
     v
One rendered file
```

Jinja2 conditions and loops have not yet
been practically integrated into our
current Nginx template.

They will be covered in the next exercise.

## 31. Other Practical Template Use Cases

Templates are not limited to Nginx.

They are useful for generating many types
of infrastructure configuration.

### 31.1 Systemd Service Template

Example file:

```text
templates/employeehub.service.j2
```

Template:

```ini
[Unit]
Description=EmployeeHub FastAPI Backend
After=network.target postgresql.service

[Service]
Type=simple
User={{ application_user }}
Group={{ application_group }}

WorkingDirectory={{ backend_directory }}

Environment=PYTHONUNBUFFERED=1

ExecStart={{ backend_directory }}/venv/bin/uvicorn main:app --host 127.0.0.1 --port {{ backend_port }}

Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Variables:

```yaml
application_user: employeehub
application_group: employeehub
backend_directory: /opt/employeehub/backend
backend_port: 8000
```

The same service template can be reused
with different application directories,
users and ports.

After modifying a systemd unit definition,
systemd normally requires a daemon reload.

Example handler:

```yaml
handlers:
  - name: Reload systemd definitions
    ansible.builtin.systemd_service:
      daemon_reload: true
```

A daemon reload makes systemd re-read its
unit definitions.

It does not itself restart the application.

A separate service restart may be required
to apply changes to a running service.

### 31.2 Application Environment Template

Example file:

```text
templates/app.env.j2
```

Template:

```jinja2
DB_HOST={{ database_host }}
DB_PORT={{ database_port }}
DB_NAME={{ database_name }}
DB_USER={{ database_user }}
DB_PASSWORD={{ database_password }}
```

Deployment task:

```yaml
- name: Generate application environment
  ansible.builtin.template:
    src: templates/app.env.j2
    dest: /opt/employeehub/backend/.env
    owner: employeehub
    group: employeehub
    mode: '0600'
  no_log: true
  diff: false
```

Sensitive variables should be supplied
through Ansible Vault or another secure
credential mechanism.

The generated environment file contains
decrypted values and therefore requires
appropriate filesystem protection.

This simplified template assumes the
variable values are compatible with the
application's environment-file parser.

Values containing special characters may
require appropriate escaping or quoting.

### 31.3 Backup Script Template

Example file:

```text
templates/backup.sh.j2
```

Template:

```jinja2
#!/bin/bash

set -euo pipefail
umask 077

BACKUP_DIR="{{ backup_directory }}"
DATABASE="{{ database_name }}"

mkdir -p "$BACKUP_DIR"

pg_dump -Fc "$DATABASE" \
  -f "$BACKUP_DIR/${DATABASE}_$(date +%F_%H-%M-%S).dump"
```

Variables:

```yaml
backup_directory: /var/backups/employeehub
database_name: employee_db
```

The template allows the backup script
to be customized for different databases
and backup locations.

This is a simplified demonstration, not
a replacement for our existing backup
script with validation, atomic replacement
and retention management.

These Systemd, environment and backup
templates are reference examples for
the upcoming EmployeeHub automation lab.

## 32. Testing Templates and Handlers

### Syntax Check

```bash
ansible-playbook deploy-nginx.yml --syntax-check
```

This validates the playbook's syntax.

It does not guarantee that every Jinja2
expression can be rendered successfully.

### Check Mode and Diff

```bash
ansible-playbook deploy-nginx.yml --check --diff
```

This can display predicted configuration
changes for supported modules.

Example conceptual diff:

```diff
-    listen 8085;
+    listen 8086;
```

Check mode does not necessarily execute
validation commands or accurately simulate
every dependent task.

Avoid diff output when templates contain
sensitive information.

### Normal Deployment

```bash
ansible-playbook deploy-nginx.yml
```

### Override Template Variables

```bash
ansible-playbook deploy-nginx.yml \
  -e "nginx_port=8086 nginx_server_name=localhost"
```

### Inspect Generated Configuration

```bash
sudo cat /etc/nginx/conf.d/ansible-demo.conf
```

### Validate Nginx Configuration

```bash
sudo nginx -t
```

### Verify Service Status

```bash
systemctl status nginx --no-pager
```

### Verify Listening Port

```bash
sudo ss -tlnp | grep nginx
```

### Verify HTTP Response

For the default port:

```bash
curl --fail http://127.0.0.1:8085/
```

Expected response:

```text
Welcome to localhost
```

If the port was overridden to 8086:

```bash
curl --fail http://127.0.0.1:8086/
```

### Repeat Deployment

```bash
ansible-playbook deploy-nginx.yml
```

Use the same variables as the previous
deployment when testing idempotency.

Expected behaviour:

- Template reports ok if content and
  required attributes are unchanged.
- Configuration validation still executes.
- No new reload notification is generated
  by the unchanged template.
- No unnecessary configuration backup
  is created.

These are expected behaviours and must
be confirmed using actual execution results.

## 33. Troubleshooting Templates and Handlers

### Undefined Template Variable

Possible error:

```text
'nginx_port' is undefined
```

Check:

- Variable spelling.
- Variable scope.
- Variable file loading.
- Runtime extra variables.
- Whether a default value is appropriate.

Example:

```jinja2
{{ nginx_port | default(8085) }}
```

### Template File Not Found

Check the source path:

```yaml
src: templates/nginx.conf.j2
```

Verify the source file:

```bash
ls -l ~/ansible-lab/templates/nginx.conf.j2
```

Remember that src refers to a file
available to the control node.

### Handler Not Found

Example:

```yaml
notify: Reload Nginx
```

Verify the corresponding handler exists:

```yaml
handlers:
  - name: Reload Nginx
    ansible.builtin.service:
      name: nginx
      state: reloaded
```

Check spelling and capitalization.

### Handler Not Executing

Possible reasons:

- The notifying task reported ok.
- The notifying task was skipped.
- The notifying task failed.
- The handler execution point has not
  been reached.
- A later task failed on the host.
- The host became unreachable.

Inspect the notifying task's result.

A handler is not expected to execute
on every playbook run.

### Handler Executing Every Time

Possible reasons:

- The template content changes on every run.
- A timestamp is embedded in the template.
- File ownership or permissions keep changing.
- Another task modifies the generated file.
- changed_when incorrectly reports changes.

Inspect the differences:

```bash
ansible-playbook deploy-nginx.yml --check --diff
```

### Invalid Generated Configuration

Run:

```bash
sudo nginx -t
```

Inspect the generated file:

```bash
sudo cat /etc/nginx/conf.d/ansible-demo.conf
```

Check:

- Rendered variable values.
- Nginx directive syntax.
- Missing semicolons.
- Configuration context.
- Referenced files and directories.

### Configuration Updated but Service Uses Old Settings

Check whether the reload handler executed.

Inspect service logs:

```bash
sudo journalctl -u nginx -n 50 --no-pager
```

Validate the configuration:

```bash
sudo nginx -t
```

A successful template deployment does not
by itself prove that the running service
has applied the new configuration.

## 34. Current Implementation Status

| Feature | Status |
|---|---|
| Jinja2 variable substitution | Implemented |
| Template directory organization | Implemented |
| Nginx template generation | Implemented |
| Host-specific inventory hostname | Implemented |
| Dynamic Nginx port | Implemented |
| Dynamic server name | Implemented |
| Template ownership and permissions | Implemented |
| Template backup generation | Implemented |
| Registered template result | Implemented |
| Configuration validation | Implemented |
| Handler notification | Implemented |
| Nginx reload handler | Implemented |
| Explicit handler flushing | Implemented |
| Configuration rollback | Implemented, verification pending |
| Handler failure recovery | Known limitation |
| Jinja2 default filter | Used in existing playbooks |
| Additional Jinja2 filters | Reference examples |
| Jinja2 conditional content | Practical exercise pending |
| Jinja2 loops | Practical exercise pending |
| Handler listen topics | Reference example |
| Systemd service templates | Upcoming practical implementation |
| Application environment templates | Upcoming practical implementation |
| Backup script templates | Upcoming practical implementation |

Implemented functionality should not be
confused with fully verified execution
across every possible scenario.

## 35. Best Practices

- Keep configuration templates separate from
  playbook implementation.
- Use descriptive template variable names.
- Avoid hardcoding environment-specific values.
- Use host-specific and group-specific variables
  where appropriate.
- Use template for dynamic configuration files.
- Use copy for static source files.
- Avoid unnecessary dynamic timestamps.
- Quote permission modes.
- Protect generated files containing credentials.
- Validate configuration before applying it.
- Prefer service reload over restart when
  appropriate and supported.
- Notify handlers only for meaningful changes.
- Use flush_handlers when subsequent tasks
  depend on pending handler operations.
- Understand that flush_handlers can execute
  multiple pending handlers.
- Avoid forcing handlers after critical
  configuration validation failures.
- Preserve recovery backups after failures.
- Test configuration changes and rollback
  in isolated environments.
- Verify the actual running application
  after configuration deployment.

## 36. Summary

Templates and handlers allow Ansible to
generate configuration dynamically and
apply changes efficiently.

| Mechanism | Purpose |
|---|---|
| Jinja2 | Dynamic text generation |
| .j2 | Conventional template file extension |
| template | Render and deploy configuration |
| Variables | Supply dynamic values |
| Filters | Transform variable values |
| Jinja2 if | Conditionally generate content |
| Jinja2 for | Generate repeated content |
| notify | Request handler execution on change |
| handlers | Define change-triggered operations |
| listen | Subscribe handlers to notification topics |
| flush_handlers | Execute pending handlers immediately |
| backup | Preserve previous file contents |
| register | Store template execution results |
| validate | Validate candidate content before installation |

### Complete Mental Model

```text
Inventory and variables
          |
          v
Select managed host
          |
          v
Render Jinja2 template
          |
          v
Compare with existing configuration
          |
     +----+----+
     |         |
 Unchanged   Changed
     |         |
     |         v
     |    Deploy configuration
     |         |
     |         v
     |    Notify handler
     |         |
     +----+----+
          |
          v
Validate configuration
          |
     +----+----+
     |         |
   Valid     Invalid
     |         |
     v         v
Flush pending  Attempt
handlers       rollback
     |         |
     v         v
Finalize      Report
deployment    failure
```

The template module controls the generated
configuration file.

The notify mechanism connects reported
configuration changes to handlers.

The handler applies the configuration
to the running service.

Validation and rollback provide additional
deployment safety.

Together, these mechanisms form an important
foundation for reusable infrastructure
automation.