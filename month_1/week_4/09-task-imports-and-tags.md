# Ansible Task Imports, Dynamic Includes and Tags

## 1. Introduction

As Ansible automation grows, maintaining all tasks
inside a single YAML file becomes difficult.

Ansible provides mechanisms to:

- Separate tasks into multiple files.
- Reuse existing task files.
- Load tasks statically or dynamically.
- Selectively execute automation operations.
- Organize complex deployment workflows.

The primary mechanisms covered in this document are:

- import_tasks
- include_tasks
- tags

## 2. Task File Organization

Our existing Nginx role uses the following structure:

```text
roles/nginx/
├── defaults/
│   └── main.yml
├── tasks/
│   ├── main.yml
│   ├── install.yml
│   ├── service.yml
│   ├── configure.yml
│   └── rollback.yml
└── templates/
    └── nginx.conf.j2
```

Each task file manages a specific responsibility.

| File | Responsibility |
|---|---|
| main.yml | Task orchestration |
| install.yml | Package management |
| service.yml | Service management |
| configure.yml | Configuration deployment |
| rollback.yml | Failure recovery |

Ansible automatically loads tasks/main.yml when
the role is invoked.

Other task files must be explicitly imported
or included.

## 3. Static Task Imports

Ansible provides the import_tasks action to
statically import tasks from another YAML file.

### Syntax

```yaml
- name: Import installation tasks
  ansible.builtin.import_tasks: install.yml
```

The imported tasks are processed during playbook
parsing, before normal task execution begins.

### Example

File: tasks/main.yml

```yaml
---
- name: Install Nginx
  ansible.builtin.import_tasks: install.yml

- name: Manage Nginx service
  ansible.builtin.import_tasks: service.yml
```

File: tasks/install.yml

```yaml
---
- name: Ensure Nginx is installed
  ansible.builtin.apt:
    name: nginx
    state: present
```

File: tasks/service.yml

```yaml
---
- name: Ensure Nginx is running
  ansible.builtin.service:
    name: nginx
    state: started
    enabled: true
```

Conceptually, Ansible expands these imports into
a single sequence of tasks.

Equivalent execution structure:

```yaml
---
- name: Ensure Nginx is installed
  ansible.builtin.apt:
    name: nginx
    state: present

- name: Ensure Nginx is running
  ansible.builtin.service:
    name: nginx
    state: started
    enabled: true
```

The files remain physically separate, but their
tasks become part of the play's execution structure.

## 4. Static Import Execution Flow

```text
Read main playbook
        |
        v
Load role
        |
        v
Parse tasks/main.yml
        |
        +-- Import install.yml
        |
        +-- Import service.yml
        |
        +-- Import configure.yml
        |
        v
Begin task execution
        |
        v
Execute imported tasks in order
```

Static imports are useful when the automation
structure is known before execution.

## 5. Dynamic Task Includes

Ansible provides include_tasks to dynamically
load task files during execution.

### Syntax

```yaml
- name: Include installation tasks
  ansible.builtin.include_tasks: install.yml
```

Unlike import_tasks, the included file is
processed when execution reaches the include task.

### Execution Flow

```text
Read main playbook
        |
        v
Parse main task structure
        |
        v
Begin task execution
        |
        v
Reach include_tasks
        |
        v
Determine task file
        |
        v
Load task file
        |
        v
Execute included tasks
```

Dynamic includes are useful when the task file
depends on information available at runtime.

## 6. Dynamic Operating System Selection

Our existing Nginx installation logic uses
conditions to select the package manager.

An alternative architecture is to create
separate task files for each OS family.

```text
tasks/
├── main.yml
├── Debian.yml
├── RedHat.yml
└── generic.yml
```

### Debian.yml

```yaml
---
- name: Install Nginx using APT
  ansible.builtin.apt:
    name: "{{ nginx_package_name }}"
    state: "{{ package_state }}"
    update_cache: true
    cache_valid_time: 3600
```

### RedHat.yml

```yaml
---
- name: Install Nginx using DNF
  ansible.builtin.dnf:
    name: "{{ nginx_package_name }}"
    state: "{{ package_state }}"
    update_cache: true
```

### generic.yml

