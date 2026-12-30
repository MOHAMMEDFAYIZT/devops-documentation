# Ansible Configuration and Variables

## 1. Ansible Configuration

Ansible provides a configuration file named ansible.cfg
for controlling its default execution behaviour.

Without a configuration file, common execution options
must be supplied manually.

For example:

```bash
ansible-playbook -i inventory.ini nginx.yml \
  --vault-password-file ~/.config/ansible/vault-pass
```

With the appropriate configuration file:

```bash
ansible-playbook nginx.yml
```

Ansible automatically loads the configured inventory
and Vault password file.

### Configuration File Search Order

Ansible searches for its configuration file in the
following order:

| Priority | Location |
|---|---|
| 1 | Path specified by ANSIBLE_CONFIG environment variable |
| 2 | ansible.cfg in the current working directory |
| 3 | ~/.ansible.cfg |
| 4 | /etc/ansible/ansible.cfg |

Ansible uses the first applicable configuration file
it finds.

It does not merge all four configuration files.

For security reasons, Ansible does not automatically
load ansible.cfg from a world-writable current directory.

### Project-Level Configuration

Our working directory:

```bash
cd ~/ansible-lab
```

Create the configuration file:

```bash
vim ansible.cfg
```

Contents:

```ini
[defaults]
inventory = ./inventory.ini
vault_password_file = ~/.config/ansible/vault-pass
```

### Configuration Parameters

| Parameter | Purpose |
|---|---|
| [defaults] | General Ansible configuration section |
| inventory | Default inventory source |
| vault_password_file | Default Vault password file |

The section name and configuration parameter names
are predefined by Ansible.

The file paths are defined by the user.

### Additional Configuration Examples

```ini
[defaults]
inventory = ./inventory.ini
vault_password_file = ~/.config/ansible/vault-pass
forks = 10
timeout = 30
```

| Parameter | Purpose |
|---|---|
| forks | Maximum number of parallel worker processes |
| timeout | Default connection timeout in seconds |

These are additional configuration examples, not
necessarily settings applied in our current lab.

### Verify Active Configuration

```bash
ansible --version
```

The output includes the configuration file being used.

Example:

```text
config file = /home/mohammedfayizt/ansible-lab/ansible.cfg
```

Display effective configuration:

```bash
ansible-config dump
```

Display settings that differ from their defaults:

```bash
ansible-config dump --only-changed
```

Display the active configuration file:

```bash
ansible-config view
```

List supported configuration settings:

```bash
ansible-config list
```

### Working Directory Behaviour

Ansible is installed independently of the project directory.

The ansible-lab directory is simply a user-created
directory containing automation files.

For example:

```bash
cd ~/ansible-lab
ansible-playbook nginx.yml
```

Ansible can also be executed from another directory:

```bash
ansible-playbook ~/ansible-lab/nginx.yml
```

However, specifying an absolute playbook path does not
automatically make Ansible load ansible.cfg from the
playbook's directory.

Configuration discovery depends on the current working
directory and the configuration search order.

To explicitly select a configuration file:

```bash
ANSIBLE_CONFIG="$HOME/ansible-lab/ansible.cfg" \
  ansible-playbook "$HOME/ansible-lab/nginx.yml"
```

## 2. Ansible Variables

Variables store values that can be reused throughout
automation tasks.

They allow playbooks to adapt to different hosts,
environments and deployment requirements without
rewriting their implementation.

Common variable use cases:

- Package names.
- Application ports.
- Configuration file paths.
- Usernames.
- Service names.
- Environment-specific settings.
- Credentials.

### Define Variables

```yaml
vars:
  package_name: nginx
  nginx_port: 8085
  nginx_server_name: localhost
```

The vars keyword is predefined by Ansible.

The variable names and their values are user-defined.

### Access Variables

Ansible uses Jinja2 expressions to reference variables.

```yaml
name: "{{ package_name }}"
```

Ansible evaluates the expression and passes the
resulting value to the module.

Example:

```yaml
---
- name: Install application package
  hosts: local
  become: true

  vars:
    package_name: nginx

  tasks:
    - name: Install package
      ansible.builtin.apt:
        name: "{{ package_name }}"
        state: present
```

The module receives nginx as the package name.

### Variable Naming

Recommended variable names:

```yaml
nginx_port: 8085
package_state: present
application_name: employeehub
```

Use descriptive names containing letters, numbers
and underscores.

Variable names should not begin with a number or
contain spaces and hyphens.

Avoid using reserved Ansible variable names for
unrelated custom values.

## 3. Variable Data Types

### String

```yaml
package_name: nginx
```

### Integer

```yaml
nginx_port: 8085
```

### Boolean

```yaml
enable_service: true
```

### List

```yaml
packages:
  - nginx
  - git
  - curl
```

Access an individual list element:

```yaml
msg: "{{ packages[0] }}"
```

Result:

```text
nginx
```

### Dictionary

```yaml
application:
  name: employeehub
  port: 8000
  environment: production
```

Access dictionary values using dot notation:

```yaml
msg: "{{ application.port }}"
```

Alternatively, use bracket notation:

```yaml
msg: "{{ application['port'] }}"
```

Result:

