# 05 — Advanced Execution, Delegation and Weekly Results

## Lab 1: Delegated execution
```yaml
---
- name: Understand task delegation
  hosts: remote
  gather_facts: false

  tasks:
    - name: Get remote machine hostname
      ansible.builtin.command: hostname
      register: remote_hostname
      changed_when: false

    - name: Get control machine hostname
      ansible.builtin.command: hostname
      delegate_to: localhost
      register: local_hostname
      changed_when: false

    - name: Display results
      ansible.builtin.debug:
        msg:
          - "Remote: {{ remote_hostname.stdout }}"
          - "Local: {{ local_hostname.stdout }}"
```

Observed output included `ok: [partner]` for the remote task and `ok: [partner -> localhost]` for the delegated task.

**Key point:** `delegate_to` changes *where* a task runs, not how many inventory hosts schedule it. A delegated task in a 100-host play normally runs 100 times on localhost.

## Lab 2: run_once
```yaml
- name: Execute a shared action once per batch
  ansible.builtin.command: hostname
  delegate_to: localhost
  run_once: true
  changed_when: false
```

Under the default linear strategy, `run_once` executes once for the active batch; with `serial`, it can execute again for each batch. For exactly once across an entire play, use an explicit host condition when appropriate.

## Lab 3: Serial / rolling execution
```yaml
---
- name: Rolling Nginx restart
  hosts: all
  become: true
  serial: 2

  tasks:
    - name: Restart Nginx
      ansible.builtin.service:
        name: nginx
        state: restarted
```

For six hosts, Ansible completes the play for hosts 1–2, then 3–4, then 5–6. This limits blast radius during rolling changes. This is a demonstration example, not a claim of a six-host deployment.

## Lab 4: Forks, strategy and throttle
```ini
# ansible.cfg
[defaults]
forks = 10
```

```yaml
- name: Compare host execution behavior
  hosts: all
  strategy: linear
  tasks:
    - name: Simulate a limited-concurrency task
      ansible.builtin.command: hostname
      changed_when: false
      throttle: 2
```

- `forks`: maximum concurrent Ansible workers (default generally 5).
- `strategy: linear`: advance task by task across the current host batch.
- `strategy: free`: each host may advance independently.
- `throttle`: cap concurrency for a specific task/block.
- `serial`: cap the active host batch.

## Lab 5: Failure control and useful commands
```yaml
- name: Check Nginx syntax
  ansible.builtin.command: nginx -t
  register: syntax_result
  changed_when: false
  failed_when: syntax_result.rc != 0
```

```bash
ansible-playbook deploy-nginx.yml --syntax-check
ansible-playbook deploy-nginx.yml --check
ansible-playbook deploy-nginx.yml --list-hosts
ansible-playbook deploy-nginx.yml --limit localhost
ansible-playbook deploy-nginx.yml -e 'target_hosts=local'
```

Other topics practiced: `ignore_errors`, `block/rescue`, `pre_tasks`, handler notification, variable precedence and facts.

## Week 4 results and limits
| Area | Result |
|---|---|
| Ansible environment | Isolated runtime installed and verified |
| Host connectivity | Local and partner ping tested |
| Nginx | Local template deployment, syntax validation and reload observed |
| Roles | Nginx and system-automation role structure studied and used |
| Scheduling | Health-check script, oneshot service and cron workflow developed |
| Execution | Delegation tested; batching and concurrency patterns studied |
| Remote privilege | Partner sudo restriction encountered |
| Recovery | Rollback implemented; deliberate failure-injection evidence not available |

**Mentor conclusion:** The week's progression was from basic state management to maintainable Ansible automation with dynamic configuration, failure handling, scheduled operations and multi-host execution controls.