```yaml
---
- name: Manage Nginx using generic package module
  ansible.builtin.package:
    name: "{{ nginx_package_name }}"
    state: "{{ package_state }}"
    use: "{{ custom_manager }}"
```

### main.yml

```yaml
---
- name: Load supported OS-specific installation tasks
  ansible.builtin.include_tasks: "{{ ansible_facts['os_family'] }}.yml"
  when: ansible_facts['os_family'] in ["Debian", "RedHat"]

- name: Load fallback installation tasks
  ansible.builtin.include_tasks: generic.yml
  when: ansible_facts['os_family'] not in ["Debian", "RedHat"]
```

On Ubuntu:

```text
ansible_facts['os_family'] = Debian

include_tasks: Debian.yml
```

On Rocky Linux:

```text
ansible_facts['os_family'] = RedHat

include_tasks: RedHat.yml
```

The task filename is determined independently
for each managed host.

This is an alternative design.

Our existing Nginx role retains its original
install.yml implementation.

## 7. Conditional Static Imports

A when condition applied to import_tasks is
inherited by the imported tasks.

Example:

```yaml
- name: Configure Nginx
  ansible.builtin.import_tasks: configure.yml
  when: package_state != "absent"
```

Suppose configure.yml contains:

```yaml
---
- name: Generate configuration
  ansible.builtin.template:
    src: nginx.conf.j2
    dest: /etc/nginx/conf.d/ansible-demo.conf

- name: Validate configuration
  ansible.builtin.command: nginx -t
  changed_when: false
```

Conceptually, the condition is applied to
each imported task.

```yaml
---
- name: Generate configuration
  ansible.builtin.template:
    src: nginx.conf.j2
    dest: /etc/nginx/conf.d/ansible-demo.conf
  when: package_state != "absent"

- name: Validate configuration
  ansible.builtin.command: nginx -t
  changed_when: false
  when: package_state != "absent"
```

The condition is evaluated when each
imported task executes.

If a task modifies a variable used by the
condition, subsequent tasks may evaluate
the condition differently.

## 8. Conditional Dynamic Includes

A when condition applied to include_tasks
controls whether the file is included.

```yaml
- name: Include configuration tasks
  ansible.builtin.include_tasks: configure.yml
  when: package_state != "absent"
```

If the condition is true:

- The task file is loaded.
- Its tasks become available for execution.

If the condition is false:

- The task file is not included.
- Its tasks do not execute.

The include condition is not automatically
copied to every included task.

Included tasks may define their own conditions.

## 9. Important Conditional Behavior

Consider the following task file.

File: initialize.yml

```yaml
---
- name: Initialize variable
  ansible.builtin.set_fact:
    initialized: true

- name: Print initialization message
  ansible.builtin.debug:
    msg: Initialization completed
```

### Using import_tasks

```yaml
- name: Import initialization tasks
  ansible.builtin.import_tasks: initialize.yml
  when: initialized is not defined
```

Assuming initialized is initially undefined:

1. The first task executes.
2. initialized becomes true.
3. The second task evaluates the inherited condition.
4. initialized is now defined.
5. The second task is skipped.

### Using include_tasks

```yaml
- name: Include initialization tasks
  ansible.builtin.include_tasks: initialize.yml
  when: initialized is not defined
```

Assuming initialized is initially undefined:

1. The include condition evaluates to true.
2. initialize.yml is loaded.
3. The first task defines initialized.
4. The second task executes normally.

The include condition is not automatically
re-evaluated for every included task.

This demonstrates an important behavioral
difference between static imports and
dynamic includes.

## 10. Looping Over Task Files

Dynamic includes support loops.

Example:

```yaml
- name: Include application deployment tasks
  ansible.builtin.include_tasks: deploy-app.yml
  loop:
    - frontend
    - backend
  loop_control:
    loop_var: application_name
```

File: deploy-app.yml

```yaml
---
- name: Display application being deployed
  ansible.builtin.debug:
    msg: "Deploying {{ application_name }}"
```

Expected output:

```text
Deploying frontend
Deploying backend
```

The entire task file is included for
each loop iteration.

### loop_var

```yaml
loop_control:
  loop_var: application_name
```

The loop_var argument allows us to customize
the loop variable name.

Without this setting, Ansible normally uses item.

