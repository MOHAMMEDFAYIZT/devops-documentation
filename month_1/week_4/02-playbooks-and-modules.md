# Ansible Playbooks and Modules

## 1. Ansible Playbooks

An Ansible playbook is a YAML file containing one or more
plays that define automation operations on managed hosts.

A play defines:

- Target hosts.
- Execution settings.
- Variables.
- Tasks to execute.

A task represents an individual automation operation,
usually performed using an Ansible module.

### Playbook Structure

```text
Playbook
│
├── Play 1
│   ├── Target hosts
│   ├── Execution settings
│   ├── Variables
│   └── Tasks
│       ├── Task 1
│       └── Task 2
│
└── Play 2
    ├── Target hosts
    └── Tasks
        ├── Task 1
        └── Task 2
```

A playbook can contain multiple plays targeting different
machines or performing different operations.

### General Syntax

```yaml
---
- name: Play description
  hosts: target_group
  become: true
  gather_facts: true

  vars:
    variable_name: value

  tasks:
    - name: Task description
      module_name:
        argument: value
```

### Playbook Keywords

| Keyword | Purpose |
|---|---|
| name | Descriptive name of a play or task |
| hosts | Specifies target hosts or inventory groups |
| become | Enables privilege escalation |
| gather_facts | Controls automatic fact gathering |
| vars | Defines play-level variables |
| tasks | Contains the list of automation tasks |

These are predefined Ansible keywords.

Play names, task names, variable names and inventory
group names are defined by the user.

Module arguments must follow the specification of
the corresponding module.

## 2. YAML Fundamentals

Ansible playbooks use YAML for representing structured data.

### Key-Value Pairs

```yaml
name: nginx
state: present
enabled: true
```

Each entry contains a key and its associated value.

### Lists

```yaml
packages:
  - nginx
  - git
  - curl
```

The hyphen represents an individual list item.

### Dictionaries

```yaml
application:
  name: employeehub
  port: 8000
  environment: production
```

A dictionary contains multiple key-value pairs.

### List of Dictionaries

```yaml
users:
  - name: developer
    shell: /bin/bash

  - name: tester
    shell: /bin/bash
```

Each list item is a dictionary containing information
about an individual user.

### Boolean Values

```yaml
become: true
enabled: false
```

Boolean values represent true or false conditions.

### Multiline Strings

The pipe character preserves line breaks.

```yaml
content: |
  Application starting
  Database connected
  Application running
```

The greater-than character folds ordinary line breaks
into spaces.

```yaml
msg: >-
  Application deployment failed.
  Check the service configuration.
```

Result:

```text
Application deployment failed. Check the service configuration.
```

The trailing hyphen removes the final newline.

### YAML Indentation

YAML uses indentation to represent hierarchy.

```yaml
tasks:
  - name: Install Nginx
    ansible.builtin.apt:
      name: nginx
      state: present
```

Here:

- tasks contains a list of tasks.
- ansible.builtin.apt belongs to the task.
- name and state belong to the module.

Use spaces instead of tabs for indentation.

## 3. Ansible Modules

Modules are reusable units of functionality that perform
specific operations on managed hosts.

For example, instead of manually executing:

```bash
sudo apt install nginx
```

Ansible can use:

```yaml
ansible.builtin.apt:
  name: nginx
  state: present
```

The module handles the package management operation
and reports its execution result to Ansible.

### Module Execution Workflow

```text
Control Node
     |
     | Read playbook
     v
Identify module and arguments
     |
     | Execute on managed host
     v
Module checks current state
     |
     v
Perform required operation
     |
     v
Return execution result
     |
     v
Ansible reports task status
```

The exact execution mechanism depends on the module.

Many Linux modules execute Python code on the managed
host, while some operations also involve controller-side
processing.

### Common Modules

| Module | Purpose |
|---|---|
| ansible.builtin.apt | APT package management |
| ansible.builtin.dnf | DNF package management |
| ansible.builtin.package | Generic package management |
| ansible.builtin.service | System service management |
| ansible.builtin.systemd_service | Systemd-specific service management |
| ansible.builtin.file | Files, directories and permissions |
| ansible.builtin.copy | Copy files or generate static content |
| ansible.builtin.template | Generate files from Jinja2 templates |
| ansible.builtin.user | User account management |
| ansible.builtin.group | Group management |
| ansible.builtin.command | Execute commands |
| ansible.builtin.shell | Execute commands through a shell |
| ansible.builtin.stat | Retrieve file information |
| ansible.builtin.debug | Display messages and variables |
| ansible.builtin.fail | Explicitly fail a task |

