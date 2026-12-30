# 2. Inventory, Security and Permissions

## Host management
A project-level `ansible.cfg` selected `inventory.ini` and the Vault password file, reducing repeated CLI arguments.

```ini
[defaults]
inventory = ./inventory.ini
vault_password_file = ~/.config/ansible/vault-pass
```

Inventory groups enabled targeting localhost, the partner host or a larger host set. Playbooks used dynamic targeting:

```yaml
hosts: "{{ target_hosts | default('local') }}"
```

```bash
ansible-playbook deploy-nginx.yml -e "target_hosts=local"
```

## Variables and secrets
- `host_vars/` and `group_vars/` organize host- and group-specific values.
- Ansible Vault encrypts sensitive YAML variables at rest.
- The Vault password file was stored outside the project repository.
- Extra variables allow runtime overrides; role defaults provide reusable baseline values.

## Linux access and permissions
The lab also explored Linux users, groups, ownership, `chmod`, `chown`, sudoers rules, and the special permission bits (setuid, setgid and sticky bit). These are operating-system permissions, distinct from Ansible's own connection and privilege-escalation settings.

## Practical security lessons
- SSH authentication does **not** automatically grant sudo.
- `become` requires the remote account to have appropriate escalation rights.
- Apply least privilege instead of giving every automation user unrestricted root access.
- Keep secrets and credentials out of committed Markdown and playbooks.

**Result:** Local/remote connectivity and encrypted host-variable handling were exercised. A partner-host privilege limitation was identified during testing.
