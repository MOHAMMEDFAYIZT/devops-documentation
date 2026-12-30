# Ansible Advanced Execution

## 1. Overview

Ansible provides execution controls to manage task placement,
concurrency, host batching and task progression across
multiple managed hosts.

| Keyword | Purpose |
|---|---|
| delegate_to | Changes task execution location |
| run_once | Executes a task once per host batch |
| serial | Divides hosts into execution batches |
| forks | Limits concurrent Ansible workers |
| strategy | Controls task progression across hosts |
| throttle | Restricts task-specific concurrency |

## 2. Default Execution Behaviour

By default, Ansible uses the linear execution strategy with
a maximum of five forks.

Consider three tasks and four managed hosts.

```text
Task A -> All hosts
             |
             v
Task B -> All hosts
             |
             v
Task C -> All hosts
```

Each task completes across the active host batch before
Ansible proceeds to the next task.

Execution concurrency is limited by the available workers.

## 3. Task Delegation

The delegate_to keyword executes a task on a different
machine without changing the original target host.

### Example

```yaml
---
- name: Understand task delegation
  hosts: remote
  gather_facts: false

  tasks:
    - name: Get remote hostname
      ansible.builtin.command: hostname
      register: remote_hostname
      changed_when: false

    - name: Get control node hostname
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

### Execution Output

```text
TASK [Get remote hostname]
ok: [partner]

TASK [Get control node hostname]
ok: [partner -> localhost]
```

The original inventory host remains partner, but the delegated
command executes on localhost.

The task result is associated with the original inventory host.

### Important Behaviour

Delegation does not reduce the number of task executions.

If a play targets 100 hosts, a task delegated to localhost
normally executes 100 times on localhost.

Ansible does not need to connect to the original remote host
to redirect the delegated task. The control node schedules
the task directly on the delegated machine.

### Practical Use Cases

- Updating load balancer configuration.
- Sending deployment notifications.
- Performing operations on the control node.
- Managing shared infrastructure.

## 4. Single Execution Using run_once

The run_once keyword executes a task using the first available
host in the current batch instead of executing it separately
for every host.

```yaml
- name: Execute once on control node
  ansible.builtin.command: hostname
  delegate_to: localhost
  run_once: true
  changed_when: false
```

### Execution Comparison

For a play targeting 100 hosts:

| Configuration | Executions |
|---|---|
| No delegation or run_once | 100 on respective hosts |
| delegate_to: localhost | 100 on localhost |
| run_once: true | 1 on the selected host |
| Delegation with run_once | 1 on localhost |

This comparison assumes a single host batch and the linear
strategy.

Registered results and facts from a run_once task are normally
applied to the active hosts in the same batch.

### Practical Use Cases

- Database migrations.
- Deployment notifications.
- Shared configuration generation.
- One-time infrastructure operations.

### Limitation

When serial is configured, run_once executes once per batch,
not once for the entire play.

To execute a task only for the first host in the entire play:

```yaml
when: inventory_hostname == ansible_play_hosts_all[0]
```

This condition depends on the selected first host reaching
the task successfully.

## 5. Serial Execution

The serial keyword divides targeted hosts into batches.

Each batch completes the entire play before the next batch
begins.

```yaml
---
- name: Rolling deployment
  hosts: all
  become: true
  serial: 2

  tasks:
    - name: Restart nginx
      ansible.builtin.service:
        name: nginx
        state: restarted
```

### Execution Model

For six hosts and three tasks:

```text
Batch 1: Host 1, Host 2
         Task A -> Task B -> Task C

Batch 2: Host 3, Host 4
         Task A -> Task B -> Task C

Batch 3: Host 5, Host 6
         Task A -> Task B -> Task C
```

### Supported Configurations

Fixed batch size:

```yaml
serial: 2
```

Percentage-based batch size:

```yaml
serial: "25%"
```

Progressively increasing batch sizes:

```yaml
serial:
  - 1
  - 2
  - 5
```

The last configuration processes one host, then two hosts,
then batches of five until all hosts are processed.

### Practical Use Cases

- Rolling application deployments.
- Operating system updates.
- Gradual configuration rollouts.
- Reducing simultaneous service disruption.

Serial alone does not guarantee zero downtime. Load balancing,
health checks and sufficient remaining capacity are also
required.

## 6. Forks

Ansible creates worker processes on the control node to
execute tasks concurrently across managed hosts.

The forks setting defines the maximum number of concurrent
workers.

The default value is five.

### Configuration

Inside ansible.cfg:

```ini
[defaults]
forks = 10
```

Command-line override:

```bash
ansible-playbook execution-lab.yml -f 10
```

### Execution Model

Consider six managed hosts and forks set to two.

Under the linear strategy:

```text
Task A:
    Host 1, Host 2
    Host 3, Host 4
    Host 5, Host 6

