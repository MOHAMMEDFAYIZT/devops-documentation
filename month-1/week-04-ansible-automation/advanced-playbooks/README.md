# Ansible Advanced Playbooks

## 1. Introduction

Basic Ansible playbooks execute a predefined sequence
of tasks on managed hosts.

Advanced playbooks introduce mechanisms that allow
automation to adapt to different environments,
evaluate system conditions, process execution results
and recover from failures.

This document covers:

- Conditional execution.
- Operating system detection.
- Cross-platform package management.
- Loops.
- Registered variables.
- Filesystem inspection.
- Custom change and failure conditions.
- Blocks and error handling.
- Configuration rollback.
- Defensive variable checks.

## 2. Conditional Execution — when

The when keyword allows a task to execute only when
a specified condition evaluates to true.

### General Syntax

```yaml
- name: Task description
  module_name:
    argument: value
  when: condition
```

Execution flow:

```text
Evaluate condition
        |
        +--------------------+
        |                    |
       True                 False
        |                    |
   Execute task          Skip task
```

### Basic Example

```yaml
- name: Install Nginx
  ansible.builtin.apt:
    name: nginx
    state: present
  when: install_nginx
```

Variable:

```yaml
install_nginx: true
```

The task executes when install_nginx is true.

If the variable is false, the task is skipped.

### Important Syntax Rule

The when keyword already evaluates expressions.

Recommended:

```yaml
when: package_state == "present"
```

Avoid unnecessary Jinja2 expression delimiters:

```yaml
when: "{{ package_state == 'present' }}"
```

The same principle applies to changed_when and
failed_when.

## 3. Comparison and Logical Operators

Ansible conditions support comparison and logical
operators.

### Comparison Operators

| Operator | Meaning |
|---|---|
| == | Equal to |
| != | Not equal to |
| > | Greater than |
| < | Less than |
| >= | Greater than or equal to |
| <= | Less than or equal to |
| in | Membership |
| not in | Not a member |

Examples:

```yaml
when: package_state == "present"
```

```yaml
when: package_state != "absent"
```

```yaml
when: nginx_port | int > 1024
```

```yaml
when: ansible_facts['os_family'] in ["Debian", "RedHat"]
```

### Logical Operators

| Operator | Meaning |
|---|---|
| and | Both conditions must be true |
| or | At least one condition must be true |
| not | Reverse the Boolean result |

Example:

```yaml
when: package_state == "present" and enable_nginx
```

### Multiple Conditions Using a List

```yaml
when:
  - package_state != "absent"
  - ansible_facts['os_family'] == "Debian"
```

Multiple conditions in a when list are combined
using logical AND.

Equivalent expression:

```yaml
when: package_state != "absent" and ansible_facts['os_family'] == "Debian"
```

For logical OR, use an explicit expression:

```yaml
when: >
  ansible_facts['os_family'] == "Debian"
  or ansible_facts['os_family'] == "RedHat"
```

## 4. Operating System Detection Using Facts

Ansible can automatically gather information about
managed hosts before executing tasks.

```yaml
gather_facts: true
```

Fact gathering is enabled by default for normal plays.

### Relevant Operating System Facts

| Fact | Purpose |
|---|---|
| ansible_facts['os_family'] | Operating system family |
| ansible_facts['distribution'] | Linux distribution |
| ansible_facts['distribution_version'] | Distribution version |
| ansible_facts['distribution_major_version'] | Major distribution version |
| ansible_facts['pkg_mgr'] | Detected package manager |
| ansible_facts['service_mgr'] | Detected service manager |
| ansible_facts['architecture'] | System architecture |

### Example

```yaml
- name: Display operating system information
  ansible.builtin.debug:
    msg:
      - "OS family: {{ ansible_facts['os_family'] }}"
      - "Distribution: {{ ansible_facts['distribution'] }}"
      - "Package manager: {{ ansible_facts['pkg_mgr'] }}"
```

Typical Ubuntu output:

```text
OS family: Debian
Distribution: Ubuntu
Package manager: apt
```

### OS Family vs Distribution

The operating system family represents a broader
classification than the individual distribution.

| Distribution | OS Family | Common Package Manager |
|---|---|---|
| Ubuntu | Debian | apt |
| Debian | Debian | apt |
| Linux Mint | Debian | apt |
| Fedora | RedHat | dnf |
| Rocky Linux | RedHat | dnf |
| AlmaLinux | RedHat | dnf |
| Arch Linux | Archlinux | pacman |
| Alpine Linux | Alpine | apk |

The package manager may vary depending on the
distribution version and system configuration.

### Inspect Facts Using Ad-Hoc Commands

Display all gathered facts:

```bash
ansible local -m ansible.builtin.setup
```

Display operating system family:

```bash
ansible local -m ansible.builtin.setup \
  -a "filter=ansible_os_family"
```

Display distribution information:

```bash
ansible local -m ansible.builtin.setup \
  -a "filter=ansible_distribution*"
```

Display detected package manager:

```bash
ansible local -m ansible.builtin.setup \
  -a "filter=ansible_pkg_mgr"
```

The setup module gathers system facts.

Inside playbooks, these facts can be accessed through
the ansible_facts dictionary.

## 5. Cross-Platform Package Management

Different Linux distributions use different package
management systems.

For example:

```text
Ubuntu
   |
   └── apt

Fedora / Rocky Linux
   |
   └── dnf

Arch Linux
   |
   └── pacman

Alpine Linux
   |
   └── apk
```

A playbook using only the apt module cannot generally
manage packages on Red Hat-based systems.

There are two common approaches to cross-platform
package management:

- Use the generic package module.
- Use operating-system-specific modules with conditions.

## 6. Generic Package Module

The ansible.builtin.package module provides a common
interface for supported package managers.

### Example

```yaml
- name: Install Nginx
  ansible.builtin.package:
    name: nginx
    state: present
```

Conceptual execution:

```text
Ansible package module
          |
          v
Detect package manager
          |
          +-------------------+
          |                   |
         apt                 dnf
          |                   |
     Ubuntu host        Red Hat host
```

The package module delegates package operations
to the appropriate supported package manager.

### Advantages

- Reduces operating-system-specific tasks.
- Simplifies playbooks.
- Improves portability.
- Provides a common package management interface.

### Limitations

The package module does not automatically translate
package names between distributions.

For example, the Apache HTTP Server package is
commonly named:

| OS Family | Package Name |
|---|---|
| Debian | apache2 |
| RedHat | httpd |

The generic package module also does not provide
a universal implementation of every package-manager-
specific option.

Arguments supported by apt may not be supported by
dnf or another package manager.

### Package Name Mapping

A dictionary can map operating system families to
their corresponding package names.

```yaml
vars:
  apache_packages:
    Debian: apache2
    RedHat: httpd
```

Task:

```yaml
- name: Install Apache
  ansible.builtin.package:
    name: "{{ apache_packages[ansible_facts['os_family']] }}"
    state: present
```

On Ubuntu:

```text
apache_packages['Debian'] = apache2
```

On Rocky Linux:

```text
apache_packages['RedHat'] = httpd
```

This approach assumes the detected operating system
family exists in the dictionary.

An unsupported family should be handled explicitly
when required.

## 7. Operating-System-Specific Package Modules

Our Nginx automation uses separate package tasks
for Debian and Red Hat systems.