### Module Documentation

```bash
ansible-doc ansible.builtin.apt
ansible-doc ansible.builtin.service
ansible-doc ansible.builtin.file
```

Display a module's argument specification:

```bash
ansible-doc -s ansible.builtin.apt
```

Module documentation should be consulted when using
unfamiliar arguments or supported values.

## 4. Privilege Escalation

Many infrastructure operations require elevated privileges.

Examples:

- Installing packages.
- Creating system users.
- Managing system services.
- Modifying files under /etc.
- Creating directories under /opt.

Ansible enables privilege escalation using become.

```yaml
become: true
```

On a typical Linux configuration, Ansible uses sudo
to execute tasks as root.

### Privilege Escalation Parameters

| Parameter | Purpose |
|---|---|
| become | Enable or disable privilege escalation |
| become_user | User identity to become |
| become_method | Privilege escalation mechanism |
| ansible_become_password | Privilege escalation password |

Example:

```yaml
become: true
become_user: root
become_method: sudo
```

The default target user is normally root.

### Play-Level Privilege Escalation

```yaml
---
- name: Configure server
  hosts: all
  become: true

  tasks:
    - name: Install Nginx
      ansible.builtin.apt:
        name: nginx
        state: present
```

Privilege escalation applies to the play's tasks unless
overridden.

### Task-Level Privilege Escalation

```yaml
---
- name: Configure server
  hosts: all

  tasks:
    - name: Display hostname
      ansible.builtin.command: hostname

    - name: Install Nginx
      become: true
      ansible.builtin.apt:
        name: nginx
        state: present
```

Only the installation task explicitly requests elevated
privileges.

### Execute as Another User

Privilege escalation is not limited to root.

```yaml
- name: Check PostgreSQL user identity
  become: true
  become_user: postgres
  ansible.builtin.command: whoami
```

This executes the command using the postgres operating
system account, provided the connection user has the
required authorization.

This is useful for database administration and
application-specific operations.

### SSH Authentication vs Privilege Escalation

```text
Control Node
     |
     | SSH authentication
     v
Remote login user
     |
     | sudo / privilege escalation
     v
Privileged task execution
```

SSH authentication establishes access to the remote machine.

Privilege escalation determines the user identity under
which a task executes.

Passwordless SSH does not automatically provide
passwordless sudo.

### Interactive Authentication

```bash
ansible-playbook -i inventory.ini nginx.yml -K
```

The -K option prompts for the privilege escalation password.

| Option | Purpose |
|---|---|
| -k | Prompt for SSH login password |
| -K | Prompt for privilege escalation password |
| -b | Enable privilege escalation |

Host-specific sudo passwords and Ansible Vault are
documented separately.

### Running Ansible with sudo

Ansible itself does not normally need to be executed
using sudo.

Incorrect approach for our user-level installation:

```bash
sudo ansible-playbook nginx.yml
```

Preferred approach:

```bash
ansible-playbook nginx.yml
```

Use become inside the playbook for operations that
require elevated privileges.

## 5. Package Management

Ansible provides operating-system-specific modules
for package management.

### APT Module

The apt module manages packages on Debian-based systems,
including Ubuntu.

```yaml
- name: Ensure Nginx is installed
  ansible.builtin.apt:
    name: nginx
    state: present
```

### Module Arguments

| Argument | Purpose |
|---|---|
| name | Package name or list of packages |
| state | Desired package state |
| update_cache | Refresh package repository metadata |
| cache_valid_time | Maximum acceptable cache age in seconds |
| purge | Remove package configuration when uninstalling |
| autoremove | Remove automatically installed packages no longer required |

### Package States

| State | Behaviour |
|---|---|
| present | Ensure the package is installed |
| latest | Ensure the latest available package version is installed |
| absent | Ensure the package is removed |

These are the common package states used in our lab.

Individual package modules may support additional states.

### Install Multiple Packages

```yaml
- name: Install required packages
  ansible.builtin.apt:
    name:
      - nginx
      - git
      - curl
    state: present
```

The apt module accepts a list of package names.

A separate loop is not required for this operation.

### Refresh Package Cache