```text
8000
```

Bracket notation is useful when dictionary keys
conflict with existing object attributes or methods.

### List of Dictionaries

```yaml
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

This structure was used in our Linux user management
automation.

It allows multiple related properties to be stored
for each user.

## 4. Play-Level Variables

Variables defined under vars are available within
the corresponding play.

```yaml
---
- name: Configure Nginx
  hosts: local
  become: true

  vars:
    package_name: nginx
    package_state: present

  tasks:
    - name: Install package
      ansible.builtin.apt:
        name: "{{ package_name }}"
        state: "{{ package_state }}"
```

The same variables can be referenced by multiple
tasks within the play.

Play-level variables are useful for settings that
belong directly to a particular automation operation.

## 5. External Variable Files

Variables can be separated from playbook implementation
using external YAML files.

Example project structure:

```text
ansible-lab/
├── inventory.ini
├── deploy-nginx.yml
└── vars/
    └── nginx.yml
```

File: vars/nginx.yml

```yaml
package_name: nginx
package_state: present
nginx_port: 8085
nginx_server_name: localhost
```

Playbook:

```yaml
---
- name: Configure Nginx
  hosts: local
  become: true

  vars_files:
    - vars/nginx.yml

  tasks:
    - name: Install Nginx
      ansible.builtin.apt:
        name: "{{ package_name }}"
        state: "{{ package_state }}"
```

The vars_files keyword explicitly loads the specified
variable files.

The vars directory name in this example is user-defined.

Unlike host_vars and group_vars, a general vars
directory is not automatically loaded merely because
it exists.

External variable files are useful when configuration
needs to be maintained separately from automation logic.

## 6. Inventory Variables

Variables can be defined directly inside an inventory.

### Host Variables in INI Inventory

```ini
[local]
localhost ansible_connection=local ansible_python_interpreter=/home/mohammedfayizt/.local/bin/python3.12

[remote]
partner ansible_host=PARTNER_IP ansible_user=fayiz
```

The connection variables belong to their respective
inventory hosts.

### Group Variables in INI Inventory

```ini
[webservers]
web01 ansible_host=192.168.1.10
web02 ansible_host=192.168.1.11

[webservers:vars]
ansible_user=deploy
nginx_port=8080
```

Both web01 and web02 inherit the variables defined
for the webservers group.

INI inventory values can have different type-parsing
behaviour depending on where they are defined.

YAML variable files are generally preferable when
working with complex or explicitly typed values.

### Equivalent YAML Inventory

```yaml
all:
  children:
    webservers:
      vars:
        ansible_user: deploy
        nginx_port: 8080

      hosts:
        web01:
          ansible_host: 192.168.1.10

        web02:
          ansible_host: 192.168.1.11
```

## 7. Host-Specific Variables — host_vars

Ansible supports a predefined directory convention
named host_vars.

This allows host-specific configuration to be maintained
outside the inventory file.

### Directory Structure

```text
ansible-lab/
├── inventory.ini
├── nginx.yml
└── host_vars/
    ├── localhost.yml
    └── partner.yml
```

Inventory:

```ini
[local]
localhost ansible_connection=local

[remote]
partner ansible_host=PARTNER_IP ansible_user=fayiz
```

File: host_vars/localhost.yml

```yaml
nginx_port: 8085
nginx_server_name: localhost
```

File: host_vars/partner.yml

```yaml
nginx_port: 8086
nginx_server_name: partner
```

These port values are illustrative examples of
host-specific configuration.

Ansible automatically associates the variable files
with the corresponding inventory host names.

### Variable Loading

```text
inventory.ini
      |
      ├── localhost
      |      |
      |      └── host_vars/localhost.yml
      |
      └── partner
             |
             └── host_vars/partner.yml
```

When a playbook targets both machines, each machine
receives its own applicable variable values.

### Naming Convention

| Component | Naming Requirement |
|---|---|
| host_vars | Predefined directory name |
| localhost.yml | Matches the localhost inventory identifier |
| partner.yml | Matches the partner inventory identifier |
| Variable names | User-defined or predefined connection variables |

The filename must correspond to the inventory host
identifier, not necessarily its actual hostname or IP.

For example:

```ini
partner ansible_host=192.168.1.20
```

The corresponding variable file is:

```text
host_vars/partner.yml
```

Not:

```text
host_vars/192.168.1.20.yml
```

### Multiple Variable Files per Host

Ansible also supports directories named after hosts.

```text
host_vars/
└── partner/
    ├── settings.yml
    └── secrets.yml
```

This allows normal configuration and sensitive
variables to be maintained separately.

For example, settings.yml can remain readable while
secrets.yml is encrypted using Ansible Vault.

## 8. Group-Specific Variables — group_vars

The group_vars directory contains variables shared
by members of inventory groups.

### Directory Structure

```text
ansible-lab/
├── inventory.ini
├── group_vars/
│   ├── all.yml
│   ├── local.yml
│   └── remote.yml
└── host_vars/
    ├── localhost.yml
    └── partner.yml