This allows package-manager-specific options to
be configured explicitly.

### Debian-Based Systems

```yaml
- name: Install Nginx on Debian systems
  ansible.builtin.apt:
    name: nginx
    state: "{{ package_state }}"
    update_cache: true
    cache_valid_time: 3600
  when: ansible_facts['os_family'] == "Debian"
```

### Red Hat-Based Systems

```yaml
- name: Install Nginx on Red Hat systems
  ansible.builtin.dnf:
    name: nginx
    state: "{{ package_state }}"
    update_cache: true
  when: ansible_facts['os_family'] == "RedHat"
```

### Execution Behaviour

For an Ubuntu host:

```text
Debian package task  : Executed
Red Hat package task : Skipped
```

For a Red Hat-based host:

```text
Debian package task  : Skipped
Red Hat package task : Executed
```

Each host evaluates its own operating system facts.

Therefore, a single playbook can contain different
execution paths for different managed machines.

### Important Distinction

The when keyword does not select a package manager.

It determines whether a particular task should execute.

The apt or dnf module performs the actual package
management operation.

## 8. Fallback Package Management

Our implementation includes a fallback task for
operating system families other than Debian and RedHat.

```yaml
- name: Install Nginx on other systems
  ansible.builtin.package:
    name: "{{ custom_package | default('nginx') }}"
    use: "{{ custom_manager | default('auto') }}"
    state: "{{ package_state }}"
  when: ansible_facts['os_family'] not in ["Debian", "RedHat"]
```

### Understanding the Arguments

| Argument | Purpose |
|---|---|
| name | Package name |
| use | Package manager module selection |
| state | Desired package state |

### Default Package Name

```yaml
name: "{{ custom_package | default('nginx') }}"
```

If custom_package is undefined, nginx is used.

### Default Package Manager

```yaml
use: "{{ custom_manager | default('auto') }}"
```

If custom_manager is undefined, Ansible attempts
automatic package manager selection.

### Runtime Customization

```bash
ansible-playbook deploy-nginx.yml \
  -e "custom_package=nginx custom_manager=community.general.pacman"
```

This example requires the corresponding collection,
module and package manager to be available.

The custom variables affect the fallback task only.

They do not override the package names or managers
used in the Debian and Red Hat tasks.

### Complete Package Selection Flow

```text
Gather operating system facts
             |
             v
     OS family = Debian?
             |
       +-----+-----+
       |           |
      Yes          No
       |           |
      apt          v
             OS family = RedHat?
                   |
             +-----+-----+
             |           |
            Yes          No
             |           |
            dnf      Generic package
                         |
                         v
                 Automatic or custom
                  package manager
```

### Production Consideration

Successful package installation does not guarantee
complete application compatibility.

Other operating-system-specific differences may
include:

- Configuration file paths.
- Service names.
- Repository availability.
- Firewall configuration.
- SELinux policies.
- Package dependencies.
- Default application settings.

Our fallback provides flexibility for package
installation, but it does not make the entire
Nginx deployment universally compatible.

## 9. Explicitly Rejecting Unsupported Systems

An alternative to automatic fallback is to stop
execution when an unsupported system is detected.

```yaml
- name: Reject unsupported operating systems
  ansible.builtin.fail:
    msg: >-
      Unsupported operating system family:
      {{ ansible_facts['os_family'] }}
  when: ansible_facts['os_family'] not in ["Debian", "RedHat"]
```

### Fallback vs Fail-Fast

| Approach | Behaviour |
|---|---|
| Generic fallback | Attempts package management on additional systems |
| Fail-fast | Stops execution on unsupported systems |

Fallback is useful for flexible learning environments
and carefully designed portable automation.

Fail-fast is often preferable when production
deployments are supported only on specific,
previously tested operating systems.

Our learning project retains the generic fallback.

## 10. Dynamic Package States

Package states can be controlled through variables.

```yaml
vars:
  package_state: present
```

Task:

```yaml
- name: Manage Nginx package
  ansible.builtin.package:
    name: nginx
    state: "{{ package_state }}"
```

### Default Execution

```bash
ansible-playbook deploy-nginx.yml
```

Effective package state:

```text
present
```

### Request an Upgrade

```bash
ansible-playbook deploy-nginx.yml \
  -e "package_state=latest"
```

Effective package state:

```text
latest
```

### Package Removal

The package_state variable can technically be set
to absent.

However, this must be used carefully.

Our existing EmployeeHub application also depends
on Nginx.

Removing the Nginx package could interrupt that
application.

The current deployment playbook is not a complete
application-specific uninstallation procedure.

Package removal does not automatically remove every
custom configuration file or application resource.

### Conditional Configuration

Configuration tasks should not execute after
requesting package removal.

```yaml
- name: Ensure Nginx is running
  ansible.builtin.service:
    name: nginx
    state: started
    enabled: true
  when: package_state != "absent"
```

This prevents Ansible from attempting to start
Nginx after requesting its removal.

## 11. Input Validation — assert

The assert module validates assumptions before
performing automation operations.

Example:

```yaml
- name: Validate package state
  ansible.builtin.assert:
    that:
      - package_state in ["present", "latest", "absent"]
    fail_msg: "Unsupported package state"
    success_msg: "Package state is valid"
```

### Validate Nginx Port

```yaml
- name: Validate Nginx port
  ansible.builtin.assert:
    that:
      - nginx_port | int >= 1
      - nginx_port | int <= 65535
    fail_msg: "Nginx port must be between 1 and 65535"
```

This checks the numeric range of the converted port.

It does not verify that the port is available or
that another application is not already using it.

### assert vs fail

| Module | Purpose |
|---|---|
| assert | Verify that specified conditions are true |
| fail | Explicitly terminate execution with an error |

Example using fail:

```yaml
- name: Reject invalid package state
  ansible.builtin.fail:
    msg: "Invalid package state"
  when: package_state not in ["present", "latest", "absent"]
```

Both approaches can be used for defensive automation.

The assert examples are additional reference
implementations and are not yet part of our
existing Nginx playbook.

## 12. Loops

Loops allow a task to execute repeatedly using
different input values.

Instead of writing multiple nearly identical tasks,
Ansible can iterate over a list.

### Basic Example

```yaml
- name: Create application directories
  ansible.builtin.file:
    path: "{{ item }}"
    state: directory
    mode: '0755'
  loop:
    - /opt/myapp
    - /opt/myapp/logs
    - /opt/myapp/config
```

The item variable represents the current loop value.

Execution flow:

```text
Iteration 1
item = /opt/myapp

Iteration 2
item = /opt/myapp/logs

Iteration 3
item = /opt/myapp/config
```

The file module executes once for each item.

### Loop Over a Variable

```yaml
vars:
  application_directories:
    - /opt/myapp
    - /opt/myapp/logs
    - /opt/myapp/config
```

Task:

```yaml
- name: Create application directories
  ansible.builtin.file:
    path: "{{ item }}"
    state: directory
    mode: '0755'
  loop: "{{ application_directories }}"
```

### Fixed Keywords vs User-Defined Values

| Component | Type |
|---|---|
| loop | Predefined Ansible keyword |
| item | Default Ansible loop variable |
| application_directories | User-defined variable |
| path | Argument of the file module |
| Directory paths | User-defined values |