Custom loop variable names are useful when
included task files contain their own loops.

This helps avoid loop variable collisions.

### Static Import Limitation

The following approach is not supported:

```yaml
- name: Import deployment tasks repeatedly
  ansible.builtin.import_tasks: deploy-app.yml
  loop:
    - frontend
    - backend
```

Use include_tasks when the entire task file
must be executed repeatedly through a loop.

## 11. import_tasks vs include_tasks

| Feature | import_tasks | include_tasks |
|---|---|---|
| Loading behavior | Static | Dynamic |
| Processing time | Playbook parsing | Task execution |
| Runtime facts in filename | Not supported | Supported |
| Loop over task file | Not supported | Supported |
| when behavior | Inherited by imported tasks | Controls inclusion |
| Tag inheritance | Automatic | Not automatic |
| --list-tasks | Imported tasks visible | Include task visible |
| --list-tags | Imported tags visible | Dynamic child tags may not be visible |
| Syntax checking | Imported files processed | Dynamic files may not be checked |

Static imports can use variables in filenames
when those variables are available during
playbook parsing.

They cannot depend on values that are only
produced later during task execution.

## 12. Choosing Between Imports and Includes

Use import_tasks when:

- Task filenames are known beforehand.
- The automation structure is predictable.
- Static task inspection is useful.
- Conditions should apply to imported tasks.
- Automatic tag inheritance is required.

Use include_tasks when:

- Task filenames depend on runtime facts.
- Tasks must be dynamically selected.
- A task file must be included repeatedly.
- Inclusion depends on registered results.
- The condition should control the inclusion
  rather than every included task.

Neither mechanism is universally better.

The correct choice depends on the automation
requirements.

## 13. Design Decision in Our Nginx Role

Our role uses fixed task filenames:

```text
install.yml
service.yml
configure.yml
rollback.yml
```

Therefore, we retain import_tasks.

Example:

```yaml
- name: Manage Nginx package
  ansible.builtin.import_tasks: install.yml
```

Dynamic inclusion is unnecessary for the
current architecture.

The operating system selection remains inside
install.yml using when conditions.

This keeps the execution structure predictable.

## 14. Ansible Tags

Tags allow us to selectively execute or skip
specific tasks within a playbook.

Without tags, Ansible normally executes every
applicable task in the selected plays.

With tags, we can select only the required
automation operations.

Example:

```yaml
- name: Install Nginx
  ansible.builtin.apt:
    name: nginx
    state: present
  tags:
    - install
```

The tags keyword is predefined by Ansible.

The install tag name is user-defined.

Tags can be assigned to:

- Tasks.
- Blocks.
- Plays.
- Roles.
- Static imports.
- Dynamic includes.

Tag inheritance behavior depends on where
the tags are assigned.

## 15. Multiple Tags

A task can have more than one tag.

```yaml
- name: Install Nginx
  ansible.builtin.apt:
    name: nginx
    state: present
  tags:
    - nginx
    - install
    - packages
```

The task can be selected using any of
these tag names.

```bash
ansible-playbook deploy.yml --tags nginx
```

```bash
ansible-playbook deploy.yml --tags install
```

```bash
ansible-playbook deploy.yml --tags packages
```

All three commands can select the same task.

## 16. Tags in Our Nginx Role

We assign tags according to automation
responsibilities.

| Tag | Responsibility |
|---|---|
| install | Package management |
| service | Service management |
| configure | Configuration deployment and recovery |

This allows us to execute individual
operations without modifying the playbook.

## 17. Updated Main Task File

File:

```text
roles/nginx/tasks/main.yml
```

Edit:

```bash
vim roles/nginx/tasks/main.yml
```

Contents:

```yaml
---
- name: Manage Nginx package
  ansible.builtin.import_tasks: install.yml
  tags:
    - install

- name: Manage Nginx configuration and service
  when: package_state != "absent"
  block:
    - name: Manage service
      ansible.builtin.import_tasks: service.yml
      tags:
        - service

    - name: Manage configuration
      ansible.builtin.import_tasks: configure.yml
      tags:
        - configure
```

The existing installation, service,
configuration and rollback files remain
unchanged.

Only the task orchestration file is updated.

## 18. Tag Inheritance With Static Imports

