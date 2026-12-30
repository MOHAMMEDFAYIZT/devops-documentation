# 1. Environment and Ansible Fundamentals

## Objective
Set up an Ansible control node and manage both local and SSH-connected Linux hosts without installing an Ansible agent on the managed host.

## Lab environment
| Component | Setup |
|---|---|
| Control node | Ubuntu 22.04.5 LTS |
| System Python | 3.10 |
| Ansible runtime | Python 3.12 via uv |
| Installation | pipx-isolated Ansible environment |
| Ansible | 14.7.0; ansible-core 2.21.7 |
| Targets | localhost and partner laptop |

## Architecture
```text
Control node (Ansible + inventory + playbooks)
   ├── local connection --> localhost
   └── SSH connection ---> partner host
```

The control node reads the inventory and playbook, connects to selected hosts, executes modules and reports each task's result.

## Commands demonstrated
```bash
ansible --version
ansible-inventory --graph
ansible all -m ansible.builtin.ping
ansible-playbook deploy-nginx.yml --syntax-check
```

## Key learning
- A playbook defines the desired state; modules perform individual operations.
- An inventory separates host selection from task logic.
- `become: true` enables privilege escalation where permitted.
- Modules such as `apt`, `service`, `file` and `template` are preferred over ad-hoc shell commands for predictable state management.
- Idempotence means repeated execution should avoid unnecessary changes when the desired state is already reached.

**Result:** Local Ansible execution was verified; SSH connectivity to the partner host was also practiced. Remote privileged deployment was constrained by the partner account's sudo permissions.