## 13. Loop Over Dictionaries

Our user management playbook uses a list of dictionaries.

```yaml
vars:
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
```

Task:

```yaml
- name: Create users and configure group memberships
  ansible.builtin.user:
    name: "{{ item.name }}"
    groups: "{{ item.groups }}"
    append: false
    shell: /bin/bash
    create_home: true
    state: present
  loop: "{{ lab_users }}"
```

### Execution Flow

```text
lab_users
    |
    ├── Iteration 1
    │
    │   item:
    │     name: tester
    │     groups: []
    │
    ├── Iteration 2
    │
    │   item:
    │     name: developer
    │     groups:
    │       - project_team
    │
    └── Iteration 3
        item:
          name: devops
          groups:
            - sudo
            - project_team
```

During the second iteration:

```yaml
name: "{{ item.name }}"
groups: "{{ item.groups }}"
```

Evaluates to:

```yaml
name: developer
groups:
  - project_team
```

This allows multiple properties to be associated
with each loop item.

### Important Consideration

The project_team group must exist before the user
management task assigns users to it.

The append: false setting can remove supplementary
group memberships that are not included in the
specified list.

## 14. Loop Control

Ansible allows the default loop variable to be renamed.

```yaml
- name: Create users
  ansible.builtin.user:
    name: "{{ lab_user.name }}"
    groups: "{{ lab_user.groups }}"
    state: present
  loop: "{{ lab_users }}"
  loop_control:
    loop_var: lab_user
```

Here, lab_user replaces the default item variable.

This can improve readability and avoid variable
collisions in nested automation.

### Customize Loop Output

```yaml
- name: Create users
  ansible.builtin.user:
    name: "{{ item.name }}"
    state: present
  loop: "{{ lab_users }}"
  loop_control:
    label: "{{ item.name }}"
```

Instead of displaying the complete dictionary,
Ansible displays the selected label for each item.

The label option improves readability but does not
provide secret protection.

Use no_log for tasks that handle sensitive data.

### Loop with Conditional Execution

```yaml
- name: Create enabled application directories
  ansible.builtin.file:
    path: "{{ item.path }}"
    state: directory
  loop:
    - path: /opt/myapp/logs
      enabled: true

    - path: /opt/myapp/cache
      enabled: false

  when: item.enabled
```

The when condition is evaluated separately for
each loop item.

The logs directory is created.

The cache directory task iteration is skipped.

### Avoid Unnecessary Loops

Some modules accept a list directly.

Instead of:

```yaml
- name: Install packages
  ansible.builtin.apt:
    name: "{{ item }}"
    state: present
  loop:
    - nginx
    - curl
    - git
```

Prefer:

```yaml
- name: Install packages
  ansible.builtin.apt:
    name:
      - nginx
      - curl
      - git
    state: present
```

The second implementation allows the package manager
to process the requested packages together.

## 15. Registered Variables — register

The register keyword stores the result of a task
in a variable.

This allows subsequent tasks to inspect the result
and make decisions based on it.

### General Syntax

```yaml
- name: Execute operation
  module_name:
    argument: value
  register: result_variable
```

### Example

```yaml
- name: Get system hostname
  ansible.builtin.command: hostname
  register: hostname_result
  changed_when: false
```

The task result is stored in hostname_result.

Display the entire result:

```yaml
- name: Display command result
  ansible.builtin.debug:
    var: hostname_result
```

Display only standard output:

```yaml
- name: Display hostname
  ansible.builtin.debug:
    msg: "{{ hostname_result.stdout }}"
```

### Execution Flow

```text
Execute hostname command
          |
          v
Receive module result
          |
          v
register: hostname_result
          |
          v
Store result dictionary
          |
          v
Subsequent tasks inspect the result
```

### Example Result Structure

A command result may resemble:

```yaml
hostname_result:
  changed: false
  failed: false
  rc: 0
  stdout: TI-LAP-770
  stderr: ""
  stdout_lines:
    - TI-LAP-770
```

The exact result fields depend on the module and
execution outcome.

### Common Result Fields

| Field | Purpose |
|---|---|
| changed | Whether the task reported a change |
| failed | Whether the task failed |
| skipped | Whether the task was skipped |
| rc | Command return code, when available |
| stdout | Standard output, when available |
| stderr | Standard error, when available |
| stdout_lines | Standard output as a list |
| msg | Additional result or error information |

Not every module returns every field.

Inspect module documentation or actual execution
results before depending on a specific field.

### Host-Specific Results

Registered variables are associated with the host
on which the task executes.

If the same task runs on localhost and partner,
each host receives its own registered result.

Registered variables are normally available for
subsequent tasks during the current playbook run.

They are not automatically saved as persistent
configuration files.

## 16. Register with Loops

When a task uses both register and loop, the
registered result contains a results list.

```yaml
- name: Check application directories
  ansible.builtin.stat:
    path: "{{ item }}"
  loop:
    - /opt/myapp
    - /opt/myapp/logs
  register: directory_results
```

Conceptual result:

```yaml
directory_results:
  changed: false

  results:
    - item: /opt/myapp
      stat:
        exists: true

    - item: /opt/myapp/logs
      stat:
        exists: false
```

Each element contains the result of an individual
loop iteration.

Process the results:

```yaml
- name: Display directory existence
  ansible.builtin.debug:
    msg: "{{ item.item }} exists: {{ item.stat.exists }}"
  loop: "{{ directory_results.results }}"
```

Here:

- item refers to the current result dictionary.
- item.item contains the original loop value.
- item.stat.exists contains the filesystem check result.

This is different from registering a task without
a loop, where the module's result fields are
available directly.

## 17. Filesystem Inspection — stat

The stat module retrieves information about a file
or directory without intentionally modifying it.

It is conceptually similar to the Linux stat command.

### Basic Example

```yaml
- name: Check existing Nginx configuration
  ansible.builtin.stat:
    path: /etc/nginx/conf.d/ansible-demo.conf
  register: existing_config
```

The result is stored in existing_config.

### Example Result

If the configuration file exists:

```yaml
existing_config:
  changed: false
  stat:
    exists: true
    isreg: true
    isdir: false
    uid: 0
    gid: 0
    mode: "0644"
    pw_name: root
    gr_name: root
```

If the configuration file does not exist:

```yaml
existing_config:
  changed: false
  stat:
    exists: false
```

These are simplified examples.

Additional fields may be returned depending on
the file and module options.

### Common stat Fields

| Field | Purpose |
|---|---|
| exists | Whether the path exists |
| isreg | Whether the path is a regular file |
| isdir | Whether the path is a directory |
| islnk | Whether the path is a symbolic link |
| uid | Numeric user ID of the owner |
| gid | Numeric group ID of the group |
| pw_name | Owner username, when available |
| gr_name | Group name, when available |
| mode | File permission mode |
| size | File size in bytes |
| checksum | File content checksum, when calculated |

### Check Whether a File Exists

```yaml
- name: Display configuration status
  ansible.builtin.debug:
    msg: "Configuration already exists"
  when: existing_config.stat.exists
```

### Check Whether a File Is Missing

```yaml
- name: Display missing configuration status
  ansible.builtin.debug:
    msg: "Configuration does not exist"
  when: not existing_config.stat.exists
```

### Check File Type Safely