```yaml
- name: Install Nginx
  ansible.builtin.apt:
    name: nginx
    state: present
    update_cache: true
    cache_valid_time: 3600
```

The package cache contains information about available
packages and their versions.

Refreshing the cache is similar to executing:

```bash
sudo apt update
```

cache_valid_time: 3600 allows a sufficiently recent
cache to be reused instead of refreshing it unnecessarily.

### Package Installation vs Upgrade

```yaml
state: present
```

Ensures the package is installed without requesting
an upgrade to the newest available version.

```yaml
state: latest
```

Requests the latest version available through the
configured repositories.

Uncontrolled upgrades may introduce compatibility
issues or service interruptions.

Production environments commonly use controlled package
versions and planned upgrade procedures.

### Remove a Package

```yaml
- name: Remove Nginx
  ansible.builtin.apt:
    name: nginx
    state: absent
```

Remove the package and its package-managed configuration:

```yaml
- name: Purge Nginx
  ansible.builtin.apt:
    name: nginx
    state: absent
    purge: true
```

Purging does not necessarily remove every custom file
created outside the package's management.

Package removal should be performed carefully when
the package is used by existing applications.

## 6. System Service Management

The service module manages system services through
the underlying service manager.

On Ubuntu, this is normally systemd.

### Start and Enable a Service

```yaml
- name: Ensure Nginx is running and enabled
  ansible.builtin.service:
    name: nginx
    state: started
    enabled: true
```

### Module Arguments

| Argument | Purpose |
|---|---|
| name | Service name |
| state | Desired runtime state |
| enabled | Automatic startup configuration |

### Service States

| State | Behaviour |
|---|---|
| started | Ensure the service is running |
| stopped | Ensure the service is stopped |
| restarted | Restart the service |
| reloaded | Request configuration reload |

The service must support reload operations for
state: reloaded to work correctly.

### Runtime State vs Boot Configuration

These are independent settings.

```yaml
state: started
enabled: true
```

The service is running now and configured to start
automatically during boot.

```yaml
state: started
enabled: false
```

The service is running now but is not enabled for
normal automatic startup.

```yaml
state: stopped
enabled: true
```

The service is currently stopped but remains enabled
for automatic startup.

### Equivalent Manual Commands

| Ansible Configuration | Manual Command |
|---|---|
| state: started | systemctl start nginx |
| state: stopped | systemctl stop nginx |
| state: restarted | systemctl restart nginx |
| state: reloaded | systemctl reload nginx |
| enabled: true | systemctl enable nginx |
| enabled: false | systemctl disable nginx |

### Idempotency

The started and stopped states are generally idempotent.

If the service is already running, state: started does
not unnecessarily restart it.

However, restarted and reloaded request an operation
whenever their tasks execute.

Handlers are commonly used to avoid unnecessary
restarts and reloads.

## 7. File and Directory Management

The file module manages filesystem objects and their
attributes.

### Create a Directory

```yaml
- name: Create application directory
  ansible.builtin.file:
    path: /opt/devops_lab
    state: directory
    owner: devops
    group: project_team
    mode: '0770'
```

### Module Arguments

| Argument | Purpose |
|---|---|
| path | Target filesystem path |
| state | Desired filesystem object state |
| owner | File or directory owner |
| group | File or directory group |
| mode | Permission mode |
| recurse | Apply attributes recursively to directory contents |
| src | Source path for link creation |

### File States

| State | Behaviour |
|---|---|
| directory | Ensure a directory exists |
| file | Manage an existing file's attributes |
| touch | Create an empty file or update timestamps |
| absent | Remove a filesystem object |
| link | Create or manage a symbolic link |
| hard | Create or manage a hard link |

state: file does not create a missing file.

Use state: touch, copy or template when file creation
is required.

state: touch may update timestamps on repeated execution
unless timestamp preservation is configured.

### Manage Existing File Permissions

```yaml
- name: Configure file permissions
  ansible.builtin.file:
    path: /opt/devops_lab/app_status.txt
    owner: devops
    group: project_team
    mode: '0660'
```

### Create a Symbolic Link

```yaml
- name: Enable Nginx site
  ansible.builtin.file:
    src: /etc/nginx/sites-available/employeehub
    path: /etc/nginx/sites-enabled/employeehub
    state: link
```

Equivalent manual operation:

