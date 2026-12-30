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

### Environment Used

| Component | Value |
|---|---|
| Operating system | Ubuntu 22.04.5 LTS |
| System Python | 3.10.12 |
| Additional Python | 3.12.16 (installed using uv) |
| Ansible installation method | pipx |
| Ansible package | 14.7.0 |
| ansible-core | 2.21.7 |

### First Understand Python, Not Just Ansible

**A Python interpreter** is the actual program that executes Python code. A Python *version* refers to which interpreter release is installed (for example, Python 3.10 or 3.12).

Ubuntu already has a system Python used by operating-system tools. We did **not** replace or upgrade it to install Ansible. Different Python versions can coexist on one machine, just as multiple applications can coexist.

```text
Ubuntu laptop
├── System-managed Python 3.10       ← used by Ubuntu/system tools
└── User-installed Python 3.12       ← installed with uv
```

**Installing another Python version is NOT creating a virtual environment.** It adds another interpreter that can be used to run programs or create virtual environments.

### What Is a Python Environment?

Think of an environment as **the Python interpreter plus the packages available to it**.

A *virtual environment* (venv) is an isolated place for a project's or tool's Python packages. It is created **using an already available Python interpreter**. It does not download a brand-new Python version by itself.

```text
Python 3.12 interpreter (already installed)
             │
       creates venvs
        ┌────┴─────┐
        │          │
   Project A     Project B
   packages:     packages:
   FastAPI       Django
   SQLAlchemy    requests
```

Both virtual environments can use Python 3.12 but have completely different installed packages. Or one venv could be created from Python 3.10 and another from Python 3.12, **provided both interpreters are installed**.

Why isolate packages? One project may need one library version while another needs a different version. Separate venvs prevent those dependencies from interfering with each other or Ubuntu's Python packages.

For example, manually creating a venv from an installed interpreter:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python --version
python -m pip install requests
deactivate
```

This is an **illustration**, not the way we manually installed Ansible. A venv normally contains links/copies pointing to its base interpreter and its own package installation directories.

### apt vs pip vs pipx vs uv

These tools overlap in some areas, but they work at different levels:

| Tool | Mental model | Typical use |
|---|---|---|
| `apt` | Ubuntu's OS package manager | Install OS-managed software and dependencies, e.g. `sudo apt install nginx` |
| `pip` | Install Python packages into a selected Python environment | `python -m pip install requests` |
| `pipx` | Install each Python command-line app into its **own venv**, and expose its command | `pipx install ansible` |
| `uv` | Fast Python toolchain/package/project manager | Install Python versions, create venvs, install packages, manage tools |

So **uv is similar to apt in the broad sense that both can install things**, but uv is focused on the Python ecosystem; apt manages Ubuntu's system packages. uv can install Python interpreters, whereas pip installs Python packages into an existing environment.

**pip is not a replacement for apt.** pip installs Python libraries or applications, not general OS software. When using pip, `python -m pip` makes it clear which Python interpreter/environment receives the packages.

**pipx uses pip-like package installation inside isolated virtual environments.** It is particularly convenient for Python command-line tools you want to run from any directory, without mixing their dependencies with your own projects.

**uv can also do jobs handled by pip and pipx** (for example `uv pip install` and `uv tool install`). We used pipx for Ansible and uv for the additional Python interpreter; that is a choice, not a requirement that they always be combined.

### Exactly How We Installed Ansible

**Step 1 — Install pipx with Ubuntu's package manager**

```bash
sudo apt update
sudo apt install pipx
pipx ensurepath
```

`pipx ensurepath` helps put pipx-installed command locations on your shell's `PATH`. Open a new shell if necessary.

**Step 2 — Install uv as a command-line tool**

```bash
pipx install uv
```

Here pipx gives uv its **own isolated environment** and exposes the `uv` command.

**Step 3 — Install an additional Python interpreter**

```bash
uv python install 3.12
uv python find 3.12
```

This installs/locates a Python 3.12 interpreter without replacing Ubuntu's system Python 3.10. The interpreter is **not** an Ansible venv. uv-managed Python installations commonly live under `~/.local/share/uv/python/` (location can vary with configuration).

**Step 4 — Let pipx create Ansible's isolated venv using that interpreter**

```bash
pipx install --python "$(uv python find 3.12)" \
  --include-deps ansible
```

What happens internally:

1. `uv python find 3.12` returns the path to the installed Python 3.12 interpreter.
2. `pipx --python ...` selects that interpreter for Ansible.
3. pipx creates a **dedicated virtual environment** for the Ansible CLI application.
4. Ansible and its Python dependencies are installed **inside that venv**.
5. pipx exposes executable commands, such as `ansible` and `ansible-playbook`, through `~/.local/bin/`. `--include-deps` also exposes commands from dependencies where applicable.

We chose Python 3.12 for our Ansible setup; it is **not** a rule that every Ansible installation requires exactly Python 3.12.

### Complete Mental Model — Follow the Arrows

```text
UBUNTU 22.04
│
├── apt ──────────────────────────────── OS packages
│   └── system Python 3.10
│
└── User tools
    ├── pipx ─── installs uv in its own venv
    │                  │
    │                  ▼
    │               uv command
    │                  │
    │                  └── installs Python 3.12 interpreter
    │                              │
    │                              ▼
    └── pipx ── selects that Python 3.12 interpreter
                    │
                    └── creates Ansible's dedicated venv
                          ├── Python 3.12
                          ├── ansible + ansible-core
                          └── required Python packages
                                   │
                                   ▼
                         ~/.local/bin/ansible
                         ~/.local/bin/ansible-playbook
                                   │
                                   ▼
                         Run from any directory in PATH
```

**The crucial distinction:**

- `uv python install 3.12` → install an actual Python interpreter.
- `python -m venv .venv` → make an isolated environment **from an existing interpreter**.
- `python -m pip install PACKAGE` → install a package into the selected Python environment.
- `pipx install TOOL` → create/manage a separate venv for a Python CLI tool and expose its command.
- `apt install PACKAGE` → install an Ubuntu-managed system package.

### Where Is Ansible, and Why Does It Run Everywhere?

```text
~/.local/share/uv/python/      uv-managed Python interpreters (typical)
~/.local/pipx/venvs/ansible/   pipx-managed Ansible virtual environment
~/.local/bin/ansible           exposed command (usually a symlink)
~/.local/bin/ansible-playbook  exposed command (usually a symlink)
~/ansible-lab/                 our playbooks/inventory (just a working folder)
```

The executable is made discoverable through the shell's **PATH**. The shell searches directories listed in `PATH` when you type `ansible-playbook`. That is why Ansible works from `~/ansible-lab`, another directory, or elsewhere: the program is installed separately from your playbook files.

Ansible can run against local or remote hosts regardless of the folder containing the playbook, provided you give it the right playbook path, inventory, and permissions.

Useful checks:

```bash
python3 --version
uv python list --only-installed
uv python find 3.12
pipx list
which ansible
ansible --version
ansible-playbook --version
echo "$PATH"
```

### Ansible vs Ansible Core

| Component | Purpose |
|---|---|
| `ansible-core` | Automation engine, CLI tools and built-in modules |
| `ansible` | Community distribution containing ansible-core and additional collections |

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