```

File: group_vars/all.yml

```yaml
package_state: present
nginx_port: 8085
```

File: group_vars/local.yml

```yaml
nginx_server_name: localhost
```

File: group_vars/remote.yml

```yaml
nginx_server_name: partner
```

These are example group configurations.

### Variable Distribution

```text
group_vars/all.yml
        |
        +------------------------+
        |                        |
group_vars/local.yml      group_vars/remote.yml
        |                        |
    localhost                  partner
        |                        |
host_vars/localhost.yml   host_vars/partner.yml
```

Every inventory host belongs to the built-in all group.

Therefore, variables defined in group_vars/all.yml
apply to all inventory hosts unless overridden.

### Naming Convention

The group_vars directory name is predefined.

Variable filenames correspond to inventory group names.

For example:

```ini
[webservers]
web01
web02
```

Corresponding variable file:

```text
group_vars/webservers.yml
```

### Group Variables and Metagroups

Consider the following inventory:

```ini
[webservers]
web01

[dbservers]
db01

[production:children]
webservers
dbservers
```

A variable file can be defined for the parent group:

```text
group_vars/production.yml
```

Contents:

```yaml
environment: production
```

Both web01 and db01 inherit the production variable.

### Automatic Discovery

Ansible can discover host_vars and group_vars relative
to inventory sources and, during playbook execution,
relative to the playbook directory.

This allows environment-specific inventory structures
such as:

```text
inventories/
├── development/
│   ├── hosts.ini
│   └── group_vars/
│       └── all.yml
└── production/
    ├── hosts.ini
    └── group_vars/
        └── all.yml
```

The same playbook can be executed using different
inventory sources.

```bash
ansible-playbook -i inventories/development/hosts.ini deploy.yml
```

```bash
ansible-playbook -i inventories/production/hosts.ini deploy.yml
```

## 9. Variable Precedence

The same variable may be defined in multiple locations.

Ansible uses variable precedence rules to determine
which value takes effect.

### Simplified Precedence

For the common variable sources covered here,
the following order illustrates increasing precedence:

```text
Lower precedence
       |
       v
Role defaults
       |
Inventory group variables
       |
group_vars/all.yml
       |
group_vars/<group>.yml
       |
Host-specific inventory variables
       |
host_vars/<host>.yml
       |
Play-level vars
       |
vars_prompt
       |
vars_files
       |
Role vars
       |
Block and task variables
       |
Registered variables and set_fact
       |
Extra variables (-e)
       |
Higher precedence
```

This is a simplified reference for commonly used
variable sources, not the complete precedence hierarchy.

Ansible has additional precedence rules for inventory
sources, included variables, role parameters and
other execution contexts.

### Example

File: group_vars/all.yml

```yaml
nginx_port: 8080
```

File: host_vars/partner.yml

```yaml
nginx_port: 8085
```

When no higher-precedence variable overrides them:

| Host | Effective Port |
|---|---|
| localhost | 8080 |
| partner | 8085 |

The host-specific variable overrides the shared
group variable for partner.

Now execute:

```bash
ansible-playbook deploy-nginx.yml \
  -e "target_hosts=all nginx_port=9000"
```

Both hosts receive nginx_port=9000 because extra
variables have higher variable precedence.

### Important Design Consideration

Suppose a playbook defines:

```yaml
vars:
  nginx_port: 8085
```

And host_vars/partner.yml contains:

```yaml
nginx_port: 8086
```

The play-level variable normally takes precedence.

Therefore, partner will receive 8085 rather than 8086.

If host-specific customization is required, avoid
defining the same setting as a higher-precedence
play-level variable.

Role defaults are particularly useful for reusable
configuration that should remain easy to override.

### Inspect Effective Inventory Variables

```bash
ansible-inventory --host partner
```

This displays processed inventory information.

It does not represent every variable that will be
available during playbook execution.

To inspect a variable during a play:

```yaml
- name: Display effective Nginx port
  ansible.builtin.debug:
    var: nginx_port
```

Avoid displaying sensitive variables.

## 10. Runtime Variables — Extra Vars

Ansible allows variables to be supplied when executing
a playbook.

The -e option is equivalent to --extra-vars.

### General Syntax

```bash
ansible-playbook playbook.yml -e "variable=value"
```

### Single Variable

```bash
ansible-playbook deploy-nginx.yml \
  -e "nginx_port=8086"
```

### Multiple Variables

```bash
ansible-playbook deploy-nginx.yml \
  -e "nginx_port=8086 nginx_server_name=localhost"
```

### JSON Variables

```bash
ansible-playbook deploy-nginx.yml \
  -e '{"nginx_port": 8086, "enable_service": true}'
```

JSON allows explicit data types to be preserved.

In contrast, values supplied using the key=value
extra-vars format are interpreted as strings.

### Variables from a File

File: deployment-vars.yml

```yaml
nginx_port: 8086
nginx_server_name: localhost
package_state: present
```

Execute:

```bash
ansible-playbook deploy-nginx.yml \
  -e @deployment-vars.yml
