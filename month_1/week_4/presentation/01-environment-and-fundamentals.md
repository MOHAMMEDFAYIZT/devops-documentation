# 01 — Ansible Environment, Fundamentals and First Playbooks

## Lab 1: Install Ansible in an isolated environment
**Goal:** Avoid modifying Ubuntu's system Python while using a newer Python interpreter for Ansible.

```bash
python3 --version
sudo apt update
sudo apt install pipx
pipx ensurepath
pipx install uv
uv python install 3.12
pipx install --python "$(uv python find 3.12)" --include-deps ansible
ansible --version
ansible-playbook --version
pipx list
```

- System Python remained 3.10; Ansible used Python 3.12 in a pipx-managed virtual environment.
- `pip` installs Python packages, `pipx` isolates Python CLI applications, and `uv` can install/manage Python versions and environments.
- Installed versions during lab: Ansible 14.7.0 and ansible-core 2.21.7.

## Lab 2: Inventory and connectivity
```ini
# inventory.ini
[local]
localhost ansible_connection=local ansible_python_interpreter=/home/mohammedfayizt/.local/bin/python3.12

[remote]
partner ansible_host=PARTNER_IP ansible_user=REMOTE_USER
```

```bash
ansible-inventory -i inventory.ini --graph
ansible -i inventory.ini local -m ansible.builtin.ping
ansible -i inventory.ini partner -m ansible.builtin.ping
ansible -i inventory.ini all -m ansible.builtin.setup -a 'filter=ansible_distribution*'
```

The `ping` module tests Ansible connectivity and Python execution, not ICMP echo. Local and partner connectivity were exercised; the partner account did not have general sudo rights.

## Lab 3: Basic Nginx playbook
```yaml
---
- name: Configure Nginx
  hosts: local
  become: true
  gather_facts: true

  tasks:
    - name: Install Nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true

    - name: Ensure Nginx is running at boot
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

```bash
ansible-playbook -i inventory.ini nginx.yml --syntax-check
ansible-playbook -i inventory.ini nginx.yml --check
ansible-playbook -i inventory.ini nginx.yml
systemctl status nginx
```

**Outcome:** Practiced YAML play structure, `hosts`, `become`, `tasks`, `apt` and `service`. Repeated runs should show `ok` for already-satisfied states rather than `changed`.

## Lab 4: Modules, ad-hoc commands and debugging
```bash
ansible local -m ansible.builtin.command -a 'hostname'
ansible local -m ansible.builtin.setup -a 'filter=ansible_os_family'
ansible-doc ansible.builtin.file
ansible-doc -s ansible.builtin.template
```

```yaml
- name: Inspect current user
  ansible.builtin.command: whoami
  register: whoami_result
  changed_when: false

- name: Show output
  ansible.builtin.debug:
    var: whoami_result.stdout
```

**Concepts demonstrated:** `command` vs `shell`; registered results; `changed_when`; task status `ok/changed/skipped/failed`; facts; idempotence; syntax check vs check mode vs actual execution.

## Lab 5: Variables, loops and conditions
```yaml
vars:
  packages:
    - git
    - curl
  install_tools: true

tasks:
  - name: Install tools when enabled
    ansible.builtin.apt:
      name: "{{ item }}"
      state: present
    loop: "{{ packages }}"
    when: install_tools | bool
```

**Discussion:** A `when` list is logical AND; explicit `or` is required for alternatives. `gather_facts` exposes OS data used later for cross-platform deployment.

## How the Ansible execution actually works

Ansible is installed on the **control node**. When a playbook is run, Ansible reads its inventory, selects the hosts matching `hosts`, evaluates variables and connects to those hosts. For most Linux modules, it transfers or invokes module code remotely, collects the result and prints a task status. The remote machine normally does **not** need Ansible installed, but it does need a suitable connection and (for many modules) Python.

For `localhost ansible_connection=local`, the target is the control machine itself; Ansible does not need SSH for that inventory entry. For `partner`, Ansible uses SSH with the remote user's permissions.

### How to read the play recap

| Status | Interpretation |
|---|---|
| `ok` | Task succeeded; no state change reported |
| `changed` | Task succeeded and reported a modification |
| `skipping` | Its condition did not match |
| `failed` | Task could not complete |
| `unreachable` | Connection could not be established |

For example, the first Nginx installation may report `changed`. Re-running the same playbook normally reports `ok` if Nginx is already installed and running. That is the practical meaning of **idempotence**.

### What `become: true` changes

Ansible initially connects as the inventory user. A task requiring package installation or editing `/etc` typically needs root privileges. `become: true` requests privilege escalation, usually through sudo; it does not bypass the target user's sudo policy. This is why the partner host can respond to an Ansible ping yet reject privileged tasks.

### `command` vs `shell`

```yaml
- name: Get uptime without a shell
  ansible.builtin.command: uptime
  changed_when: false

- name: Filter running processes using a pipeline
  ansible.builtin.shell: ps aux | grep '[n]ginx'
  changed_when: false
```

Use `command` when shell operators are unnecessary. Use `shell` for pipelines, redirection and shell-specific syntax. Both should be used carefully because they generally do not infer idempotence as well as state-oriented modules.

## Installation references

The installation above records **the method used in this lab**, not a universal installation procedure. For platform-specific prerequisites and updated alternatives, consult the official guides:

- [Ansible — Installing Ansible](https://docs.ansible.com/projects/ansible/latest/installation_guide/intro_installation.html)
- [pipx — Installation](https://pipx.pypa.io/stable/how-to/install-pipx.html)
- [uv — Installing and managing Python](https://docs.astral.sh/uv/guides/install-python/)

