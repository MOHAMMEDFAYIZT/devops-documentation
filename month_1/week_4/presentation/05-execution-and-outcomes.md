# 5. Advanced Execution and Weekly Outcomes

## Execution controls studied
| Feature | Behavior | Use case |
|---|---|---|
| `delegate_to` | Runs a host's task on another machine | Centralized operations |
| `run_once` | Executes once per active batch under the linear strategy | Shared actions |
| `serial` | Processes hosts in batches | Rolling deployments |
| `forks` | Limits parallel workers | Concurrency control |
| `strategy` | Controls task progression | Linear vs free execution |
| `throttle` | Limits concurrency for selected tasks | Protect shared resources |

## Delegation experiment
```yaml
- name: Get control node hostname
  ansible.builtin.command: hostname
  delegate_to: localhost
  register: local_hostname
  changed_when: false
```

With a play targeting `partner`, output showed `partner -> localhost`: execution happened locally while the task remained associated with the original inventory host.

**Important:** A delegated task normally still runs once per target host. For 100 targets, `delegate_to: localhost` can cause 100 local executions. `run_once` reduces this to one execution per batch under the linear strategy.

## Week 4 outcomes
1. Established a reusable Ansible environment and inventory.
2. Managed local and remote connectivity with SSH and Vault.
3. Implemented dynamic Nginx deployment, validation, handlers and rollback logic.
4. Refactored tasks into roles and reusable task files.
5. Automated health-check script deployment, systemd execution and cron scheduling.
6. Practiced execution placement, batching and concurrency controls.

## Limitations and next steps
- Remote privileged changes depend on the target user's sudo permissions.
- A successful `nginx -t` confirms syntax, not full application behavior.
- Rollback logic should be tested with a deliberately invalid configuration.
- Extend role tests and apply the structure to EmployeeHub deployment.

**Mentor summary:** The main progression was from basic Ansible tasks to reusable, safer infrastructure automation with validation, scheduling and execution controls.