```yaml
when:
  - existing_config.stat.exists
  - existing_config.stat.isreg | default(false)
```

Some stat fields are unavailable when the path
does not exist.

Check existence before accessing dependent fields.

## 18. Using stat in Configuration Rollback

Our Nginx deployment checks the configuration
before modifying it.

```yaml
- name: Check existing configuration
  ansible.builtin.stat:
    path: "{{ nginx_config }}"
  register: existing_config
```

Variable:

```yaml
nginx_config: /etc/nginx/conf.d/ansible-demo.conf
```

The registered result records whether a previous
configuration existed and its original metadata.

This information becomes important if deployment
fails.

### Scenario A — Existing Configuration

```text
Before deployment:

ansible-demo.conf
    |
    └── Existing valid configuration
```

If the new configuration is invalid, restore the
previous configuration from its backup.

### Scenario B — First Deployment

```text
Before deployment:

ansible-demo.conf does not exist
```

If the newly created configuration is invalid,
remove it.

There is no previous configuration file to restore.

### Why stat Is Required

The rollback procedure must distinguish between:

- Replacing an existing configuration.
- Creating a new configuration.

Without this distinction, rollback could attempt
to restore a backup that does not exist or
incorrectly remove an existing configuration.

## 19. Custom Change Reporting — changed_when

Ansible reports task execution using statuses
such as ok and changed.

Some modules can automatically determine whether
the desired system state has changed.

For example:

```yaml
ansible.builtin.apt:
  name: nginx
  state: present
```

If Nginx is already installed, the task normally
reports ok.

However, the command module cannot generally
determine whether an arbitrary command modified
the system.

### Example

```yaml
- name: Validate Nginx configuration
  ansible.builtin.command: nginx -t
```

The command validates configuration without
intentionally modifying it.

Nevertheless, a successfully executed command task
normally reports changed.

### Correct Change Reporting

```yaml
- name: Validate Nginx configuration
  ansible.builtin.command: nginx -t
  changed_when: false
```

This tells Ansible that the task should not
report a change.

### What changed_when Does

```text
Execute command
      |
      v
Receive command result
      |
      v
Evaluate changed_when
      |
      v
Report ok or changed
```

### What changed_when Does Not Do

It does not:

- Prevent the command from executing.
- Make a modifying command read-only.
- Undo changes performed by the command.
- Suppress command failures.
- Automatically make an operation idempotent.

It controls Ansible's reported change status.

### Conditional Change Reporting

```yaml
- name: Execute application update
  ansible.builtin.command: /opt/myapp/update.sh
  register: update_result
  changed_when: "'UPDATED' in update_result.stdout_lines"
```

This assumes the update script prints UPDATED
as a complete output line only when it actually
modifies the application.

The reported change status depends on the script's
output contract.

### Relationship with Handlers

A task can notify a handler when it reports changed.

Therefore, incorrect changed_when conditions can
cause unnecessary service reloads or prevent
required reloads.

Change reporting should accurately represent the
operation's behaviour.

## 20. Custom Failure Reporting — failed_when

Ansible modules report failures based on their
execution results.

For command and shell tasks, a non-zero return
code normally indicates failure.

The failed_when keyword allows custom failure
conditions to be defined.

### Basic Example

```yaml
- name: Run application health check
  ansible.builtin.command: /opt/myapp/health-check.sh
  register: health_result
  changed_when: false
  failed_when: health_result.rc != 0
```

The rc field represents the command's return code.

Common convention:

```text
0       = Successful execution
Nonzero = Error or another command-specific condition
```

The meaning of individual return codes depends
on the executed program.

### Validate Command Output

```yaml
- name: Verify application health
  ansible.builtin.command: /opt/myapp/health-check.sh
  register: health_result
  changed_when: false
  failed_when: >
    health_result.rc != 0
    or 'HEALTHY' not in health_result.stdout_lines
```

The task fails if:

- The command returns a non-zero exit code.
- The expected HEALTHY output line is missing.

This example assumes the health-check script uses
that exact output format.

### Multiple Failure Conditions

```yaml
failed_when:
  - health_result.rc != 0
  - "'ERROR' in health_result.stderr"
```

A list of failed_when conditions uses logical AND.

Both conditions must be true for the custom failure
condition to evaluate to true.

To fail when either condition is true:

```yaml
failed_when: >
  health_result.rc != 0
  or 'ERROR' in health_result.stderr
```

### Accept Specific Non-Zero Return Codes

Some commands use non-zero return codes for
expected outcomes.

For example, grep commonly returns:

| Return Code | Meaning |
|---|---|
| 0 | Match found |
| 1 | No match found |
| 2 | Error |

Example:

```yaml
- name: Search application log
  ansible.builtin.command:
    argv:
      - grep
      - ERROR
      - /opt/myapp/application.log
  register: grep_result
  changed_when: false
  failed_when: grep_result.rc not in [0, 1]
```

Both match found and no match found are accepted.

Actual command errors still fail the task.

### changed_when vs failed_when

| Keyword | Controls |
|---|---|
| changed_when | Whether a task reports a change |
| failed_when | Whether a task reports failure |

These are independent execution result conditions.

## 21. Default Failure Behaviour

Ansible normally stops executing subsequent tasks
on a host when a task fails.

Consider:

```yaml
tasks:
  - name: Install application
    ansible.builtin.package:
      name: myapp
      state: present

  - name: Configure application
    ansible.builtin.copy:
      src: app.conf
      dest: /etc/myapp/app.conf

  - name: Start application
    ansible.builtin.service:
      name: myapp
      state: started
```

If package installation fails:

```text
Install application   : FAILED
Configure application : Not executed on failed host
Start application     : Not executed on failed host
```

This prevents dependent tasks from continuing
after an unsuccessful prerequisite.

Other managed hosts can normally continue their
execution independently.

## 22. Ignoring Task Errors

The ignore_errors keyword allows execution to
continue after a task returns a failed result.

```yaml
- name: Run optional diagnostic command
  ansible.builtin.command: /opt/myapp/diagnostics.sh
  register: diagnostic_result
  changed_when: false
  ignore_errors: true
```

If the diagnostic command fails, Ansible can
continue to subsequent tasks.

### Important Limitations

ignore_errors does not handle every possible
execution problem.

For example, unreachable hosts and invalid task
definitions require different handling.

### When to Use

Suitable situations include optional diagnostics
or non-critical operations where failure is expected
and explicitly acceptable.

Avoid using ignore_errors to hide critical failures
such as:

- Failed package installation.
- Invalid application configuration.
- Database migration failure.
- Failed service startup.
- Failed backup restoration.

Ignoring a critical failure can leave the system
in an inconsistent state.

### ignore_errors vs failed_when

```yaml
ignore_errors: true
```

The task can still be reported as failed, but
execution is allowed to continue.

```yaml
failed_when: false
```

The custom failure condition suppresses normal
module-result failure classification.

Neither approach performs rollback.

## 23. Blocks

A block groups multiple tasks into a logical unit.

### General Syntax

```yaml
- name: Configure application
  block:
    - name: Task one
      module_name:
        argument: value

    - name: Task two
      module_name:
        argument: value
```

The block itself is not a module.

It is a structural Ansible keyword used to group
tasks and apply shared execution directives.

### Shared Privilege Escalation

