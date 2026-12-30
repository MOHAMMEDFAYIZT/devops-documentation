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