Consider:

```yaml
- name: Manage Nginx package
  ansible.builtin.import_tasks: install.yml
  tags:
    - install
```

Every task statically imported from install.yml
inherits the install tag.

Conceptually:

```text
install.yml [install]
     |
     +-- Debian package task [install]
     |
     +-- Red Hat package task [install]
     |
     +-- Fallback package task [install]
```

This avoids manually adding the same tag
to every task inside the file.

Existing task-specific tags are retained.

## 19. Tag Inheritance With Dynamic Includes

Consider:

```yaml
- name: Include installation tasks
  ansible.builtin.include_tasks: install.yml
  tags:
    - install
```

The install tag applies to the include task.

It is not automatically inherited by
the tasks inside install.yml.

Conceptually:

```text
include_tasks [install]
     |
     +-- Task 1 [untagged]
     |
     +-- Task 2 [untagged]
```

Running:

```bash
ansible-playbook deploy.yml --tags install
```

selects the include operation.

However, untagged child tasks may be skipped
because they do not match the selected tag.

### Using apply

Ansible provides the apply argument to
apply task keywords to included tasks.

```yaml
- name: Include installation tasks
  ansible.builtin.include_tasks:
    file: install.yml
    apply:
      tags:
        - install
  tags:
    - install
```

Here:

- The outer tags selects the include task.
- The apply argument assigns the install
  tag to the included tasks.

Both levels are therefore selected.

Conceptually:

```text
include_tasks [install]
     |
     +-- Task 1 [install]
     |
     +-- Task 2 [install]
```

The apply argument can also apply other
supported task keywords, such as become.

## 20. Execute the Complete Playbook

Normal execution:

```bash
ansible-playbook deploy-nginx-role.yml
```

Expected execution structure:

```text
Gather facts
     |
     v
install.yml
     |
     v
service.yml
     |
     v
configure.yml
```

All applicable tasks execute normally.

Tags do not prevent normal execution
unless special tags or tag filtering
are used.

## 21. Execute Only Installation Tasks

```bash
ansible-playbook deploy-nginx-role.yml \
  --tags install
```

Selected operations:

```text
Gather facts
     |
     v
install.yml
     |
     +-- service.yml skipped
     |
     +-- configure.yml skipped
```

Only applicable package management tasks
are selected.

Operating system conditions still apply.

## 22. Execute Only Service Tasks

```bash
ansible-playbook deploy-nginx-role.yml \
  --tags service
```

Selected operations:

```text
Gather facts
     |
     v
service.yml
```

This ensures the existing Nginx service
is running and enabled.

The package installation task is skipped.

Nginx must already be installed.

## 23. Execute Only Configuration Tasks

```bash
ansible-playbook deploy-nginx-role.yml \
  --tags configure
```

Selected operations:

```text
Gather facts
     |
     v
Inspect existing configuration
     |
     v
Generate configuration
     |
     v
Validate configuration
     |
     v
Reload if changed
     |
     v
Remove backup after success
```

If deployment fails, the rollback tasks
remain available because they inherit
the configure tag through static imports.

The required package and service must
already be available.

## 24. Execute Multiple Tags

Multiple tags can be selected using
comma-separated values.

```bash
ansible-playbook deploy-nginx-role.yml \
  --tags "service,configure"
```

Selected task files:

```text
service.yml
configure.yml
```

The installation tasks are skipped.

Tags use OR-style selection.

A task matching either selected tag
can execute.

This does not change the original
task execution order.

For example:

```bash
ansible-playbook deploy-nginx-role.yml \
  --tags "configure,install"
```

The installation tasks still execute before
configuration tasks because that is their
order in the playbook.

## 25. Skip Specific Tags

The --skip-tags option excludes tasks
matching the specified tags.

```bash
ansible-playbook deploy-nginx-role.yml \
  --skip-tags install
```

Selected operations:

```text
Gather facts
     |
     v
service.yml
     |
     v
configure.yml
```

Multiple tags can also be skipped.

```bash
ansible-playbook deploy-nginx-role.yml \
  --skip-tags "install,service"
```

When --tags and --skip-tags are used
together, matching skipped tags take
precedence over ordinary tag selection.

## 26. List Available Tags