```bash
sudo ln -s /etc/nginx/sites-available/employeehub \
  /etc/nginx/sites-enabled/employeehub
```

### Remove a File

```yaml
- name: Remove obsolete configuration
  ansible.builtin.file:
    path: /etc/nginx/conf.d/obsolete.conf
    state: absent
```

When state: absent targets a directory, the module can
remove the directory and its contents recursively.

Verify the target path carefully.

## 8. Permission Modes

Ansible accepts numeric permission modes as strings.

```yaml
mode: '0644'
```

Permission structure:

```text
  0       6       4       4
  |       |       |       |
Special  Owner   Group   Others
```

### Normal Permission Values

| Value | Permission |
|---|---|
| 4 | Read |
| 2 | Write |
| 1 | Execute |

### Special Permission Values

| Value | Permission |
|---|---|
| 4 | SUID |
| 2 | SGID |
| 1 | Sticky bit |

### Common Permission Modes

| Mode | Purpose |
|---|---|
| 0644 | Standard configuration file |
| 0755 | Executable file or accessible directory |
| 0600 | Private credential file |
| 0700 | Private directory |
| 0660 | Shared group file |
| 0770 | Shared group directory |
| 0440 | Sudoers configuration |
| 2770 | Shared directory with SGID |
| 1777 | Shared directory with sticky bit |

### Why Modes Are Quoted

Recommended:

```yaml
mode: '0644'
```

Quoting prevents YAML from interpreting the permission
mode as an unintended numeric value.

Detailed explanations of SUID, SGID and sticky bit
are maintained in the Linux special permissions
documentation.

## 9. Copy Module

The copy module copies files or static content to
managed hosts.

### Copy a Local File

```yaml
- name: Copy application configuration
  ansible.builtin.copy:
    src: files/app.conf
    dest: /etc/myapp/app.conf
    owner: root
    group: root
    mode: '0644'
```

Execution flow:

```text
Control Node
files/app.conf
     |
     | Ansible file transfer
     v
Managed Node
/etc/myapp/app.conf
```

The source file normally exists on the control node.

The destination is on the managed node.

### Copy Static Content

```yaml
- name: Create application status file
  ansible.builtin.copy:
    dest: /opt/devops_lab/app_status.txt
    content: |
      INFO: Application starting
      SUCCESS: Database connected
      SUCCESS: Application running
    owner: devops
    group: project_team
    mode: '0660'
```

A separate source file is not required when using content.

### Copy Between Paths on a Managed Host

```yaml
- name: Restore configuration
  ansible.builtin.copy:
    src: /var/backups/app.conf
    dest: /etc/myapp/app.conf
    remote_src: true
```

remote_src: true tells Ansible that the source file
already exists on the managed node.

```text
Managed Node
/var/backups/app.conf
     |
     | Local copy operation
     v
/etc/myapp/app.conf
```

This is useful for backup restoration and rollback.

### Common Copy Arguments

| Argument | Purpose |
|---|---|
| src | Source file or directory |
| dest | Destination path |
| content | Static content to write |
| owner | Destination owner |
| group | Destination group |
| mode | Destination permissions |
| remote_src | Locate source on the managed node |
| backup | Back up an existing destination before replacement |
| validate | Validate candidate content before installation |
| force | Control replacement of existing destination content |

### Backup Existing Files

```yaml
- name: Deploy configuration
  ansible.builtin.copy:
    src: files/app.conf
    dest: /etc/myapp/app.conf
    backup: true
```

If an existing destination file is replaced, Ansible
can preserve its previous contents in a backup file.

The backup is created on the managed host.

### Validate Before Installation

```yaml
- name: Configure restricted sudo access
  ansible.builtin.copy:
    dest: /etc/sudoers.d/developer_ssh
    content: |
      developer ALL=(root) /usr/bin/systemctl --no-pager status ssh
    owner: root
    group: root
    mode: '0440'
    validate: '/usr/sbin/visudo -cf %s'
```

The validate argument runs a validation command against
a temporary candidate file before installing it.

The %s placeholder is replaced with the temporary
file's path.

If validation fails, Ansible does not install the
invalid candidate file.

This is particularly important for sensitive system
configuration files such as sudoers.

### Copy vs Template

| Module | Purpose |
|---|---|
| copy | Transfer files or generate static content |
| template | Generate dynamic files using Jinja2 |

Use template when configuration content depends on
variables, conditions or loops.