```yaml
- name: Perform privileged configuration
  become: true
  block:
    - name: Install Nginx
      ansible.builtin.apt:
        name: nginx
        state: present

    - name: Start Nginx
      ansible.builtin.service:
        name: nginx
        state: started
```

The tasks inherit the block's privilege escalation
directive unless overridden.

### Shared Conditional Execution

```yaml
- name: Configure Nginx
  when: package_state != "absent"
  block:
    - name: Ensure Nginx is running
      ansible.builtin.service:
        name: nginx
        state: started

    - name: Validate Nginx configuration
      ansible.builtin.command: nginx -t
      changed_when: false
```

Both tasks inherit the when condition.

If package_state is absent, the tasks are skipped.

### Important Behaviour

A block-level when condition is inherited and
evaluated for the tasks inside the block.

It is not necessarily evaluated only once before
entering the block.

This matters if a task modifies a variable used
by the condition.

Blocks do not directly support loop in the same
way individual tasks do.

For repeated groups of tasks, include_tasks with
a loop is a common design.

## 24. Error Handling — block, rescue and always

Ansible supports structured error handling using
block, rescue and always.

These mechanisms are conceptually similar to
try, except and finally in Python.

### General Syntax

```yaml
- name: Perform deployment
  block:
    - name: Main operation
      module_name:
        argument: value

  rescue:
    - name: Recovery operation
      module_name:
        argument: value

  always:
    - name: Final operation
      module_name:
        argument: value
```

### Execution Flow

```text
              Start block
                   |
                   v
             Execute tasks
                   |
          +--------+--------+
          |                 |
       Success            Failure
          |                 |
          |                 v
          |            Execute rescue
          |                 |
          +--------+--------+
                   |
                   v
             Execute always
                   |
                   v
                  End
```

### block

Contains the main automation operations.

### rescue

Contains recovery operations that execute when
a task in the associated block returns a failed
result.

### always

Contains tasks intended to execute after the block
and any applicable rescue tasks.

These can be used for cleanup, reporting or
other final operations.

### Important Limitations

Blocks do not behave as universal exception
handlers for every Ansible error.

For example:

- Unreachable hosts do not trigger normal rescue handling.
- Invalid task definitions do not trigger normal rescue handling.
- Some handler failures require separate consideration.
- Recovery tasks can also fail.
- Execution may be interrupted externally.

Ansible does not automatically undo previous
successful operations when a later task fails.

Rollback operations must be explicitly implemented.

## 25. Understanding rescue

Consider a configuration deployment:

```yaml
- name: Deploy application configuration
  block:
    - name: Copy configuration
      ansible.builtin.copy:
        src: app.conf
        dest: /etc/myapp/app.conf

    - name: Validate configuration
      ansible.builtin.command: /opt/myapp/validate.sh
      changed_when: false

  rescue:
    - name: Report deployment failure
      ansible.builtin.debug:
        msg: "Configuration deployment failed"
```

If the validation command fails, Ansible executes
the rescue section.

However, this rescue section only reports the
failure.

It does not restore the previous configuration.

### Successful Rescue Behaviour

If rescue tasks complete successfully, Ansible
can treat the original failure as rescued and
continue executing subsequent tasks.

Example execution summary:

```text
failed=0
rescued=1
```

This means an error occurred but was handled
by the rescue section.

It does not mean the original operation succeeded.

### Explicitly Fail After Recovery

Sometimes rollback succeeds, but the deployment
must still be reported as unsuccessful.

```yaml
rescue:
  - name: Restore previous configuration
    ansible.builtin.copy:
      src: /var/backups/app.conf
      dest: /etc/myapp/app.conf
      remote_src: true

  - name: Stop failed deployment
    ansible.builtin.fail:
      msg: "Deployment failed. Previous configuration restored."
```

The fail module deliberately marks the deployment
as failed after the recovery operation.

This is useful for CI/CD systems and operators
that must distinguish a successful deployment
from a successful rollback.

## 26. Understanding always

The always section is commonly used for operations
that should occur regardless of whether the main
block succeeds or requires rescue.

### Example

```yaml
- name: Perform application operation
  block:
    - name: Execute application task
      ansible.builtin.command: /opt/myapp/deploy.sh

  rescue:
    - name: Report failure
      ansible.builtin.debug:
        msg: "Application operation failed"

  always:
    - name: Report completion
      ansible.builtin.debug:
        msg: "Application operation finished"
```

### Typical Use Cases

- Remove temporary working files.
- Report operation completion.
- Release temporary resources.
- Collect diagnostic information.

### When always Should Not Be Used

Not every cleanup operation should execute after
a failed deployment.

For example:

```yaml
always:
  - name: Delete configuration backup
    ansible.builtin.file:
      path: "{{ nginx_backup }}"
      state: absent
```

This can be dangerous.

If rollback fails, the backup may be the only
remaining copy of the previous configuration.

Deleting it unconditionally can make manual
recovery more difficult.

### Our Design Decision

Our final Nginx implementation removes the backup
only after successful deployment.

The backup is retained when deployment fails.

This is why the final implementation does not
use always for backup deletion.

## 27. Configuration Backups

The copy and template modules support automatic
backup creation.

```yaml
backup: true
```

Example:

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
```

If an existing destination's contents are replaced,
Ansible can create a timestamped backup of the
previous file.

The backup is created on the managed host.

### Registered Template Result

A successful replacement may return a result
similar to:

```yaml
nginx_template:
  changed: true
  backup_file: /etc/nginx/conf.d/ansible-demo.conf.12345.2026-12-28@10:30:00~
```

The backup filename shown above is illustrative.

The actual path is generated by Ansible.

### Access the Backup Path

```yaml
"{{ nginx_template.backup_file }}"
```

The backup_file field is returned when the module
creates a backup.

It is not guaranteed to exist for every execution.

### When a Backup May Not Exist

- The destination file did not previously exist.
- The destination contents were unchanged.
- Only file metadata required modification.
- The task failed before producing a backup result.
- The task was skipped.

Therefore, backup_file must be checked before use.

## 28. Manual Backup vs Module-Managed Backup

Our initial rollback design used a manually defined
backup path.

```yaml
vars:
  nginx_config: /etc/nginx/conf.d/ansible-demo.conf
  nginx_backup: /etc/nginx/conf.d/ansible-demo.conf.bak
```

Manual backup task:

```yaml
- name: Back up existing configuration
  ansible.builtin.copy:
    src: "{{ nginx_config }}"
    dest: "{{ nginx_backup }}"
    remote_src: true
    mode: preserve
  when: existing_config.stat.exists