Task B:
    Host 1, Host 2
    Host 3, Host 4
    Host 5, Host 6
```

This is a simplified representation.

When a worker finishes, another waiting host can be scheduled
without waiting for the other worker to finish.

Ansible worker processes exist on the control node.
They communicate with managed hosts using the configured
connection mechanism.

Increasing forks can improve execution speed but increases
control node resource consumption and concurrent connections.

### Forks vs Serial

| Forks | Serial |
|---|---|
| Controls worker concurrency | Controls host batch size |
| Configured through CLI or ansible.cfg | Configured at play level |
| Limits concurrent task execution | Each batch completes the play |
| Used for performance management | Used for controlled deployments |

For example:

```yaml
serial: 20
```

```ini
forks = 5
```

Ansible processes batches of 20 hosts with a maximum of five
concurrent workers.

## 7. Execution Strategies

The strategy keyword controls how hosts progress through
the tasks of a play.

### Linear Strategy

```yaml
strategy: linear
```

This is the default strategy.

All active hosts in the current batch finish the current task
before proceeding to the next task.

```text
Host 1: Task A -> Wait ------> Task B -> Task C
Host 2: Task A (slow) -------> Task B -> Task C
```

### Free Strategy

```yaml
strategy: free
```

Hosts progress independently without waiting for other hosts
to complete the same task.

```text
Host 1: Task A -> Task B -> Task C -> Done
Host 2: Task A (slow) -> Task B -> Task C -> Done
```

The task order on each individual host is preserved.

Execution remains subject to worker availability and the
configured host batch size.

### Strategy Comparison

| Linear | Free |
|---|---|
| Synchronizes hosts between tasks | Hosts progress independently |
| Predictable task progression | Reduces unnecessary waiting |
| Default strategy | Explicit configuration required |
| Supports run_once | Does not properly support run_once |

The free strategy is suitable when hosts can be configured
independently without cross-host task dependencies.

## 8. Throttle

The throttle keyword limits concurrent workers for a specific
task, block or play.

```yaml
tasks:
  - name: Normal operation
    ansible.builtin.command: hostname

  - name: Restricted operation
    ansible.builtin.command: sleep 10
    throttle: 1

  - name: Normal operation
    ansible.builtin.command: uptime
```

If forks is set to six, the restricted task still executes
on only one host at a time.

Other tasks retain their normal concurrency.

Throttle cannot increase concurrency beyond the configured
forks or active serial batch size.

### Practical Use Cases

- Preventing simultaneous access to shared resources.
- Restricting concurrent API requests.
- Reducing database load.
- Avoiding concurrent delegated file modifications.

## 9. Practical Execution Lab

### execution-lab.yml

```yaml
---
- name: Understand multi-host execution
  hosts: all
  gather_facts: false
  strategy: linear

  tasks:
    - name: Display current inventory host
      ansible.builtin.debug:
        msg: "Processing {{ inventory_hostname }}"

    - name: Execute on control node for every host
      ansible.builtin.command: hostname
      delegate_to: localhost
      changed_when: false

    - name: Execute once on control node
      ansible.builtin.command: hostname
      delegate_to: localhost
      run_once: true
      changed_when: false

    - name: Simulate a long-running operation
      ansible.builtin.command: sleep 5
      changed_when: false

    - name: Report completion
      ansible.builtin.debug:
        msg: "{{ inventory_hostname }} completed"
```

### Default Execution

```bash
ansible-playbook execution-lab.yml
```

### Restrict Worker Concurrency

```bash
ansible-playbook execution-lab.yml -f 1
```

### Test Serial Execution

Add at play level:

```yaml
serial: 1
```

Observe that the entire play completes for each host
individually.

The run_once task also executes once for each batch.

### Test Free Strategy

Remove serial and replace the strategy with:

```yaml
strategy: free
```

Remove the run_once task before testing the free strategy.

### Test Throttle

Add throttle to the sleep task:

```yaml
- name: Simulate a long-running operation
  ansible.builtin.command: sleep 5
  throttle: 1
  changed_when: false
```

The lab does not introduce persistent system changes.

## 10. Execution Control Reference

| Setting | Scope | Responsibility |
|---|---|---|
| hosts | Play | Target host selection |
| delegate_to | Task | Execution location |
| run_once | Task | Single execution per batch |
| serial | Play | Host batching |
| forks | Configuration / CLI | Worker concurrency |
| strategy | Play | Task progression |
| throttle | Task / Block / Play | Additional concurrency limit |

These mechanisms control how automation executes rather
than the operation performed by the automation module.