## 10. User Management

The user module manages Linux user accounts.

### Create a User

```yaml
- name: Create developer account
  ansible.builtin.user:
    name: developer
    shell: /bin/bash
    create_home: true
    state: present
```

### Common Arguments

| Argument | Purpose |
|---|---|
| name | Username |
| state | Ensure the account exists or is absent |
| shell | Login shell |
| create_home | Create the user's home directory |
| home | Custom home directory path |
| group | Primary group |
| groups | Supplementary groups |
| append | Preserve existing supplementary groups |
| uid | Explicit numeric user ID |
| system | Create a system account |
| password | Password hash on Linux |
| remove | Remove associated home directory when deleting the user |

### Primary and Supplementary Groups

Every Linux user has a primary group and may belong
to additional supplementary groups.

```yaml
- name: Configure developer groups
  ansible.builtin.user:
    name: developer
    group: developer
    groups:
      - project_team
    append: true
```

The group argument specifies the primary group.

The groups argument specifies supplementary groups.

### Understanding append

```yaml
groups:
  - project_team
append: true
```

Adds the requested supplementary group while preserving
existing supplementary memberships.

```yaml
groups:
  - project_team
append: false
```

Makes the supplementary group membership match the
specified list.

Existing supplementary memberships not included in
the list may be removed.

This is useful for enforcing a desired access policy,
but it can also remove important existing access.

### Remove a User

```yaml
- name: Remove tester account
  ansible.builtin.user:
    name: tester
    state: absent
```

Remove the account and its associated home directory:

```yaml
- name: Remove tester account and home
  ansible.builtin.user:
    name: tester
    state: absent
    remove: true
```

Deleting a user does not necessarily remove every
file owned by that user elsewhere on the system.

### User Passwords

On Linux, the password argument generally expects
an encrypted password hash, not a plaintext password.

Sensitive values should be protected using Ansible Vault
or another appropriate secret management mechanism.

Creating a user without specifying a password does
not automatically configure password-based login.

## 11. Group Management

The group module manages Linux groups.

### Create a Group

```yaml
- name: Create project group
  ansible.builtin.group:
    name: project_team
    state: present
```

### Common Arguments

| Argument | Purpose |
|---|---|
| name | Group name |
| state | Desired group existence |
| gid | Explicit numeric group ID |
| system | Create a system group |

### Remove a Group

```yaml
- name: Remove project group
  ansible.builtin.group:
    name: project_team
    state: absent
```

Group removal may fail if the group is still used
as a user's primary group.

### Task Dependencies

Groups should be created before assigning users to them.

```text
Create project_team group
          |
          v
Create or configure users
          |
          v
Assign group memberships
          |
          v
Create shared directory
          |
          v
Configure file ownership and permissions
```

Ansible normally executes tasks in their defined order
on each managed host.

## 12. Command and Shell Modules

These modules execute commands on managed hosts.

### Command Module

```yaml
- name: Display hostname
  ansible.builtin.command: hostname
```

The command module executes a command without processing
it through a shell.

Shell operators such as pipes, redirection and command
substitution are not interpreted as shell syntax.

### Shell Module

```yaml
- name: Inspect Nginx processes
  ansible.builtin.shell: ps aux | grep nginx
```

The shell module executes the command through a shell,
normally /bin/sh on Linux.

This allows shell features such as:

- Pipes.
- Redirection.
- Shell variable expansion.
- Command substitution.
- Compound commands.

### Command vs Shell

| Feature | command | shell |
|---|---|---|
| Shell execution | No | Yes |
| Pipes | No | Yes |
| Redirection | No | Yes |
| Command substitution | No | Yes |
| Shell injection exposure | Lower | Higher |

Prefer command when shell-specific functionality
is not required.

Prefer dedicated Ansible modules over either module
when suitable modules are available.

### Command Arguments

Arguments can be supplied explicitly using argv.

```yaml
- name: Inspect Nginx configuration
  ansible.builtin.command:
    argv:
      - nginx
      - -t
```

This avoids ambiguity when command arguments contain
spaces or special characters.

### Working Directory

```yaml
- name: Build frontend
  ansible.builtin.command: npm run build
  args:
    chdir: /opt/employeehub/frontend
```

The chdir argument sets the command's working directory.

### Change Reporting

```yaml
- name: Validate Nginx configuration
  ansible.builtin.command: nginx -t
  changed_when: false
```

