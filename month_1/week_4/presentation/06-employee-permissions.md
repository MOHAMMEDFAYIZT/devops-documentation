# 06 — Linux Users, Groups and Permissions Automation

## Objective
Automate Linux user creation, group memberships, restricted sudo access and shared project-directory permissions using an Ansible playbook.

## Lab setup
- **Target:** `local` inventory group; privilege escalation enabled with `become: true`.
- **Users:** `tester`, `developer`, `devops`.
- **Project group:** `project_team`.
- **Shared directory:** `/opt/devops_lab`.
- **Application log:** `/opt/devops_lab/app_status.txt`.

## Complete lab playbook

The following is the lab playbook with YAML indentation and spacing corrected so it can be run as a valid Ansible playbook.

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
          developer ALL=(root) /usr/bin/systemctl status ssh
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

## How the playbook works

### 1. Create the project group
The `group` module ensures `project_team` exists. The `present` state avoids creating a duplicate group on subsequent runs.

### 2. Create users and manage group membership
The `user` module runs once per entry in `lab_users` using `loop` and `item.name` / `item.groups`.

| User | Supplementary groups specified | Purpose |
|---|---|---|
| `tester` | None | User without project-group access |
| `developer` | `project_team` | Shared project access |
| `devops` | `sudo`, `project_team` | Project access and administrative group membership |

`shell: /bin/bash` sets the login shell, while `create_home: true` creates a home directory when the account is created.

**Important:** `append: false` makes the specified supplementary group list authoritative. Existing supplementary memberships not listed can be removed. This is intentional for a controlled lab, but needs care with pre-existing accounts.

### 3. Configure restricted sudo for the developer
The `copy` module creates `/etc/sudoers.d/developer_ssh` containing:

```sudoers
developer ALL=(root) /usr/bin/systemctl status ssh
```

This permits the developer account to run the specified `systemctl status ssh` command as root through sudo, without granting general administrative privileges. The file uses root ownership and mode `0440`. `validate: '/usr/sbin/visudo -cf %s'` checks sudoers syntax before replacing the destination.

### 4. Create a group-accessible project directory
The `file` module creates `/opt/devops_lab` with owner `devops`, group `project_team`, and mode `0770`.

| Permission | Access |
|---|---|
| Owner (`devops`) | Read, write and traverse |
| Group (`project_team`) | Read, write and traverse |
| Others | No access |

For directories, the execute bit allows traversal. Membership in `project_team` therefore gives the developer access to this directory, while the tester is excluded by these permission bits.

### 5. Create the application status log
The final `copy` task creates `app_status.txt` with sample INFO, SUCCESS and ERROR entries. The file is owned by `devops:project_team` and uses `0660`: read/write for owner and group, no access for others.

The log demonstrates how a shared project group can be used to control access to application files without granting all users access.

## Concepts covered

| Concept | Where it appears |
|---|---|
| Privilege escalation | `become: true` |
| Playbook variables | `project_group`, `lab_directory`, `lab_users` |
| Lists and dictionaries | `lab_users` |
| Loops | `loop: "{{ lab_users }}"` |
| Account and group modules | `user`, `group` |
| Supplementary group replacement | `append: false` |
| Restricted sudo | `/etc/sudoers.d/developer_ssh` |
| Syntax validation | `visudo -cf %s` |
| Filesystem ownership and permissions | `file`, `copy`, `0770`, `0660` |

## Outcome
The lab demonstrates declarative management of Linux identities and access: users are assigned specific groups, developer sudo access is limited to one command, and shared project files are accessible through group ownership rather than broad permissions.