```

This copies the current configuration to a
predefined backup path.

### Limitations of the Initial Design

- The backup task may execute even when deployment
  does not require a content change.
- A fixed backup path can overwrite an earlier backup.
- Additional variables and tasks are required.
- A backup operation can fail before deployment begins.
- Unconditional cleanup can remove recovery data.

### Revised Design

```yaml
backup: true
register: nginx_template
```

Backup path:

```yaml
"{{ nginx_template.backup_file }}"
```

The template module manages backup creation and
returns the generated path when available.

### Comparison

| Feature | Manual Backup | Module-Managed Backup |
|---|---|---|
| Backup path | Explicitly defined | Generated by Ansible |
| Backup operation | Separate task | Integrated with file replacement |
| Fixed filename collision | Possible | Reduced by timestamped filenames |
| Backup on unchanged content | May occur | Normally not required |
| Result tracking | Separate implementation | Returned by module |
| Backup retention | Must be managed | Must still be managed |

### Why nginx_backup Was Removed

The original nginx_backup variable represented
a manually chosen backup destination.

After introducing backup: true, the actual backup
path is obtained from the registered module result.

Therefore, a separate fixed nginx_backup variable
is no longer required in the revised implementation.

The backup still exists when one is created.

Only the mechanism for creating and locating it
has changed.

## 29. Defensive Variable Checks

A variable or dictionary field may not exist in
every execution path.

For example:

```yaml
"{{ nginx_template.backup_file }}"
```

This expression can fail if nginx_template does
not exist or does not contain backup_file.

Ansible provides tests and filters for handling
these situations.

### is defined

```yaml
when: nginx_template is defined
```

Checks whether the variable exists.

### is not defined

```yaml
when: nginx_template is not defined
```

Checks whether the variable is undefined.

### Check a Nested Field

```yaml
when:
  - nginx_template is defined
  - nginx_template.backup_file is defined
```

The first condition checks the registered result.

The second checks whether the backup path is
available inside that result.

### Why Both Checks Are Useful

A recovery task should not assume that every
earlier operation completed successfully.

A failure may occur before the expected result
or nested field becomes available.

Explicit checks make the intended dependency
clear and prevent unsafe assumptions.

### default Filter

```yaml
when: nginx_template.changed | default(false)
```

If the changed field is undefined, false is used.

A more explicit defensive condition is:

```yaml
when:
  - nginx_template is defined
  - nginx_template.changed | default(false)
```

This is the condition used in our revised
rollback design.

### defined vs default

| Mechanism | Purpose |
|---|---|
| is defined | Test whether a value exists |
| is not defined | Test whether a value is missing |
| default(value) | Provide a fallback for an undefined value |

### Important Consideration

A fallback value should not hide an important
deployment error.

For example, a missing database password should
normally cause validation to fail rather than
silently using an insecure default password.

## 30. Testing Registered Task Results

Ansible provides tests for inspecting task outcomes.

Example:

```yaml
- name: Execute optional diagnostic
  ansible.builtin.command: /opt/myapp/diagnostics.sh
  register: diagnostic_result
  changed_when: false
  ignore_errors: true
```

### Check Success

```yaml
when: diagnostic_result is succeeded
```

### Check Failure

```yaml
when: diagnostic_result is failed
```

### Check Change Status

```yaml
when: diagnostic_result is changed
```

### Check Whether a Task Was Skipped

```yaml
when: diagnostic_result is skipped
```

These tests evaluate the registered task result.

They do not independently inspect the actual
application or system state.

For example, a successfully executed service
management task does not necessarily prove that
the application is responding correctly.

Independent health verification may still be needed.

## 31. Nested Blocks

Blocks can be nested to create separate logical
execution and recovery boundaries.

Our Nginx deployment uses an outer configuration
block and an inner deployment block.

### Conceptual Structure

```yaml
- name: Configure Nginx
  when: package_state != "absent"
  block:
    - name: Ensure service is running
      ...

    - name: Inspect existing configuration
      ...

    - name: Deploy and validate configuration
      block:
        - name: Generate configuration
          ...

        - name: Validate configuration
          ...

      rescue:
        - name: Restore previous configuration
          ...

        - name: Validate restored configuration
          ...

        - name: Stop deployment
          ...

    - name: Remove backup after successful deployment
      ...
```

The ellipses represent omitted implementation
details in this structural example.

### Why Nested Blocks Are Used

The outer block groups operations that should
execute only when Nginx is installed or retained.

The inner block contains operations that can
modify the configuration and may require rollback.

### Problem with an Overly Broad Rescue Section

Suppose all tasks are placed inside one block:

```text
Start service
     |
Inspect existing configuration
     |
Create backup
     |
Deploy configuration
     |
Validate configuration
```

If starting the service fails, the rescue section
may attempt to restore a configuration even though
no configuration modification has occurred.

Similarly, if filesystem inspection fails, the
expected stat result may not contain the fields
required for rollback.

### Revised Execution Boundary

```text
Ensure service is running
          |
          v
Inspect existing configuration
          |
          v
Enter deployment block
          |
          +--------------------------+
          |                          |
   Generate configuration       Deployment failure
          |                          |
   Validate configuration            v
          |                     Execute rollback
          v
   Complete deployment
```

The recovery section is associated with the
operations that actually deploy and validate
the configuration.

This reduces unnecessary recovery attempts when
earlier prerequisite operations fail.

## 32. Configuration Validation

Nginx provides a configuration validation command:

```bash
sudo nginx -t
```

Ansible implementation:

```yaml
- name: Validate Nginx configuration
  ansible.builtin.command: nginx -t
  changed_when: false
```

The command checks Nginx configuration syntax
and attempts to open referenced files.

If validation fails, it returns a non-zero
exit code.

Ansible treats that result as a task failure
under normal command module behaviour.

### Why Validation Is Required

Reloading a service with an invalid configuration
can cause deployment failures or service disruption.

The intended deployment sequence is:

```text
Generate configuration
          |
          v
Validate configuration
          |
     +----+----+
     |         |
   Valid     Invalid
     |         |
   Reload    Rollback
```

### Validation Before Installation

Some modules support validating a temporary
candidate file before replacing the destination.

Example:

```yaml
ansible.builtin.copy:
  dest: /etc/sudoers.d/developer_ssh
  content: |
    developer ALL=(root) /usr/bin/systemctl --no-pager status ssh
  validate: '/usr/sbin/visudo -cf %s'
```

The %s placeholder represents the temporary
candidate file.

### Validation After Installation

Our Nginx template is a server configuration
fragment stored under:

```text
/etc/nginx/conf.d/ansible-demo.conf
```

It is included by the main Nginx configuration.

Running nginx -t validates the complete Nginx
configuration, including the deployed fragment.

Using nginx -t -c directly against an isolated
server fragment would not necessarily be valid,
because the -c option expects a main configuration
file rather than an arbitrary included fragment.

Therefore, our current implementation deploys
the fragment, validates the complete configuration
and performs rollback if validation fails.

### Limitation

There is a temporary period during which an invalid
configuration may exist on disk before rollback.

A separate reload or restart during that period
could encounter the invalid configuration.

More advanced production implementations can use
staged configuration validation and deployment
coordination to reduce this risk.

## 33. Configuration Rollback

Rollback restores the previous configuration state
after an unsuccessful deployment.

Our implementation handles two main scenarios.

### Scenario A — Restore an Existing Configuration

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

### Understanding Each Argument

| Argument | Purpose |
|---|---|
| src | Path of the generated backup |
| dest | Original configuration path |
| remote_src | Source exists on the managed host |
| owner | Restore original numeric owner ID |
| group | Restore original numeric group ID |
| mode | Restore original permission mode |

### Why remote_src Is Required

Both the backup and original configuration are
located on the managed machine.

```text
Managed Host
│
├── ansible-demo.conf
│
└── ansible-demo.conf.<timestamp>~
```

Without remote_src: true, the copy module would
normally look for the source on the control node.

### Why Original Metadata Is Restored

The stat module recorded the original file's
ownership and permission mode before deployment.

```yaml
owner: "{{ existing_config.stat.uid }}"
group: "{{ existing_config.stat.gid }}"
mode: "{{ existing_config.stat.mode }}"
```

This restores the recorded ownership and permissions
along with the previous file contents.

It does not necessarily restore every possible
filesystem attribute, such as extended ACLs,
security labels or original timestamps.

### Scenario B — Remove a Newly Created Configuration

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

If the configuration did not exist before deployment,
there is no previous file to restore.

Removing the newly created configuration attempts
to return the filesystem to its previous state.

### Rollback Decision Flow

```text
Deployment failed
        |
        v
