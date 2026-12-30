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

**Conclusion:** The week's progression was from basic state management to maintainable Ansible automation with dynamic configuration, failure handling, scheduled operations and multi-host execution controls.

## Understanding the default task execution model

With the usual `linear` strategy, Ansible schedules **Task A** across the active hosts, waits for the relevant hosts to finish, then proceeds to **Task B**. This does not mean every task runs on every machine at exactly the same instant: the `forks` setting limits concurrency.

```text
Host 1: Task A ── Task B ── Task C
Host 2: Task A ── Task B ── Task C
Host 3: Task A ── Task B ── Task C
         ^ hosts progress by task under linear strategy
```

## Why delegation can be surprising

Consider a play targeting 100 remote hosts. Ansible still creates a task instance for each target host. `delegate_to: localhost` changes the execution destination of those instances to localhost, so the same local command can run 100 times. The result remains associated with each original host.

`run_once: true` changes the number of task executions for the current batch under the linear strategy. When `serial` divides the play into batches, `run_once` may run once **per batch**, not once for all 100 hosts.

## How `serial`, `forks` and `throttle` differ

| Control | Question it answers |
|---|---|
| `serial: 2` | How many hosts belong to the current rolling-deployment batch? |
| `forks: 10` | How many worker processes may run concurrently? |
| `throttle: 2` | How many instances of this task may run concurrently? |
| `strategy: free` | Can one host advance to the next task without waiting for other hosts? |

For example, `serial: 2` with `forks: 10` still processes only two hosts in a batch. Increasing forks cannot override the host batch limit.

## Failure-handling behavior

A failed task normally stops further work for the affected host. `ignore_errors` can allow later tasks to continue, but it does not mean the operation succeeded. `failed_when` changes what Ansible considers failure, while `changed_when` changes only the change-reporting status. `block/rescue` provides structured recovery when tasks fail.

**Practical takeaway:** Execution controls are especially useful when applying changes to many servers, where shared operations, rolling batches and concurrency limits affect safety and consistency.

