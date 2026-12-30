# Ansible Fundamentals

## 1. Introduction

Ansible is an IT automation tool used to configure systems,
deploy applications and manage infrastructure.

Common use cases:

- Configuration management
- Application deployment
- Infrastructure provisioning
- Package and service management
- Security configuration
- Operational automation

Ansible follows an agentless architecture. Managed Linux
machines generally do not require Ansible to be installed.

## 2. Ansible Architecture

```text
                 Control Node
              (Ansible installed)
                       |
             Inventory + Playbooks
                       |
           +-----------+-----------+
           |                       |
     Local connection             SSH
           |                       |
       localhost              Remote host
           |                       |
     Module execution        Module execution
```

### Control Node

The machine from which Ansible commands and playbooks
are executed.

Responsibilities:

- Read inventory and configuration.
- Process variables and templates.
- Establish connections to managed hosts.
- Execute automation tasks.
- Collect execution results.

### Managed Node

A machine managed by Ansible.

For normal Linux automation over SSH, it generally requires:

- Network connectivity.
- SSH server.
- Compatible Python interpreter.
- Appropriate user permissions.

Ansible itself does not need to be installed on the managed node.

### Execution Workflow

1. Load Ansible configuration.
2. Read the inventory.
3. Identify target hosts.
4. Load applicable variables.
5. Establish connections.
6. Gather facts when enabled.
7. Execute modules.
8. Collect and report results.

## 3. Ansible Installation

### Environment

| Component | Value |
|---|---|
| Operating system | Ubuntu 22.04.5 LTS |
| System Python | 3.10.12 |
| Ansible Python | 3.12.16 |
| Installation method | pipx |
| Python version manager | uv |
| Ansible version | 14.7.0 |
| Ansible Core version | 2.21.7 |

Ansible was installed in an isolated Python environment
without replacing the operating system's Python installation.

### Installation Commands

Install pipx:

```bash
sudo apt update
sudo apt install pipx
pipx ensurepath
```

Reload the shell if required.

Install uv:

```bash
pipx install uv
```

Install Python 3.12:

```bash
uv python install 3.12
```

Install Ansible using Python 3.12:

```bash
pipx install --python "$(uv python find 3.12)" \
  --include-deps ansible
```

Verify installation:

```bash
ansible --version
ansible-playbook --version
pipx list
```

### Installation Architecture

```text
Operating System
│
├── System Python 3.10
│
└── User Environment
    ├── pipx
    ├── uv
    ├── Python 3.12
    └── Ansible Virtual Environment
```

Ansible executables are exposed through:

```text
~/.local/bin/
```

Because this directory is included in PATH, Ansible commands
can be executed from different working directories.

Ansible is not restricted to the directory containing
the playbooks.

### Ansible vs Ansible Core

| Component | Purpose |
|---|---|
| ansible-core | Automation engine, CLI tools and built-in modules |
| ansible | Community distribution containing ansible-core and additional collections |

## 4. Inventory

An inventory defines the machines Ansible manages.

It can contain:

- Individual hosts.
- Host groups.
- Parent groups.
- Connection parameters.
- Host and group variables.

Ansible supports INI and YAML inventory formats.

### INI Inventory

File: inventory.ini

```ini
[local]
localhost ansible_connection=local ansible_python_interpreter=/home/mohammedfayizt/.local/bin/python3.12

[remote]
partner ansible_host=PARTNER_IP ansible_user=fayiz
```

Replace PARTNER_IP with the actual remote IP address.

### Inventory Parameters

| Parameter | Purpose |
|---|---|
| local | User-defined group name |
| remote | User-defined group name |
| localhost | Local host identifier |
| partner | User-defined remote host alias |
| ansible_host | Actual destination IP address or hostname |
| ansible_user | Remote login user |
| ansible_connection | Connection method |
| ansible_python_interpreter | Python interpreter used for module execution |

### Equivalent YAML Inventory

```yaml
all:
  children:
    local:
      hosts:
        localhost:
          ansible_connection: local
          ansible_python_interpreter: /home/mohammedfayizt/.local/bin/python3.12

    remote:
      hosts:
        partner:
          ansible_host: PARTNER_IP
          ansible_user: fayiz
```

Both inventory formats represent the same infrastructure.