Did configuration exist before deployment?
        |
   +----+----+
   |         |
  Yes        No
   |         |
   v         v
Backup     Was a new file
available? successfully created?
   |         |
   v         v
Restore    Remove newly
backup     created file
   |         |
   +----+----+
        |
        v
Validate resulting configuration
        |
        v
Reload service when appropriate
        |
        v
Report deployment failure
```

If a required backup is unavailable, restoration
cannot be guaranteed.

The current implementation must not be interpreted
as a complete transactional rollback mechanism.

## 34. Validate After Rollback

Restoring a configuration file does not automatically
prove that the resulting complete Nginx configuration
is valid.

Therefore, our recovery section validates it again.

```yaml
- name: Validate configuration after rollback
  ansible.builtin.command: nginx -t
  changed_when: false
```

If this validation fails, the recovery process
also fails.

This prevents Ansible from treating an invalid
restored configuration as a successful recovery.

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

The reload is requested when the deployment task
reported a change.

This attempts to ensure the running service uses
the restored valid configuration.

The condition reflects the template task's reported
change status rather than independently proving
that restoration occurred.

## 35. Explicit Deployment Failure After Rollback

The final recovery task deliberately fails the
deployment.

```yaml
- name: Stop deployment
  ansible.builtin.fail:
    msg: >-
      Nginx deployment failed.
      Rollback attempted.
      Check Nginx configuration and service status.
```

### Why This Is Required

Consider the following sequence:

```text
Deploy new configuration
          |
          v
Validation fails
          |
          v
Restore previous configuration
          |
          v
Rollback succeeds
```

The previous configuration may be restored
successfully.

However, the requested new deployment did not
succeed.

Without an explicit failure, Ansible may report
the original error as rescued and continue
executing later tasks.

The fail module ensures the deployment remains
classified as unsuccessful.

### Deployment Success vs Recovery Success

| Situation | Deployment Result |
|---|---|
| New configuration deployed successfully | Success |
| New configuration invalid, rollback successful | Failure |
| New configuration invalid, rollback unsuccessful | Failure |

The objective of rollback is to recover the
previous system state, not to convert an unsuccessful
deployment into a successful one.

## 36. Backup Cleanup After Successful Deployment

Our final design places backup cleanup after the
inner deployment and recovery block.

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
Reload Nginx
          |
          v
Remove temporary backup
```

### Failed Deployment

```text
Generate configuration
          |
          v
Validation or deployment failure
          |
          v
Attempt rollback
          |
          v
Explicitly fail deployment
          |
          v
Backup cleanup is not reached
```

The backup remains available for manual inspection
or additional recovery.

### Why Cleanup Is Outside always

The backup may still be required when recovery
fails or requires manual intervention.

Removing it unconditionally would reduce the
available recovery options.

### Backup Retention Consideration

The current implementation treats module-generated
backups as temporary rollback resources.

It is not a long-term configuration backup system.

Production environments may require separate
retention policies, version-controlled configuration
and protected backup storage.

## 37. Handler Execution Within Advanced Playbooks

Our Nginx deployment uses a handler to reload
the service after a configuration change.

Template task:

```yaml
notify: Reload Nginx
```

Handler:

```yaml
handlers:
  - name: Reload Nginx
    ansible.builtin.service:
      name: nginx
      state: reloaded
```

Normally, notified handlers execute at defined
handler execution points.

Our deployment explicitly requests earlier handler
execution:

```yaml
- name: Execute notified handlers
  ansible.builtin.meta: flush_handlers
```

### Intended Execution Order

```text
Deploy configuration
          |
          v
Notify reload handler if changed
          |
          v
Validate configuration
          |
          v
Flush notified handlers
          |
          v
Remove temporary backup
```

This ensures backup cleanup occurs after the
intended configuration validation and reload
operations have completed.

### Important Limitations

flush_handlers executes pending notified handlers,
not exclusively the Nginx handler.

Additionally, handler failures should not be
assumed to behave exactly like ordinary task
failures inside a block.

Our current implementation uses handlers to
demonstrate notification and handler execution.

If strict rollback behaviour is required for
reload failures, an explicit reload task inside
the protected deployment block is a clearer
alternative.

Example:

```yaml
- name: Reload Nginx after successful validation
  ansible.builtin.service:
    name: nginx
    state: reloaded
  when: nginx_template.changed | default(false)
```

This makes reload an ordinary task within the
deployment block.

It is an alternative design, not an additional
reload task that should be combined unnecessarily
with the existing handler.

Handlers and Jinja2 templates are covered in
detail in the next document.

## 38. Idempotency in Advanced Playbooks

Idempotency means repeated execution converges
towards the same desired system state without
unnecessary modifications.

### Idempotent Package Management

```yaml
ansible.builtin.package:
  name: nginx
  state: present
```

If Nginx is already installed, no installation
change is required.

### Idempotent Service Management

```yaml
ansible.builtin.service:
  name: nginx
  state: started
  enabled: true
```

If the service is already running and enabled,
no service state change is required.

### Idempotent Configuration Deployment

```yaml
ansible.builtin.template:
  src: templates/nginx.conf.j2
  dest: "{{ nginx_config }}"
  owner: root
  group: root
  mode: '0644'
```

If the generated content and required metadata
already match the destination, no replacement
is normally required.

### Validation Without False Change Reporting

```yaml
ansible.builtin.command: nginx -t
changed_when: false
```

The validation still executes, but it does not
incorrectly report a configuration modification.

### Conditional Service Reload

```yaml
notify: Reload Nginx
```

The handler is notified only when the corresponding
task reports a change.

### Operations That Can Report Changes

Even when the application configuration is
unchanged, other operations may report changes.

Examples:

- Package cache refresh.
- Package upgrades.
- Temporary backup creation or removal.
- Explicit service reloads.
- Commands without accurate change reporting.

Therefore, changed=0 is useful evidence of a
stable execution but is not the only definition
of idempotency.

The desired system state and actual side effects
must also be considered.

## 39. Troubleshooting Advanced Playbooks

### Undefined Variable

Possible error:

```text
'variable_name' is undefined
```

Check:

- Variable spelling.
- Variable scope.
- Inventory and variable file loading.
- Whether the task producing the variable executed.
- Whether the expected result field exists.

Use appropriate defensive checks:

```yaml
when:
  - nginx_template is defined
  - nginx_template.backup_file is defined
```

### Task Skipped Unexpectedly

Inspect the condition and relevant variables.

```yaml
- name: Inspect deployment conditions
  ansible.builtin.debug:
    msg:
      - "OS family: {{ ansible_facts['os_family'] }}"
      - "Package state: {{ package_state }}"
```