The command checks configuration validity without
intentionally modifying the configuration.

changed_when: false tells Ansible not to report the
task as changed.

It does not prevent the command from executing.

It also does not suppress command failures.

### Conditional Command Execution

```yaml
- name: Run application initialization
  ansible.builtin.command: /opt/myapp/initialize.sh
  args:
    creates: /opt/myapp/.initialized
```

The command is skipped if the specified path already
exists.

The initialization script must actually create the
marker file after successful initialization.

Similarly, removes can be used to execute a command
only when a specified path exists.

These arguments help design repeatable automation.

## 13. Debug Module

The debug module displays information during
playbook execution.

### Display a Message

```yaml
- name: Display deployment message
  ansible.builtin.debug:
    msg: "Starting application deployment"
```

### Display a Variable

```yaml
- name: Display operating system family
  ansible.builtin.debug:
    var: ansible_facts['os_family']
```

### Display a Dynamic Message

```yaml
- name: Display target host
  ansible.builtin.debug:
    msg: "Deploying to {{ inventory_hostname }}"
```

The debug module is useful for inspecting variables,
facts and execution results.

Avoid displaying sensitive credentials.

## 14. Practical Lab — Basic Nginx Automation

### Objective

Automate Nginx package installation and service
management on both the local and remote machines.

### Project Structure

```text
ansible-lab/
├── inventory.ini
└── nginx.yml
```

Additional configuration and encrypted host variables
were introduced later.

### Inventory

File: inventory.ini

```ini
[local]
localhost ansible_connection=local ansible_python_interpreter=/home/mohammedfayizt/.local/bin/python3.12

[remote]
partner ansible_host=PARTNER_IP ansible_user=fayiz
```

Replace PARTNER_IP with the remote machine's actual
IP address.

### Playbook

File: nginx.yml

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

### Execution Workflow

```text
Read inventory
      |
      v
Select all inventory hosts
      |
      v
Establish local and SSH connections
      |
      v
Gather system facts
      |
      v
Ensure Nginx is installed
      |
      v
Ensure Nginx is running
      |
      v
Ensure Nginx is enabled
      |
      v
Display execution summary
```

This initial implementation assumes Debian-based
managed hosts.

Cross-platform package management is covered in
the advanced playbooks documentation.

## 15. Playbook Execution and Validation

### General CLI Syntax

```bash
ansible-playbook [options] playbook.yml
```

### Syntax Validation

```bash
ansible-playbook -i inventory.ini nginx.yml --syntax-check
```

Checks the playbook's syntax without executing its tasks.

Syntax validation does not guarantee that every task
will execute successfully on the managed hosts.

### List Target Hosts

```bash
ansible-playbook -i inventory.ini nginx.yml --list-hosts
```

Displays the hosts selected by the playbook.

### List Tasks

```bash
ansible-playbook -i inventory.ini nginx.yml --list-tasks
```

Displays the statically discoverable tasks without
executing them.

Dynamically included tasks may not appear in this list.

### Check Mode

```bash
ansible-playbook -i inventory.ini nginx.yml --check -K
```

Check mode predicts changes without applying them
for modules that support check mode.

Not every module fully supports check mode.

Tasks that depend on changes or results from previous
tasks may behave differently during a dry run.

### Diff Mode

```bash
ansible-playbook -i inventory.ini nginx.yml --check --diff -K
```

Diff mode displays supported before-and-after changes.

This is particularly useful when working with
configuration files.

Diff output may expose sensitive file contents.

### Execute on All Target Hosts

```bash
ansible-playbook -i inventory.ini nginx.yml -K
```

### Execute Only on the Local Machine

```bash
ansible-playbook -i inventory.ini nginx.yml --limit local -K
```

### Execute Only on the Remote Machine

```bash
ansible-playbook -i inventory.ini nginx.yml --limit partner -K
```

The --limit option restricts execution to a subset
of the hosts selected by the playbook.

It cannot add hosts that are outside the play's
original host selection.

### Increase Verbosity

```bash
ansible-playbook -i inventory.ini nginx.yml -v
```

Additional verbosity:

```bash
ansible-playbook -i inventory.ini nginx.yml -vv
ansible-playbook -i inventory.ini nginx.yml -vvv
ansible-playbook -i inventory.ini nginx.yml -vvvv
```