```bash
ansible-playbook deploy-nginx-role.yml \
  --list-tags
```

Expected tags include:

```text
install
service
configure
```

Ansible may also display the always tag
associated with automatic fact gathering.

This command does not execute deployment tasks.

Tags inside dynamically included files
may not be visible before execution.

## 27. Preview Selected Tasks

```bash
ansible-playbook deploy-nginx-role.yml \
  --tags configure \
  --list-tasks
```

This displays the statically discoverable
tasks matching the selected tag.

It is useful for reviewing the intended
execution scope before running automation.

However, --list-tasks does not evaluate
all runtime conditions.

It also cannot fully expand dynamic includes
that depend on runtime information.

## 28. Combining Tags With Other Options

### Tags and Host Selection

```bash
ansible-playbook deploy-nginx-role.yml \
  -e "target_hosts=all" \
  --limit partner \
  --tags configure
```

This selects configuration tasks on
the partner machine.

The --limit option restricts hosts.

The --tags option restricts tasks.

### Tags and Variable Overrides

```bash
ansible-playbook deploy-nginx-role.yml \
  --tags configure \
  -e "nginx_port=8086"
```

This updates the Nginx configuration
using the overridden port.

### Tags and Ansible Vault

```bash
ansible-playbook deploy-nginx-role.yml \
  --tags configure \
  --vault-password-file ~/.config/ansible/vault-pass
```

The existing encrypted host variables
are reused for privilege escalation.

The Vault option can be omitted if the
password file is already configured
in ansible.cfg.

### Tags and Check Mode

```bash
ansible-playbook deploy-nginx-role.yml \
  --tags configure \
  --check \
  --diff
```

Check mode predicts supported changes.

Diff mode displays supported differences.

Our existing configuration and rollback
workflow does not have comprehensive
check-mode support.

Therefore, this command must not be
treated as a complete deployment simulation.

## 29. Special Tags

Ansible provides special tag names
with predefined behavior.

The most important are:

- always
- never

Unlike ordinary tags, these names have
specific execution semantics.

## 30. The always Tag

A task tagged always normally executes
regardless of the selected tags.

Example:

```yaml
- name: Validate deployment inputs
  ansible.builtin.assert:
    that:
      - nginx_port | int > 0
      - nginx_port | int <= 65535
    fail_msg: Invalid Nginx port
  tags:
    - always
```

Even when executing:

```bash
ansible-playbook deploy-nginx-role.yml \
  --tags install
```

The validation task is normally selected.

### Skip an always Task

```bash
ansible-playbook deploy-nginx-role.yml \
  --skip-tags always
```

This excludes tasks tagged always.

Automatic fact gathering normally uses
the always tag.

Skipping always may therefore prevent
fact gathering and cause failures in
tasks that depend on system facts.

Use this option carefully.

## 31. The never Tag

A task tagged never is normally skipped
unless explicitly selected through never
or another tag assigned to that task.

Example:

```yaml
- name: Restart Nginx explicitly
  ansible.builtin.service:
    name: "{{ nginx_service_name }}"
    state: restarted
  tags:
    - never
    - restart
```

Normal execution:

```bash
ansible-playbook deploy-nginx-role.yml
```

The restart task is skipped.

Explicit execution:

```bash
ansible-playbook deploy-nginx-role.yml \
  --tags restart
```

The restart task is selected.

The never tag is useful for operations
that should not occur during routine
deployment.

Examples:

- Explicit service restarts.
- Optional maintenance operations.
- Manual cleanup procedures.
- Diagnostic tasks.

Tags are not security controls.

Sensitive or destructive operations still
require appropriate safeguards and permissions.

## 32. Other Built-In Tag Selectors

### all

```bash
ansible-playbook deploy.yml --tags all
```

Selects ordinary tasks regardless of
whether they have user-defined tags.

Tasks tagged never are normally excluded.

### tagged

```bash
ansible-playbook deploy.yml --tags tagged
```

Selects tasks that have tags, subject
to special-tag behavior.

### untagged

```bash
ansible-playbook deploy.yml --tags untagged
```

Selects tasks without ordinary tags.

Tasks tagged always may still execute
unless explicitly skipped.

These are built-in tag selectors rather
than ordinary user-defined categories.

## 33. Block-Level Tags