```

This is useful when multiple deployment parameters
must be supplied together.

### Security Considerations

Avoid passing passwords directly through -e:

```bash
ansible-playbook deploy.yml -e "db_password=SECRET"
```

Sensitive values may become visible in shell history,
process arguments or execution logs.

Use encrypted variable files or an appropriate
secret management system instead.

## 11. Interactive Variables — vars_prompt

The vars_prompt keyword requests input from the
operator during playbook execution.

It is conceptually similar to interactive input
in a programming language.

Example:

```yaml
---
- name: Interactive Nginx deployment
  hosts: local
  become: true

  vars_prompt:
    - name: nginx_port
      prompt: Enter Nginx port
      default: "8085"
      private: false

  tasks:
    - name: Display selected port
      ansible.builtin.debug:
        msg: "Nginx port: {{ nginx_port }}"
```

### Prompt Parameters

| Parameter | Purpose |
|---|---|
| name | Variable receiving the input |
| prompt | Message displayed to the operator |
| default | Default input value |
| private | Hide or display typed input |
| confirm | Request input confirmation |

### Prompt for Sensitive Input

```yaml
vars_prompt:
  - name: database_password
    prompt: Enter database password
    private: true
    confirm: true
```

private: true prevents the typed value from being
displayed in the terminal.

It does not automatically prevent the variable
from appearing in subsequent task output.

Sensitive tasks may additionally require no_log: true.

### Interactive vs Automated Execution

| Method | Suitable Use |
|---|---|
| vars_prompt | Manual, interactive operations |
| -e | Runtime deployment parameters |
| vars_files | Structured configuration |
| host_vars | Host-specific configuration |
| group_vars | Environment or group configuration |
| Ansible Vault | Encrypted sensitive variables |

Interactive prompts are generally less suitable
for unattended automation and CI/CD pipelines.

Ansible can skip prompts when the corresponding
variable is already supplied through extra vars
or when running in a non-interactive environment.

## 12. Dynamic Host Selection

A playbook normally specifies its target hosts using
the hosts keyword.

```yaml
hosts: all
```

However, host selection can also be controlled
at execution time.

### Method 1 — Limit Existing Host Selection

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

Execute only on the local machine:

```bash
ansible-playbook nginx.yml --limit local
```

Execute only on the partner machine:

```bash
ansible-playbook nginx.yml --limit partner
```

Execute on the remote group:

```bash
ansible-playbook nginx.yml --limit remote
```

Execute on every inventory host:

```bash
ansible-playbook nginx.yml
```

The --limit option restricts the original host selection.

It cannot add hosts outside the play's hosts pattern.

### Method 2 — Variable-Based Host Selection

Our advanced Nginx playbook uses:

```yaml
hosts: "{{ target_hosts | default('local') }}"
```

This allows the target host pattern to be supplied
at runtime.

Execute using the default local group:

```bash
ansible-playbook deploy-nginx.yml
```

Execute on the partner machine:

```bash
ansible-playbook deploy-nginx.yml \
  -e "target_hosts=partner"
```

Execute on all inventory hosts:

```bash
ansible-playbook deploy-nginx.yml \
  -e "target_hosts=all"
```

### Understanding the Expression

```text
target_hosts | default('local')
      |                |
  Variable        Fallback value
```

target_hosts is a user-defined variable.

default is a Jinja2 filter.

local is the fallback inventory group.

If target_hosts is undefined, Ansible uses local.

If target_hosts is supplied, Ansible uses that value.

### Execution Flow

```text
Start playbook
      |
      v
Is target_hosts defined?
      |
      +----------------------+
      |                      |
     Yes                     No
      |                      |
Use supplied value       Use local
      |                      |
      +----------+-----------+
                 |
                 v
       Resolve inventory hosts
                 |
                 v
          Execute tasks
```

The local default reduces the risk of accidentally
deploying changes to every managed machine.

### Host Selection Timing

Ansible must determine a play's target hosts before
executing its tasks.

Therefore, a variable registered by a task inside
the same play cannot be used to determine that
play's initial target hosts.

Runtime extra variables are suitable for this purpose
because they are available before execution begins.

### Combine Dynamic Hosts and Limit

```bash
ansible-playbook deploy-nginx.yml \
  -e "target_hosts=all" \
  --limit partner
```

Execution is restricted to partner.

The limit is applied to the host selection produced
by the hosts expression.

### Verify Target Hosts

```bash
ansible-playbook deploy-nginx.yml \
  -e "target_hosts=all" \
  --list-hosts
```

This is useful before executing privileged or
potentially destructive automation.

## 13. Default Values and Runtime Overrides

The default filter provides a fallback when a variable
is undefined.

### Basic Example

```yaml
name: "{{ package_name | default('nginx') }}"
```

If package_name is undefined, nginx is used.

### Our Cross-Platform Package Fallback

```yaml
ansible.builtin.package:
  name: "{{ custom_package | default('nginx') }}"
  use: "{{ custom_manager | default('auto') }}"
  state: "{{ package_state }}"
```

| Variable | Default Value |
|---|---|
| custom_package | nginx |
| custom_manager | auto |

The package module can automatically select an
appropriate supported package manager.

A custom package manager or package name can be
supplied when required.

Example:

```bash
ansible-playbook deploy-nginx.yml \
  -e "custom_package=nginx custom_manager=community.general.pacman"