### Built-in Inventory Groups

| Group | Purpose |
|---|---|
| all | Contains every inventory host |
| ungrouped | Contains hosts without an explicit group membership other than all |

### Inventory Metagroups

A metagroup is a group containing other groups.

```ini
[webservers]
web01 ansible_host=192.168.1.10

[dbservers]
db01 ansible_host=192.168.1.20

[production:children]
webservers
dbservers
```

Architecture:

```text
production
├── webservers
│   └── web01
└── dbservers
    └── db01
```

Targeting production selects hosts belonging to both
child groups.

### Inventory Inspection

Display inventory hierarchy:

```bash
ansible-inventory -i inventory.ini --graph
```

Display processed inventory:

```bash
ansible-inventory -i inventory.ini --list
```

Display information about a specific host:

```bash
ansible-inventory -i inventory.ini --host partner
```

Inventory inspection can expose sensitive variables.
Avoid sharing output containing credentials.

## 5. Connection Methods

Ansible supports multiple connection methods.

### Local Connection

```ini
localhost ansible_connection=local
```

Modules execute directly on the control machine.

SSH is not required.

### SSH Connection

```ini
partner ansible_host=PARTNER_IP ansible_user=fayiz
```

Ansible connects to the remote machine using SSH.

SSH is the default connection method for normal
remote Linux inventory hosts.

### Custom SSH Private Key

A specific private key can be configured in the inventory:

```ini
partner ansible_host=PARTNER_IP ansible_user=fayiz ansible_ssh_private_key_file=~/.ssh/custom_key
```

Alternatively, supply the key at runtime:

```bash
ansible remote -i inventory.ini \
  --private-key ~/.ssh/custom_key \
  -m ansible.builtin.ping
```

The private key remains on the control node.

The corresponding public key must be authorized
on the remote machine.

### Passwordless SSH

Passwordless SSH uses public-key authentication instead
of repeatedly requesting the remote account password.

Verify the connection independently:

```bash
ssh fayiz@PARTNER_IP
```

Passwordless SSH does not automatically provide
passwordless sudo or root privileges.

## 6. Ansible Ad-Hoc Commands

Ad-hoc commands execute individual automation operations
without requiring a playbook.

### General Syntax

```bash
ansible <host-pattern> [options] -m <module> -a <arguments>
```

| Component | Purpose |
|---|---|
| ansible | Ansible ad-hoc command executable |
| host-pattern | Target host or group |
| -i | Inventory option |
| -m | Module selection |
| -a | Module arguments |
| -b | Enable privilege escalation |
| -K | Request privilege escalation password |

### Connectivity Verification

Local machine:

```bash
ansible local -i inventory.ini -m ansible.builtin.ping
```

Remote machine:

```bash
ansible remote -i inventory.ini -m ansible.builtin.ping
```

All machines:

```bash
ansible all -i inventory.ini -m ansible.builtin.ping
```

Expected successful response:

```json
{
    "changed": false,
    "ping": "pong"
}
```

Ansible ping is not an ICMP network ping.

It verifies whether Ansible can connect to the managed
host and execute a Python-based module successfully.

### Execute a Command

```bash
ansible all -i inventory.ini \
  -m ansible.builtin.command \
  -a "hostname"
```

### Check Disk Usage

```bash
ansible all -i inventory.ini \
  -m ansible.builtin.command \
  -a "df -h"
```

Ad-hoc commands are useful for quick operations,
inspection and troubleshooting.

Playbooks are preferred for reusable, multi-step automation.

## 7. Ansible Facts

Facts are system information collected from managed hosts.

Examples:

- Operating system and distribution.
- OS family.
- CPU architecture.
- Memory.
- Network interfaces.
- IP addresses.
- Hostname.
- Python interpreter.
- Service manager.

Ansible normally gathers facts before executing
playbook tasks.

### Gather Facts Manually

```bash
ansible local -i inventory.ini \
  -m ansible.builtin.setup
```

### Filter Specific Facts

Operating system family:

```bash
ansible local -i inventory.ini \
  -m ansible.builtin.setup \
  -a "filter=ansible_os_family"
```

Distribution information:

```bash
ansible local -i inventory.ini \
  -m ansible.builtin.setup \
  -a "filter=ansible_distribution*"
```

