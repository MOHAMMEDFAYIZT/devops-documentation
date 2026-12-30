# 3. Nginx Deployment and Configuration Management

## Objective
Build a reusable Ansible workflow to install Nginx, deploy a custom server configuration, validate it and recover from invalid configuration changes.

## Implementation flow
```text
Select hosts → gather OS facts → install package → ensure service
    → inspect existing config → render Jinja2 template
    → nginx -t → reload on change
    └── on task failure: attempt backup restore / invalid-file removal
```

## Main features
| Feature | Implementation |
|---|---|
| Dynamic targets | `target_hosts` extra variable |
| Cross-platform logic | Debian `apt`, Red Hat `dnf`, generic `package` fallback |
| Service management | Ensure Nginx started and enabled |
| Generated configuration | Jinja2 server block with configurable port, hostnames, headers and access log |
| Change detection | `register`, `changed`, handlers |
| Validation | `nginx -t` before applying the configuration |
| Recovery | `block/rescue` with template backup and conditional restore/remove |

## Example configuration values
```yaml
nginx_port: 8085
nginx_server_names:
  - localhost
  - demo.local
nginx_enable_access_log: true
nginx_headers:
  - { name: X-Application, value: Ansible-Demo }
  - { name: X-Environment, value: Development }
```

Port **8085** was used to avoid replacing EmployeeHub's existing Nginx site on port 80.

## Verification
```bash
ansible-playbook deploy-nginx.yml
sudo nginx -t
curl -i http://localhost:8085/
```

A local playbook run reported successful configuration generation, validation and Nginx reload. The recovery path was implemented, but should not be described as fully fault-injection-tested unless its failure scenario is separately demonstrated.

## Key takeaway
This lab progressed beyond package installation into **configuration lifecycle management**: generate, validate, apply only when changed, and attempt recovery on failure.