Tags can be applied to an entire block.

```yaml
- name: Configure Nginx
  tags:
    - configure
  block:
    - name: Generate configuration
      ansible.builtin.template:
        src: nginx.conf.j2
        dest: /etc/nginx/conf.d/ansible-demo.conf

    - name: Validate configuration
      ansible.builtin.command: nginx -t
      changed_when: false
```

Tasks inside the block inherit the
configure tag.

This is useful when multiple tasks
represent a single logical operation.

## 34. Role-Level Tags

Tags can also be assigned when invoking
a role from a playbook.

```yaml
---
- name: Deploy application
  hosts: all
  become: true

  roles:
    - role: postgresql
      tags:
        - database

    - role: backend
      tags:
        - backend

    - role: nginx
      tags:
        - nginx
```

Execute only the Nginx role:

```bash
ansible-playbook deploy.yml --tags nginx
```

Execute the database and backend roles:

```bash
ansible-playbook deploy.yml \
  --tags "database,backend"
```

Roles declared through the roles keyword
inherit the assigned role-level tags.

Individual tasks can retain their own tags.

This architecture will be useful for
our future EmployeeHub deployment.

## 35. Tags and Conditions

Tags do not override when conditions.

Example:

```yaml
- name: Install Nginx on Debian
  ansible.builtin.apt:
    name: nginx
    state: present
  when: ansible_facts['os_family'] == "Debian"
  tags:
    - install
```

Executing:

```bash
ansible-playbook deploy.yml --tags install
```

does not force the Debian task to execute
on a Red Hat machine.

Both mechanisms must allow execution.

Conceptually:

```text
Task selected by tag?
       /        \
      No        Yes
      |          |
     Skip        v
           Condition true?
              /       \
             No       Yes
             |         |
            Skip     Execute
```

Tags determine task selection.

Conditions determine whether selected
tasks are applicable.

## 36. Tags and Rollback Safety

Our Nginx configuration workflow contains:

```text
Inspect existing configuration
        |
        v
Generate configuration
        |
        v
Validate configuration
        |
        v
Reload Nginx
        |
        v
Remove backup
```

If deployment fails:

```text
Restore previous configuration
        |
        v
Validate restored configuration
        |
        v
Reload Nginx if required
        |
        v
Report deployment failure
```

These operations belong to one logical
deployment workflow.

We assign the configure tag to the
entire imported configure.yml file.

```yaml
- name: Manage configuration
  ansible.builtin.import_tasks: configure.yml
  tags:
    - configure
```

The tag is inherited by:

- Configuration inspection.
- Template deployment.
- Configuration validation.
- Service reload.
- Statically imported rollback tasks.
- Backup cleanup.

This keeps the complete deployment and
recovery sequence available when the
configure tag is selected.

### Why Not Separate Every Operation?

Consider assigning unrelated tags to:

```text
Generate configuration -> template
Validate configuration -> validate
Reload Nginx           -> reload
Restore configuration  -> rollback
```

Executing only the template tag could
deploy configuration without validation.

Executing only the reload tag could
reload an invalid configuration.

Executing configuration deployment without
the corresponding rollback tasks could
break the recovery mechanism.

Tags should represent meaningful operational
boundaries rather than arbitrarily separating
every individual task.

## 37. Tags Do Not Resolve Dependencies

Consider:

```bash
ansible-playbook deploy-nginx-role.yml \
  --tags configure
```

Ansible does not automatically execute
installation and service management
tasks before configuration.

If Nginx is missing:

- The configuration directory may not exist.
- The nginx command may not be available.
- Service reload may fail.

Tags select tasks.

They do not automatically determine
and execute prerequisite tasks.

The operator must select an appropriate
execution scope.

For initial deployment:

```bash
ansible-playbook deploy-nginx-role.yml
```

For configuration updates on an existing
working deployment:

```bash
ansible-playbook deploy-nginx-role.yml \
  --tags configure
```

## 38. Tags vs Other Execution Controls