```

This example requires the corresponding collection,
module and package manager to be available.

The generic package fallback does not guarantee
that the remaining service and configuration tasks
are compatible with every operating system.

### Undefined vs Empty Values

By default:

```jinja2
{{ nginx_server_name | default('localhost') }}
```

The fallback is used when nginx_server_name is undefined.

If nginx_server_name is explicitly set to an empty
string, the empty string is normally retained.

To also use the fallback for false-like values:

```jinja2
{{ nginx_server_name | default('localhost', true) }}
```

The second argument enables fallback behaviour for
values such as empty strings, false and zero.

Use this carefully when false or zero is a valid
configuration value.

## 14. Ansible Facts and Special Variables

Not every variable must be manually defined.

Ansible provides automatically gathered facts and
special variables.

### System Facts

```yaml
ansible_facts['os_family']
ansible_facts['distribution']
ansible_facts['distribution_version']
ansible_facts['architecture']
ansible_facts['hostname']
```

Facts describe properties of the managed machine.

Example:

```yaml
- name: Display operating system
  ansible.builtin.debug:
    msg: "{{ ansible_facts['distribution'] }}"
```

### Special Variables

| Variable | Purpose |
|---|---|
| inventory_hostname | Current host identifier from inventory |
| group_names | Groups containing the current host |
| groups | Dictionary of inventory groups and their hosts |
| hostvars | Variables associated with inventory hosts |
| playbook_dir | Directory containing the current playbook |
| ansible_play_hosts | Active hosts in the current play |
| ansible_play_batch | Hosts in the current execution batch |

### inventory_hostname vs Actual Hostname

Inventory:

```ini
partner ansible_host=PARTNER_IP
```

The inventory_hostname variable returns:

```text
partner
```

The following fact returns the actual system hostname:

```yaml
ansible_facts['hostname']
```

These values do not necessarily match.

Our Nginx template uses inventory_hostname to
generate a response identifying the inventory host.

```jinja2
return 200 "Welcome to {{ inventory_hostname }}";
```

### Access Inventory Groups

```yaml
- name: Display remote hosts
  ansible.builtin.debug:
    var: groups['remote']
```

Expected result for our inventory:

```yaml
- partner
```

### Access Another Host's Variables

```yaml
- name: Display partner connection address
  ansible.builtin.debug:
    msg: "{{ hostvars['partner']['ansible_host'] }}"
```

The hostvars variable provides access to variables
associated with other inventory hosts.

Facts belonging to another host must have been
gathered or otherwise made available before they
can be accessed reliably.

## 15. Host-Specific Privilege Escalation

### Problem Encountered in Our Lab

The local and remote laptops use different sudo
passwords.

The original playbook targeted both machines:

```yaml
hosts: all
become: true
```

Execution:

```bash
ansible-playbook -i inventory.ini nginx.yml -K
```

The -K option requested a single privilege escalation
password.

That password was valid for the local machine but
not for the remote machine.

Observed failure:

```text
TASK [Gathering Facts]

ok: [localhost]

fatal: [partner]: FAILED!
Task failed: Incorrect sudo password
```

The remote account also initially lacked the
required sudo access, which was subsequently granted.

### Solution

Ansible provides the connection variable:

```yaml
ansible_become_password: "HOST_SUDO_PASSWORD"
```

This allows each managed host to have its own
privilege escalation password.

Conceptual configuration:

```text
host_vars/
├── localhost.yml
└── partner.yml
```

Local host:

```yaml
ansible_become_password: "LOCAL_SUDO_PASSWORD"
```

Remote host:

```yaml
ansible_become_password: "REMOTE_SUDO_PASSWORD"
```

However, storing actual passwords in plaintext
project files is unsafe.

Ansible Vault was used to encrypt these files.

## 16. Ansible Vault

Ansible Vault provides encryption for sensitive
automation data.

Common use cases:

- Privilege escalation passwords.
- Database passwords.
- API keys.
- Application secrets.
- Sensitive configuration values.

Vault protects encrypted data at rest.

During execution, Ansible decrypts the data using
the appropriate Vault password.

Vault does not automatically protect decrypted
values from being exposed through task output,
logs or generated configuration files.

### Vault Password vs Sudo Password

These passwords serve different purposes.

| Credential | Purpose |
|---|---|
| SSH private key | Authenticate to a remote machine |
| Vault password | Decrypt encrypted Ansible data |
| Local sudo password | Obtain elevated privileges locally |
| Remote sudo password | Obtain elevated privileges remotely |

A single Vault password can encrypt multiple files
containing different sudo passwords.

### Credential Flow

```text
Ansible Control Node
          |
          v
Read Vault password
          |
          v
Decrypt host-specific variables
          |
          +---------------------------+
          |                           |
   localhost.yml                 partner.yml
          |                           |
   Local sudo password          Remote sudo password
          |                           |
   Local connection             Passwordless SSH
          |                           |
   Privilege escalation         Privilege escalation
          |                           |
   Execute as root              Execute as root
