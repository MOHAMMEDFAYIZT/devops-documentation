# 02 — Configuration, Inventory, Vault, SSH and Permissions

## Lab 1: Project configuration and dynamic targets
```ini
# ansible.cfg
[defaults]
inventory = ./inventory.ini
vault_password_file = ~/.config/ansible/vault-pass
```

```yaml
---
- name: Target selected hosts
  hosts: "{{ target_hosts | default('local') }}"
  gather_facts: true
  tasks:
    - ansible.builtin.debug:
        msg: "Managing {{ inventory_hostname }} on {{ ansible_facts['distribution'] }}"
```

```bash
ansible-config dump --only-changed
ansible-inventory --graph
ansible-playbook example.yml -e 'target_hosts=local'
ansible-playbook example.yml -e 'target_hosts=partner'
```

The configuration file is discovered from the working directory (or configured search locations), not automatically from the playbook's directory. Inventory groups and host aliases are user-defined.

## Lab 2: Host variables and Ansible Vault
```text
ansible-lab/
├── ansible.cfg
├── inventory.ini
├── host_vars/
│   ├── localhost.yml
│   └── partner.yml
└── group_vars/
    └── all.yml
```

```bash
ansible-vault create host_vars/localhost.yml
ansible-vault create host_vars/partner.yml
ansible-vault view host_vars/partner.yml
ansible-vault edit host_vars/partner.yml
ansible-playbook deploy-nginx.yml --vault-password-file ~/.config/ansible/vault-pass
```

Vault encrypts files at rest; the separate password file is not committed. A decryption failure was encountered and resolved by aligning the encrypted files with the correct Vault password. Variable sources covered: play vars, role defaults, inventory variables, host/group vars and `-e` overrides.

## Lab 3: SSH key distribution
```bash
ssh-keygen -t ed25519
ssh-copy-id REMOTE_USER@PARTNER_IP
ssh REMOTE_USER@PARTNER_IP
ansible partner -m ansible.builtin.ping
```

Representative playbook to distribute an **existing** public key:

```yaml
---
- name: Authorize control node public key
  hosts: partner
  gather_facts: false
  tasks:
    - name: Add existing public key to authorized_keys
      ansible.posix.authorized_key:
        user: "{{ ansible_user }}"
        state: present
        key: "{{ lookup('file', lookup('env', 'HOME') + '/.ssh/id_ed25519.pub') }}"
```

The authorized_key module requires the relevant collection. A working SSH login does not imply permission to use `sudo`.

## Lab 4: Linux users, groups, modes and sudo
The Linux access lab used accounts such as `tester`, `developer` and `devops`, with the `project_team` group and restricted sudo rules.

```bash
id developer
groups developer
getent group project_team
ls -ld /path/to/project
sudo -l -U developer
sudo visudo -f /etc/sudoers.d/developer
```

| Mode | Meaning |
|---|---|
| `0644` | Owner read/write; group and others read |
| `0755` | Owner full; group and others read/execute |
| `0700` | Owner only |
| setuid | Execute with file owner's effective user ID |
| setgid | Execute with group ID on executable files; directory inheritance behavior |
| sticky bit | Restricts deletion/renaming within shared directories |

The leading octal digit represents special bits. Sudo rules should be narrowly scoped and checked with `visudo`.

## Lab 5: Troubleshooting privileges
- SSH success + `become: true` failure = investigate sudo permissions and escalation credentials.
- Vault decryption failure = check correct password source, not just SSH access.
- Interpreter warning = set `ansible_python_interpreter` when a stable remote path is needed.

**Outcome:** Practiced configuration discovery, secret handling, host selection, SSH access and Linux permission boundaries.

## How variables are resolved in the lab

The same playbook can operate on multiple hosts without hardcoding their details. The inventory identifies the machine, `host_vars/partner.yml` supplies host-specific settings, and `group_vars/all.yml` supplies shared values. The playbook then references variables through Jinja2 expressions.

```yaml
- name: Display selected host and port
  ansible.builtin.debug:
    msg: "Host={{ inventory_hostname }}, port={{ nginx_port }}"
```

`inventory_hostname` is the inventory alias, not necessarily the OS hostname. Ansible variable precedence has multiple levels; in this lab, command-line extra variables such as `-e nginx_port=8086` can override ordinary play and role defaults.

### Why Vault and SSH keys are different

SSH keys authenticate the connection to the remote machine. Vault protects sensitive values stored in Ansible files. Vault does **not** replace SSH authentication, and a working SSH key does **not** automatically provide a sudo password or administrative permissions.

### What directory permissions actually mean

A file's execute bit permits execution when the file is otherwise executable. On a directory, execute means **traverse/search**, not “run the directory.” Thus a user may need execute permission on every parent directory to reach a file, even when the file itself is readable.

```bash
namei -l /srv/project_team
stat -c '%A %a %U:%G %n' /srv/project_team
```

For a shared directory, `2770` is often useful: the leading `2` sets setgid on the directory, while `770` grants full access to owner and group but none to others. The group inheritance behavior does not itself guarantee that every new file is group-writable; the creating process's mode and umask also matter.

### Safe validation sequence

First verify the account and groups with `id` and `getent`. Then inspect ownership and modes with `stat` or `ls -l`. Finally test permitted commands as the intended user, rather than assuming that group membership and sudo access are equivalent.

