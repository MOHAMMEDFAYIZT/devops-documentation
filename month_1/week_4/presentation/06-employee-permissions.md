# 06 — Employee Accounts and Linux Permission Automation

> **Evidence note:** The Week 4 repository does not contain the original employee-permission playbook. The Linux permission lab is known, but the Ansible code below is a **complete demonstration example**, not a verified verbatim copy of your executed employee-permission YAML. Replace it with the actual playbook when available.

## Goal
Manage employee accounts and group access consistently through Ansible while keeping administrative privileges restricted.

## Lab context
Accounts practiced in Linux administration included `tester`, `developer` and `devops`; the shared group was `project_team`. The `developer` account had a limited sudoers rule for checking SSH service status, while `devops` was used for sudo-capable administration.

## Lab 1: Create accounts, group and shared workspace
```yaml
---
- name: Manage employee access
  hosts: local
  become: true

  vars:
    team_group: project_team
    employees:
      - name: tester
        groups: [project_team]
      - name: developer
        groups: [project_team]
      - name: devops
        groups: [project_team]

  tasks:
    - name: Ensure shared group exists
      ansible.builtin.group:
        name: "{{ team_group }}"
        state: present

    - name: Ensure employee accounts exist
      ansible.builtin.user:
        name: "{{ item.name }}"
        groups: "{{ item.groups }}"
        append: true
        shell: /bin/bash
        state: present
      loop: "{{ employees }}"

    - name: Create shared project directory
      ansible.builtin.file:
        path: /srv/project_team
        state: directory
        owner: root
        group: "{{ team_group }}"
        mode: '2770'
```

`2770` gives owner/group full directory access, no access to others, and sets the directory's setgid bit so newly created items inherit its group (subject to filesystem behavior).

## Lab 2: Restrict sudo privileges
Example of a narrowly scoped sudoers file; do not use `NOPASSWD: ALL` for general access.

```yaml
    - name: Allow developer to inspect SSH service status only
      ansible.builtin.copy:
        dest: /etc/sudoers.d/developer-ssh-status
        owner: root
        group: root
        mode: '0440'
        content: |
          developer ALL=(root) /usr/bin/systemctl status ssh
        validate: '/usr/sbin/visudo -cf %s'
```

The command path and exact permitted arguments must match the target host's installed binaries and intended policy. `visudo` validates sudoers syntax before installation.

## Lab 3: SSH key authorization
```yaml
    - name: Install an existing employee public key
      ansible.posix.authorized_key:
        user: developer
        key: "{{ lookup('file', '/path/to/developer.pub') }}"
        state: present
```

This uses an existing public key and requires the `ansible.posix` collection.

## Lab 4: Verify access
```bash
ansible-playbook employee-permissions.yml --syntax-check
ansible-playbook employee-permissions.yml --check
ansible-playbook employee-permissions.yml
id developer
id devops
getent group project_team
stat -c '%U %G %a %n' /srv/project_team
sudo -l -U developer
sudo visudo -cf /etc/sudoers.d/developer-ssh-status
```

## Important boundaries
- Account/group membership is separate from filesystem permissions.
- SSH authentication is separate from sudo authorization.
- File `mode` controls owner/group/other access; special bits alter specific execution or directory behaviors.
- Avoid deleting existing users, homes or permissions during demonstrations without a rollback plan.
- For user removal, `state: absent` affects the user account; home-directory removal depends on additional module options.

## What still needs source verification
The exact employee permission playbook filename, target hosts, user list, permission paths, sudoers rules, execution output and cleanup steps. Do not present the demonstration YAML above as the original executed playbook until checked against the local file.