```

Vault is responsible for decrypting credentials.

The become mechanism uses those credentials for
privilege escalation.

## 17. Ansible Vault Commands

| Command | Purpose |
|---|---|
| ansible-vault create | Create an encrypted file |
| ansible-vault encrypt | Encrypt an existing file |
| ansible-vault decrypt | Convert encrypted file to plaintext |
| ansible-vault view | Display decrypted file contents |
| ansible-vault edit | Edit encrypted file contents |
| ansible-vault rekey | Change the encryption password |
| ansible-vault encrypt_string | Encrypt an individual value |

### Create an Encrypted File Interactively

```bash
EDITOR=vim ansible-vault create host_vars/localhost.yml
```

Ansible requests a new Vault password and opens
the editor.

Example contents:

```yaml
ansible_become_password: "LOCAL_SUDO_PASSWORD"
```

After saving and exiting Vim, the file is stored
in encrypted form.

### Encrypt an Existing File

```bash
ansible-vault encrypt secrets.yml
```

The existing plaintext file is replaced with
encrypted content.

### View an Encrypted File

```bash
ansible-vault view secrets.yml
```

The file is decrypted for viewing.

The original file remains encrypted on disk.

### Edit an Encrypted File

```bash
EDITOR=vim ansible-vault edit secrets.yml
```

Ansible opens decrypted content in a temporary
editor file and encrypts the updated content
when the edit is saved.

### Permanently Decrypt a File

```bash
ansible-vault decrypt secrets.yml
```

Unlike view or edit, this converts the original
file into plaintext.

Use this only when plaintext output is explicitly
required and can be handled securely.

### Change the Vault Password

```bash
ansible-vault rekey secrets.yml
```

This changes the encryption password without
changing the underlying variable values.

## 18. Vault Password File Configuration

### Problem Encountered

Interactive Vault encryption and decryption attempts
repeatedly produced the following error:

```text
Decryption failed
(no vault secrets were found that could decrypt)
```

The issue was reproduced using a newly created file
containing non-sensitive test data.

A separate test using a Vault password file succeeded.

The exact cause of the interactive password failure
was not established.

The password-file approach was therefore adopted.

### Create a Protected Configuration Directory

```bash
mkdir -p ~/.config/ansible
chmod 700 ~/.config/ansible
```

### Create the Vault Password File

```bash
vim ~/.config/ansible/vault-pass
```

The file contains a strong Vault encryption password
on a single line.

Restrict access:

```bash
chmod 600 ~/.config/ansible/vault-pass
```

### Permission Configuration

| Resource | Mode | Purpose |
|---|---|---|
| ~/.config/ansible | 0700 | Restrict directory access to its owner |
| vault-pass | 0600 | Restrict file read and write access to its owner |

### Important Security Consideration

The Vault password file itself contains plaintext.

It is protected using filesystem permissions rather
than Ansible Vault encryption.

Anyone who obtains both the encrypted variable files
and the corresponding Vault password can decrypt them.

The password file must not be committed to Git,
shared publicly or included in unprotected backups.

For production automation, a dedicated secret manager
or protected CI/CD secret mechanism may be preferable.

## 19. Creating Encrypted Host Variables

### Project Directory

```bash
cd ~/ansible-lab
mkdir -p host_vars
```

### Local Host Variables

```bash
EDITOR=vim ansible-vault create host_vars/localhost.yml \
  --vault-password-file ~/.config/ansible/vault-pass
```

Contents:

```yaml
ansible_become_password: "LOCAL_SUDO_PASSWORD"
```

Replace the placeholder with the actual local sudo
password inside the Vault editor.

### Remote Host Variables

```bash
EDITOR=vim ansible-vault create host_vars/partner.yml \
  --vault-password-file ~/.config/ansible/vault-pass
```

Contents:

```yaml
ansible_become_password: "REMOTE_SUDO_PASSWORD"
```

Replace the placeholder with the actual remote sudo
password inside the Vault editor.

Both files use the same Vault encryption password
but contain different privilege escalation passwords.

### Encrypted File Representation

```bash
cat host_vars/localhost.yml
```

The output resembles:

```text
$ANSIBLE_VAULT;1.1;AES256
<encrypted hexadecimal content>
```

The original YAML variables are not directly readable.

### View Decrypted Variables

```bash
ansible-vault view host_vars/localhost.yml \
  --vault-password-file ~/.config/ansible/vault-pass
```

This displays the decrypted contents without permanently
decrypting the original file.

### Edit Encrypted Variables

```bash
EDITOR=vim ansible-vault edit host_vars/localhost.yml \
  --vault-password-file ~/.config/ansible/vault-pass
```

Use normal Vim commands:

```text
:wq   Save and exit
:q!   Exit without saving
```

The original file remains encrypted after editing.

### Verify Decryption Without Displaying Credentials

```bash
ansible-vault view host_vars/localhost.yml \
  --vault-password-file ~/.config/ansible/vault-pass \
  > /dev/null && echo "Local Vault OK"
```

```bash
ansible-vault view host_vars/partner.yml \
  --vault-password-file ~/.config/ansible/vault-pass \
  > /dev/null && echo "Remote Vault OK"
```

## 20. Integrating Vault with ansible.cfg

Initially, the Vault password file was supplied
explicitly during execution.

```bash
ansible-playbook -i inventory.ini nginx.yml \
  --vault-password-file ~/.config/ansible/vault-pass