### Access Facts in Playbooks

```yaml
ansible_facts['os_family']
ansible_facts['distribution']
ansible_facts['distribution_version']
ansible_facts['architecture']
ansible_facts['hostname']
```

Example values on Ubuntu:

| Fact | Value |
|---|---|
| os_family | Debian |
| distribution | Ubuntu |
| architecture | x86_64 |

Facts allow automation to adapt to different environments
without manually specifying every system property.

### Disable Automatic Fact Gathering

```yaml
gather_facts: false
```

This can reduce execution overhead when system facts
are not required.

## 8. Ansible Modules

Modules are reusable units of functionality that perform
specific automation operations.

Common modules:

| Module | Purpose |
|---|---|
| ansible.builtin.ping | Verify Ansible connectivity |
| ansible.builtin.setup | Gather system facts |
| ansible.builtin.command | Execute commands |
| ansible.builtin.shell | Execute commands through a shell |
| ansible.builtin.apt | Manage APT packages |
| ansible.builtin.dnf | Manage DNF packages |
| ansible.builtin.package | Generic package management |
| ansible.builtin.service | Manage services |
| ansible.builtin.file | Manage files and permissions |
| ansible.builtin.copy | Copy files |
| ansible.builtin.template | Generate files using Jinja2 |
| ansible.builtin.user | Manage users |
| ansible.builtin.group | Manage groups |

### Fully Qualified Collection Name (FQCN)

Example:

```text
ansible.builtin.apt
```

Structure:

```text
namespace.collection.module
```

Using fully qualified names makes module references
explicit and avoids naming conflicts between collections.

### Module Documentation

List available modules:

```bash
ansible-doc -l
```

Inspect a specific module:

```bash
ansible-doc ansible.builtin.apt
```

Module documentation provides supported arguments,
return values and usage examples.

## 9. Idempotency

Idempotency means that repeated execution should not
introduce unnecessary changes once the desired state
has been achieved.

Example:

```yaml
ansible.builtin.apt:
  name: nginx
  state: present
```

Execution behaviour:

```text
Is Nginx installed?
        |
   +----+----+
   |         |
   No       Yes
   |         |
 Install   No action
   |         |
changed      ok
```

Ansible checks the existing state and performs
the required operation only when necessary.

However, not every module or operation is inherently
idempotent.

For example, executing an arbitrary shell command
may perform the same modification every time.

Idempotency depends on both module behaviour
and automation design.

## 10. Execution Results

Ansible reports the outcome of tasks using statuses.

| Status | Meaning |
|---|---|
| ok | Task completed successfully without reporting a change |
| changed | Task completed and reported a change |
| failed | Task execution failed |
| unreachable | Ansible could not establish the required connection |
| skipped | Task was not executed |

### Play Recap

```text
localhost : ok=3 changed=0 unreachable=0 failed=0
            skipped=0 rescued=0 ignored=0
```

| Field | Meaning |
|---|---|
| ok | Successful tasks, including changed tasks |
| changed | Tasks that reported changes |
| unreachable | Connection failures |
| failed | Unhandled task failures |
| skipped | Skipped tasks |
| rescued | Failures handled through rescue |
| ignored | Explicitly ignored failures |

## 11. CLI Reference

| Command | Purpose |
|---|---|
| ansible | Execute ad-hoc operations |
| ansible-playbook | Execute playbooks |
| ansible-inventory | Inspect inventory |
| ansible-config | Inspect configuration |
| ansible-doc | Access module documentation |
| ansible-vault | Manage encrypted automation data |
| ansible-galaxy | Manage roles and collections |

Access command-specific help:

```bash
ansible --help
ansible-playbook --help
ansible-inventory --help
ansible-config --help
ansible-vault --help
```

## 12. Practical Environment

```text
Control Node: Ubuntu laptop
│
├── Ansible installed using pipx
├── Python 3.12 isolated environment
│
├── localhost
│   └── Local connection
│
└── partner
    └── Passwordless SSH connection
```

Working directory:

```text
~/ansible-lab/
```

The environment supports automation of both the local
machine and the remote partner machine.

Ansible installation, local module execution,
remote SSH connectivity and multi-host execution
were successfully established.

The advanced configuration, credential management
and application deployment implementations are
documented separately.