Higher verbosity provides additional execution and
connection information.

### Common Execution Options

| Option | Purpose |
|---|---|
| -i | Specify inventory |
| -K | Prompt for privilege escalation password |
| -k | Prompt for SSH password |
| -b | Enable privilege escalation |
| --limit | Restrict target hosts |
| --syntax-check | Validate playbook syntax |
| --list-hosts | Display target hosts |
| --list-tasks | Display discoverable tasks |
| --check | Predict supported changes |
| --diff | Display supported changes |
| -e | Supply extra variables |
| -v | Increase verbosity |
| -f | Configure maximum parallel worker processes |
| --step | Confirm individual tasks before execution |

These examples demonstrate the explicit CLI syntax.

After configuring ansible.cfg and encrypted host
variables, inventory and Vault password options
can be loaded automatically.

## 16. Verified Nginx Execution Results

The basic Nginx playbook was successfully executed
on both laptops after configuring host-specific
privilege escalation credentials.

Execution summary:

```text
PLAY RECAP

localhost : ok=3 changed=0 unreachable=0 failed=0
partner   : ok=3 changed=0 unreachable=0 failed=0
```

The three successful operations were:

1. Gathering facts.
2. Ensuring Nginx was installed.
3. Ensuring Nginx was running and enabled.

Both machines already satisfied the desired state.

Therefore, no changes were required.

### Independent Verification

```bash
dpkg -l nginx
systemctl is-active nginx
systemctl is-enabled nginx
```

Verified local results:

```text
Nginx package: installed
Service state: active
Boot configuration: enabled
```

This demonstrates the desired-state behaviour of
the package and service modules.

## 17. Practical Lab — Users, Groups and Permissions

### Objective

Automate the Linux user management and filesystem
permission configuration previously explored manually.

The playbook is designed to configure:

- A shared project group.
- Three Linux user accounts.
- Supplementary group memberships.
- Restricted sudo access.
- A shared project directory.
- An application status file.

### Target Configuration

| User | Supplementary Groups | Intended Access |
|---|---|---|
| tester | None | Normal user access |
| developer | project_team | Shared project access and restricted SSH status command |
| devops | sudo, project_team | Administrative and shared project access |

### Filesystem Configuration

```text
/opt/devops_lab/
│
│ Owner: devops
│ Group: project_team
│ Mode: 0770
│
└── app_status.txt
    Owner: devops
    Group: project_team
    Mode: 0660
```

### Playbook

File: users-permissions.yml

```yaml
---
- name: Configure Linux users, groups and permissions
  hosts: local
  become: true

  vars:
    project_group: project_team
    lab_directory: /opt/devops_lab

    lab_users:
      - name: tester
        groups: []

      - name: developer
        groups:
          - project_team

      - name: devops
        groups:
          - sudo
          - project_team

  tasks:
    - name: Create project group
      ansible.builtin.group:
        name: "{{ project_group }}"
        state: present

    - name: Create users and configure group memberships
      ansible.builtin.user:
        name: "{{ item.name }}"
        groups: "{{ item.groups }}"
        append: false
        shell: /bin/bash
        create_home: true
        state: present
      loop: "{{ lab_users }}"

    - name: Configure restricted sudo access for developer
      ansible.builtin.copy:
        dest: /etc/sudoers.d/developer_ssh
        content: |
          developer ALL=(root) /usr/bin/systemctl --no-pager status ssh
        owner: root
        group: root
        mode: '0440'
        validate: '/usr/sbin/visudo -cf %s'

    - name: Create lab directory
      ansible.builtin.file:
        path: "{{ lab_directory }}"
        state: directory
        owner: devops
        group: "{{ project_group }}"
        mode: '0770'

    - name: Create application status log
      ansible.builtin.copy:
        dest: "{{ lab_directory }}/app_status.txt"
        content: |
          INFO: Application starting
          INFO: Database connection initiated
          SUCCESS: Database connected
          ERROR: External service unavailable
          INFO: Retrying connection
          SUCCESS: Application running
        owner: devops
        group: "{{ project_group }}"
        mode: '0660'
```

### Understanding the User Loop

The lab_users variable contains a list of dictionaries.

```yaml
lab_users:
  - name: tester
    groups: []

  - name: developer
    groups:
      - project_team
```

The loop keyword iterates over each dictionary.

```yaml
loop: "{{ lab_users }}"
```