```

This was simplified using ansible.cfg.

File: ansible.cfg

```ini
[defaults]
inventory = ./inventory.ini
vault_password_file = ~/.config/ansible/vault-pass
```

Ansible now automatically loads the inventory and
Vault password file when this configuration is active.

### Simplified Playbook Execution

```bash
ansible-playbook nginx.yml
```

### Simplified Vault Commands

View:

```bash
ansible-vault view host_vars/localhost.yml
```

Edit:

```bash
EDITOR=vim ansible-vault edit host_vars/partner.yml
```

The configured Vault password file is used automatically.

### Why Vault Is Required Even When the Playbook Is Not Encrypted

The playbook itself does not need to be encrypted
for Ansible to require Vault authentication.

For example:

```text
nginx.yml                  Plaintext
host_vars/localhost.yml    Encrypted
host_vars/partner.yml      Encrypted
```

When Ansible loads the inventory and applicable
host variables, it encounters encrypted files.

It must decrypt those files to access their variables.

Therefore, Vault authentication may be required
even when:

- The playbook itself is plaintext.
- The current task does not explicitly reference
  a password.
- The play does not request privilege escalation.

This depends on which encrypted variables Ansible
loads during the operation.

## 21. Encrypting Individual Variables

Ansible Vault can encrypt individual variable values
instead of encrypting an entire file.

Example command:

```bash
ansible-vault encrypt_string \
  --stdin-name 'database_password'
```

Ansible reads the sensitive value from standard input.

The output resembles:

```yaml
database_password: !vault |
  $ANSIBLE_VAULT;1.1;AES256
  <encrypted content>
```

This encrypted value can be placed inside a normal
YAML variable file.

Example:

```yaml
database_name: employee_db
database_user: app_user

database_password: !vault |
  $ANSIBLE_VAULT;1.1;AES256
  <encrypted content>
```

Non-sensitive settings remain readable.

Only the sensitive value is encrypted.

### Whole-File vs Variable-Level Encryption

| Feature | Whole-File Encryption | Variable-Level Encryption |
|---|---|---|
| File readability | Entire file encrypted | Non-sensitive values remain readable |
| Editing | ansible-vault edit | Normal editing plus encrypted value replacement |
| Secret visibility | Variable names also hidden | Variable names remain visible |
| Common use | Dedicated secrets files | Mixed configuration files |

Our current lab uses whole-file encryption for
host-specific privilege escalation variables.

Variable-level encryption is included here as
an additional reference technique.

## 22. Vault IDs

Vault IDs allow multiple encryption passwords to
be associated with different encrypted data.

For example:

```text
development secrets
        |
Development Vault password

production secrets
        |
Production Vault password
```

### Create Environment-Specific Encrypted Files

```bash
ansible-vault create \
  --vault-id dev@prompt \
  development-secrets.yml
```

```bash
ansible-vault create \
  --vault-id prod@prompt \
  production-secrets.yml
```

### Execute with Multiple Vault IDs

```bash
ansible-playbook deploy.yml \
  --vault-id dev@prompt \
  --vault-id prod@prompt
```

Vault IDs help organize encrypted data associated
with different environments or credential sources.

A Vault ID label is not itself a password or a
separate access-control boundary.

Our current lab uses one Vault password file.

Multiple Vault IDs have not been required or
practically verified in this lab.

## 23. Sensitive Task Output

Ansible may display task arguments, return values
and error information during execution.

For tasks handling sensitive data:

```yaml
- name: Generate protected application configuration
  ansible.builtin.template:
    src: templates/app.env.j2
    dest: /opt/myapp/.env
    owner: appuser
    group: appuser
    mode: '0600'
  no_log: true
  diff: false
```

### no_log

```yaml
no_log: true
```

Suppresses normal Ansible task output that could
expose sensitive information.

### diff

```yaml
diff: false
```

Prevents the task from displaying before-and-after
file content through Ansible diff output.

These settings do not guarantee that external
programs, application logs or other tasks will
never expose the sensitive values.

Vault encryption, protected file permissions and
careful output handling should be used together.

## 24. Current Project Structure

```text
Home Directory
│
├── ansible-lab/
│   ├── ansible.cfg
│   ├── inventory.ini
│   ├── nginx.yml
│   ├── deploy-nginx.yml
│   ├── users-permissions.yml
│   │
│   ├── host_vars/
│   │   ├── localhost.yml    (Encrypted)
│   │   └── partner.yml      (Encrypted)
│   │
│   └── templates/
│       └── nginx.conf.j2
│
└── .config/
    └── ansible/
        └── vault-pass       (Protected plaintext)
```

The group_vars and vars directory examples discussed
earlier are available design patterns.

They are not required components of our current
verified credential configuration.

### Inventory

File: inventory.ini

```ini
[local]
localhost ansible_connection=local ansible_python_interpreter=/home/mohammedfayizt/.local/bin/python3.12