Check the when expression against the actual
variable values.

### Incorrect Package Manager

Inspect the detected package manager:

```bash
ansible local -m ansible.builtin.setup \
  -a "filter=ansible_pkg_mgr"
```

Check whether the appropriate package module
and required dependencies are available.

### Backup File Undefined

A missing backup_file field does not necessarily
indicate a failure.

Possible reasons:

- The destination did not previously exist.
- The file contents were unchanged.
- No backup was required.
- The task failed before backup information
  was returned.

Inspect the registered result carefully.

Avoid displaying it if it contains sensitive data.

### Configuration Validation Failure

Run:

```bash
sudo nginx -t
```

Inspect the reported configuration file and
error message.

Check service status:

```bash
systemctl status nginx --no-pager
```

Inspect recent service logs:

```bash
sudo journalctl -u nginx -n 50 --no-pager
```

### Recovery Failure

Check:

- Whether the backup exists.
- Whether the backup path is correct.
- Whether the original file metadata is available.
- Whether Ansible has sufficient permissions.
- Whether the complete restored configuration is valid.

Do not delete recovery backups until the system
state has been verified.

## 40. Practical Verification Strategy

Advanced automation should be tested across
different execution scenarios.

### Test 1 — Syntax Validation

```bash
ansible-playbook deploy-nginx.yml --syntax-check
```

This verifies playbook syntax.

It does not verify application compatibility
or successful runtime execution.

### Test 2 — Verify Target Hosts

```bash
ansible-playbook deploy-nginx.yml \
  -e "target_hosts=all" \
  --list-hosts
```

Confirm the intended machines are selected.

### Test 3 — Normal Local Deployment

```bash
ansible-playbook deploy-nginx.yml
```

The local group is the default target.

### Test 4 — Verify Configuration

```bash
sudo nginx -t
```

### Test 5 — Verify Service

```bash
systemctl is-active nginx
systemctl is-enabled nginx
```

### Test 6 — Verify HTTP Response

```bash
curl --fail http://localhost:8085/
```

Expected response:

```text
Welcome to localhost
```

This assumes the template uses inventory_hostname
and the local inventory identifier is localhost.

### Test 7 — Repeat Deployment

```bash
ansible-playbook deploy-nginx.yml
```

Inspect whether unnecessary configuration changes
or service reloads occur.

### Test 8 — Existing Configuration Rollback

In a controlled test environment:

1. Deploy a valid configuration.
2. Confirm that the application responds correctly.
3. Preserve a separate known-good configuration.
4. Introduce an intentional validation failure.
5. Execute the deployment.
6. Confirm that deployment reports failure.
7. Verify the previous configuration was restored.
8. Validate Nginx configuration again.
9. Verify the original HTTP response.
10. Restore the valid source template.

### Test 9 — First Deployment Rollback

In an isolated test environment where the target
configuration does not already exist:

1. Introduce an intentional configuration error.
2. Execute the deployment.
3. Confirm that deployment reports failure.
4. Verify the newly created invalid file was removed.
5. Validate the remaining Nginx configuration.
6. Restore the valid source template.

### Test 10 — Cross-Platform Execution

Test the relevant package management paths on
actual supported operating systems.

For example:

- Ubuntu for the Debian branch.
- Fedora or Rocky Linux for the RedHat branch.
- Another supported distribution for the fallback.

Our current laptops are Ubuntu-based.

Therefore, successful execution on both laptops
does not verify the Red Hat or generic fallback
execution paths.

### Safety Consideration

Our local Nginx instance also serves EmployeeHub.

Intentional configuration failure testing should
preferably be performed on an isolated instance,
virtual machine or dedicated test host.

Even though the demonstration configuration uses
port 8085, it shares the main Nginx configuration
and service with the existing application.

A different listening port does not provide
complete service isolation.

## 41. Current Implementation Status

| Feature | Status |
|---|---|
| Basic local Nginx automation | Verified |
| Basic remote Nginx automation | Verified |
| Host-specific sudo credentials | Verified |
| Ansible configuration file | Configured |
| Dynamic host selection | Implemented |
| Debian package management | Implemented |
| Red Hat package management | Implemented, not independently tested |
| Generic package fallback | Implemented, not independently tested |
| Runtime package state selection | Implemented |
| Jinja2 configuration deployment | Implemented |
| Conditional configuration block | Implemented |
| Existing configuration inspection | Implemented |
| Module-managed backup creation | Implemented |
| Configuration validation | Implemented |
| Nested recovery block | Implemented |
| Existing configuration restoration | Implemented, rollback test pending |
| Newly created configuration removal | Implemented, rollback test pending |
| Backup cleanup after success | Implemented |
| Handler failure recovery | Known limitation |
| assert-based input validation | Reference example |

Implementation status indicates that the relevant
automation logic has been developed.

It does not imply that every execution path has
been practically verified.

## 42. Best Practices

- Use facts instead of manually assuming operating
  system properties.
- Prefer generic modules when they provide all
  required functionality.
- Use operating-system-specific modules when
  platform-specific options are required.
- Validate critical deployment parameters.
- Avoid unnecessary package upgrades.
- Use loops to reduce repetitive tasks.
- Prefer direct list arguments when supported
  by the module.
- Inspect registered results before accessing
  module-specific fields.
- Use stat before modifying important files.
- Report changes accurately using changed_when.
- Define custom failure conditions only when
  necessary.
- Avoid ignoring critical deployment failures.
- Use blocks to group related operations.
- Keep rollback boundaries focused on operations
  that actually modify system state.
- Preserve recovery backups when deployment fails.
- Validate configuration before reloading services.
- Validate restored configuration after rollback.
- Explicitly report unsuccessful deployments.
- Verify actual system behaviour independently.
- Test failure scenarios in isolated environments.
- Distinguish implemented functionality from
  practically verified functionality.

## 43. Summary

This document introduces the mechanisms required
to develop adaptive and defensive Ansible playbooks.

| Mechanism | Purpose |
|---|---|
| when | Conditional task execution |
| ansible_facts | Inspect managed host properties |
| package | Generic package management |
| apt / dnf | Platform-specific package management |
| assert | Validate assumptions and inputs |
| loop | Repeat tasks using different values |
| register | Store task execution results |
| stat | Inspect filesystem state |
| changed_when | Customize change reporting |
| failed_when | Customize failure reporting |
| ignore_errors | Continue after selected failures |
| block | Group related tasks |
| rescue | Execute recovery operations |
| always | Execute final operations |
| backup | Preserve previous file contents |
| is defined | Check variable availability |
| default | Provide fallback values |
| fail | Explicitly terminate unsuccessful operations |

### Overall Mental Model

```text
Gather system information
          |
          v
Evaluate conditions
          |
          v
Select appropriate operations
          |
          v
Inspect existing system state
          |
          v
Apply required changes
          |
          v
Validate resulting state
          |
     +----+----+
     |         |
   Success   Failure
     |         |
   Finalize  Attempt recovery
     |         |
     v         v
   Report    Report unsuccessful
   success   deployment
```

Advanced Ansible automation is not simply about
executing commands remotely.

It is about understanding the current system state,
applying the required changes, validating the
result and handling failures predictably.

The next document covers Jinja2 templates,
notifications, handlers and controlled service
reloads in greater detail.