During each iteration, Ansible assigns the current
dictionary to the item variable.

```yaml
name: "{{ item.name }}"
groups: "{{ item.groups }}"
```

Execution flow:

```text
lab_users
    |
    ├── Iteration 1
    │   item.name = tester
    │   item.groups = []
    │
    ├── Iteration 2
    │   item.name = developer
    │   item.groups = [project_team]
    │
    └── Iteration 3
        item.name = devops
        item.groups = [sudo, project_team]
```

This avoids writing three separate user management tasks.

### Restricted Sudo Configuration

```text
developer ALL=(root) /usr/bin/systemctl --no-pager status ssh
```

| Component | Purpose |
|---|---|
| developer | User receiving permission |
| ALL | Host specification |
| (root) | Permitted target user |
| /usr/bin/systemctl | Authorized executable |
| --no-pager status ssh | Authorized command arguments |

The developer account is permitted to execute
the specified SSH service status command as root.

The --no-pager option prevents the command from
opening an interactive pager, reducing the risk
of privileged pager shell escapes.

The rule does not itself grant permission to restart,
stop or reconfigure the SSH service.

However, existing sudoers rules may independently
grant additional permissions.

### Sudoers Validation

```yaml
validate: '/usr/sbin/visudo -cf %s'
```

Ansible validates the candidate sudoers file before
installing it.

The %s placeholder represents the temporary candidate
file generated by Ansible.

### Execution

Using the configured Ansible environment:

```bash
ansible-playbook users-permissions.yml --syntax-check
```

```bash
ansible-playbook users-permissions.yml --check
```

```bash
ansible-playbook users-permissions.yml
```

Review existing user memberships before applying this
playbook because append: false can remove supplementary
groups that are not included in the desired configuration.

Check mode may not fully evaluate dependent tasks
when the required users or groups do not yet exist.

### Verify Users

```bash
id tester
id developer
id devops
```

### Verify Group

```bash
getent group project_team
```

### Verify Filesystem Permissions

```bash
ls -ld /opt/devops_lab
ls -l /opt/devops_lab/app_status.txt
```

Expected ownership and permissions:

```text
drwxrwx--- devops project_team /opt/devops_lab

-rw-rw---- devops project_team app_status.txt
```

### Verify Sudo Configuration

```bash
sudo visudo -c
```

Inspect effective sudo permissions:

```bash
sudo -l -U tester
sudo -l -U developer
sudo -l -U devops
```

### Verify Shared File Access

```bash
sudo -u developer cat /opt/devops_lab/app_status.txt
```

Expected result:

```text
INFO: Application starting
INFO: Database connection initiated
SUCCESS: Database connected
ERROR: External service unavailable
INFO: Retrying connection
SUCCESS: Application running
```

Test access using the tester account:

```bash
sudo -u tester cat /opt/devops_lab/app_status.txt
```

Expected result:

```text
Permission denied
```

These expected results assume no additional ACLs,
group memberships or privileged access mechanisms.

### Important Considerations

- The playbook targets only the local machine.
- Existing supplementary groups may be removed.
- Existing files with different content may be replaced.
- Newly created users are not assigned login passwords.
- Existing sudoers rules must be inspected separately.
- The playbook's execution and access test results
  must be verified before being recorded as successful.

## 18. Best Practices

- Use descriptive play and task names.
- Use fully qualified module names.
- Prefer dedicated modules over arbitrary commands.
- Use privilege escalation only when required.
- Use explicit desired states.
- Quote numeric permission modes.
- Validate sensitive configuration files before installation.
- Avoid unnecessary service restarts.
- Protect credentials using appropriate secret management.
- Use syntax checks and check mode before deployment.
- Verify actual system state after execution.
- Review destructive operations carefully.
- Design playbooks for repeatable execution.
- Keep reusable variables separate from implementation
  where appropriate.

## 19. Summary

This document covers the fundamental building blocks
of Ansible playbook-based automation:

- YAML data structures.
- Playbook and task structure.
- Module usage.
- Privilege escalation.
- Package management.
- Service management.
- File and directory management.
- Linux permission configuration.
- User and group management.
- Command execution.
- Basic iteration.
- Playbook execution and validation.
- Local and remote Nginx automation.
- User and permission automation.

The next stage introduces Ansible configuration,
variable management, inventory-specific settings
and encrypted credentials.