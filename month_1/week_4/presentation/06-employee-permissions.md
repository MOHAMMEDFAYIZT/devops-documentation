# 6. Employee / User Permission Automation

## Objective
Document the Linux employee-account and permission-management exercise alongside the Week 4 Ansible presentation.

## Scope of the exercise
The permission lab covered Linux user and group administration, directory ownership, standard permission modes, sudo privileges and the difference between an authenticated SSH session and authorized privileged operations.

## Permission model
```text
Linux account
   ├── primary / supplementary groups
   ├── file and directory owner/group
   ├── read, write, execute permissions
   └── sudo policy (only explicitly allowed commands)
```

## Relevant Ansible modules
| Module | Automation purpose |
|---|---|
| `ansible.builtin.user` | Create, modify or remove user accounts |
| `ansible.builtin.group` | Manage groups |
| `ansible.builtin.file` | Set file ownership and modes |
| `ansible.builtin.copy` | Deploy a controlled sudoers configuration |
| `ansible.posix.authorized_key` | Manage SSH public keys (collection-dependent) |

### Representative permission task
```yaml
- name: Ensure project group exists
  ansible.builtin.group:
    name: project_team
    state: present

- name: Ensure employee is in project group
  ansible.builtin.user:
    name: developer
    groups: project_team
    append: true
```

This is an **illustrative snippet**, not a claim that these exact tasks were present in the original employee-permission playbook.

## Validation approach
```bash
id developer
getent group project_team
ls -ld /path/to/project
sudo -l -U developer
```

For sudoers changes, validate syntax with `visudo -cf <file>` before relying on a new policy. Do not deploy unrestricted sudo access as a convenience.

## Evidence status
The existing Week 4 GitHub tree does not contain a dedicated employee-permission playbook or documentation. This page captures the known permission-management learning and a safe Ansible pattern. **The exact employee-permission playbook tasks, run output and final results have not been verified from source**, so they should be added after reviewing the original YAML.

## Mentor takeaway
Permission automation requires separating account creation, group membership, filesystem access and sudo authorization. Each layer should be validated independently and configured with least privilege.