[remote]
partner ansible_host=PARTNER_IP ansible_user=fayiz
```

### Configuration

File: ansible.cfg

```ini
[defaults]
inventory = ./inventory.ini
vault_password_file = ~/.config/ansible/vault-pass
```

### Encrypted Host Variables

```text
host_vars/localhost.yml
host_vars/partner.yml
```

Each encrypted file contains the corresponding
host's ansible_become_password variable.

## 25. Complete Variable and Execution Flow

```text
Operator executes ansible-playbook
                 |
                 v
       Load Ansible configuration
                 |
                 v
       Read configured inventory
                 |
                 v
       Resolve target host pattern
                 |
                 v
       Load applicable variables
                 |
                 +-------------------------+
                 |                         |
           Normal variables         Encrypted variables
                 |                         |
                 |                  Read Vault password
                 |                         |
                 |                  Decrypt variables
                 |                         |
                 +------------+------------+
                              |
                              v
                  Apply variable precedence
                              |
                              v
                    Establish connections
                              |
                              v
                    Privilege escalation
                              |
                              v
                  Gather facts when enabled
                              |
                              v
                 Evaluate task expressions
                              |
                              v
                       Execute modules
                              |
                              v
                    Collect task results
```

This diagram represents the conceptual execution flow.

Some variables and expressions are loaded or evaluated
at different stages depending on their source,
scope and usage.

## 26. Verified Execution Results

After configuring encrypted host-specific sudo
passwords, the basic Nginx playbook was successfully
executed on both machines.

Original execution command:

```bash
ansible-playbook -i inventory.ini nginx.yml \
  --vault-password-file ~/.config/ansible/vault-pass
```

Observed execution summary:

```text
PLAY RECAP

localhost : ok=3 changed=0 unreachable=0 failed=0
partner   : ok=3 changed=0 unreachable=0 failed=0
```

Both hosts successfully completed fact gathering,
package management and service management.

The different sudo passwords were handled through
their respective encrypted host variable files.

After introducing ansible.cfg, the execution
command was simplified.

```bash
ansible-playbook nginx.yml
```

Selective execution:

```bash
ansible-playbook nginx.yml --limit local
```

```bash
ansible-playbook nginx.yml --limit partner
```

The project-level configuration was established
to remove the need for repeatedly specifying
inventory and Vault password file options.

## 27. Troubleshooting Reference

### Incorrect Sudo Password

Possible error:

```text
Task failed: Incorrect sudo password
```

Check:

- The remote account has appropriate sudo permissions.
- The correct host-specific variable file is loaded.
- ansible_become_password contains the correct password.
- The inventory host name matches the host_vars filename.

### Vault Decryption Failure

Possible error:

```text
Decryption failed
(no vault secrets were found that could decrypt)
```

Check:

- The correct Vault password is being used.
- The configured password file exists.
- The encrypted file was created using that password.
- The expected ansible.cfg file is active.

Verify configuration:

```bash
ansible --version
ansible-config dump --only-changed
```

Verify encrypted file access:

```bash
ansible-vault view host_vars/localhost.yml > /dev/null
```

### Ansible Command Not Found with sudo

Observed error:

```text
sudo: ansible-playbook: command not found
```

Ansible was installed at the user level using pipx.

Its executable is located under:

```text
~/.local/bin/
```

The directory may not be included in sudo's PATH.

Use normal Ansible execution:

```bash
ansible-playbook nginx.yml
```

Enable privileged task execution using:

```yaml
become: true
```

### Undefined Variable

Possible error:

```text
'variable_name' is undefined
```

Check:

- Variable spelling.
- Variable scope.
- Whether the expected variable file was loaded.
- Whether the variable exists for the selected host.
- Whether a fallback value is appropriate.

Example fallback:

```yaml
nginx_port: "{{ custom_port | default(8085) }}"
```

Do not silently provide fallback values for required
credentials or critical deployment parameters.

Required configuration should fail clearly when
missing rather than silently using unsafe defaults.

## 28. Best Practices

- Maintain a project-level ansible.cfg.
- Use descriptive and consistent variable names.
- Separate environment configuration from task logic.
- Use group_vars for shared settings.
- Use host_vars for host-specific settings.
- Use role defaults for reusable fallback configuration.
- Understand variable precedence before overriding values.
- Use extra vars for intentional runtime overrides.
- Avoid interactive prompts in unattended automation.
- Encrypt sensitive variables using Ansible Vault.
- Protect Vault password files with restrictive permissions.
- Never commit plaintext credentials to version control.
- Avoid exposing secrets through debug or diff output.
- Verify target hosts before privileged deployments.
- Prefer safe defaults that minimize accidental changes.
- Keep development and production configuration separate.

## 29. Summary

This document covers the configuration and variable
management mechanisms used in Ansible:

- Configuration file discovery and precedence.
- Project-level ansible.cfg.
- Variable definitions and data types.
- External variable files.
- Inventory variables.
- Host-specific and group-specific variables.
- Variable precedence.
- Runtime extra variables.
- Interactive prompts.
- Dynamic host selection.
- Default values.
- Facts and special variables.
- Host-specific privilege escalation.
- Ansible Vault.
- Protected Vault password files.
- Encrypted credential management.
- Sensitive output handling.

These mechanisms allow playbooks to remain reusable
while adapting to different hosts, environments
and deployment requirements.

The next stage introduces conditional execution,
cross-platform package management, task result
registration, failure handling and rollback.