| Mechanism | Purpose |
|---|---|
| hosts | Defines target hosts |
| --limit | Restricts selected hosts |
| when | Controls conditional task execution |
| tags | Categorizes tasks |
| --tags | Selects task categories |
| --skip-tags | Excludes task categories |
| import_tasks | Statically loads task files |
| include_tasks | Dynamically loads task files |
| -e | Overrides variables |
| --check | Predicts supported changes |
| --list-tasks | Previews discoverable tasks |
| --list-tags | Displays discoverable tags |

These mechanisms can be combined to
control automation execution.

## 39. Final Role Architecture

```text
ansible-lab/
├── ansible.cfg
├── inventory.ini
├── host_vars/
│   ├── localhost.yml
│   └── partner.yml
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
        └── templates/
            └── nginx.conf.j2
```

Execution architecture:

```text
deploy-nginx-role.yml
          |
          v
      nginx role
          |
          v
    tasks/main.yml
          |
          +-- install.yml
          |      Tag: install
          |
          +-- service.yml
          |      Tag: service
          |
          +-- configure.yml
                 Tag: configure
                     |
                     +-- Template deployment
                     |
                     +-- Validation
                     |
                     +-- Reload
                     |
                     +-- rollback.yml
                     |
                     +-- Backup cleanup
```

The generated but unused role directories
are omitted from this simplified diagram.

## 40. Practical Verification

### Validate Syntax

```bash
ansible-playbook deploy-nginx-role.yml \
  --syntax-check
```

### Inspect Available Tags

```bash
ansible-playbook deploy-nginx-role.yml \
  --list-tags
```

### Inspect Configuration Tasks

```bash
ansible-playbook deploy-nginx-role.yml \
  --tags configure \
  --list-tasks
```

### Perform Initial Deployment

```bash
ansible-playbook deploy-nginx-role.yml
```

### Update Configuration Selectively

```bash
ansible-playbook deploy-nginx-role.yml \
  --tags configure \
  -e "nginx_port=8086"
```

### Verify Generated Configuration

```bash
sudo cat /etc/nginx/conf.d/ansible-demo.conf
```

### Validate Nginx

```bash
sudo nginx -t
```

### Verify HTTP Response

```bash
curl -i http://127.0.0.1:8086/
```

### Restore Default Configuration

```bash
ansible-playbook deploy-nginx-role.yml \
  --tags configure
```

### Verify Default Port

```bash
curl -i http://127.0.0.1:8085/
```

These commands describe the intended
verification procedure.

Successful execution must be confirmed
from actual terminal results.

## 41. Best Practices

- Use static imports for predictable task structures.
- Use dynamic includes when runtime selection is needed.
- Organize task files according to responsibilities.
- Use descriptive and consistent tag names.
- Avoid unnecessary task file fragmentation.
- Keep dependent configuration operations together.
- Preserve validation and rollback behavior.
- Document prerequisites for selective execution.
- Use --list-tasks before unfamiliar operations.
- Avoid assuming tags automatically resolve dependencies.
- Keep sensitive operations protected independently
  of tag selection.
- Verify selective execution through practical testing.

## 42. Implementation Status

| Feature | Status |
|---|---|
| Static task imports | Implemented in role code |
| Dynamic task includes | Covered conceptually |
| Conditional imports | Covered |
| Conditional includes | Covered |
| Dynamic OS-specific task selection | Alternative design explored |
| Looping over task files | Covered conceptually |
| Role task tags | Implemented in proposed code |
| Static tag inheritance | Covered |
| Dynamic tag inheritance | Covered |
| apply argument | Covered conceptually |
| Selective task execution | Covered |
| Special tags | Covered conceptually |
| Rollback-aware tagging | Implemented in proposed code |
| Runtime verification | Pending confirmation |

The dynamic include and special-tag examples
are learning examples.

They are not required modifications to
our current Nginx role.

## 43. Learning Outcomes

- Understanding static and dynamic task loading.
- Differentiating import_tasks and include_tasks.
- Understanding conditional inheritance.
- Selecting task files using runtime facts.
- Repeating task files using loops.
- Avoiding loop variable collisions.
- Understanding task tag selection.
- Understanding tag inheritance.
- Applying tags to dynamically included tasks.
- Executing specific automation responsibilities.
- Using always and never tags.
- Combining tags with host selection.
- Combining tags with variable overrides.
- Preserving rollback behavior during selective execution.
- Understanding dependency limitations.
- Designing maintainable role-based automation.