# Advanced Jinja2 Templates in Ansible

## 1. Overview

Jinja2 is a templating engine used by Ansible to generate
dynamic configuration files using variables, conditions,
loops and filters.

Previously, we used simple variable substitution.

```jinja2
listen {{ nginx_port }};
```

We extended our existing Nginx automation to support:

- Multiple server names.
- Conditional access logging.
- Dynamic HTTP response headers.
- List and dictionary processing.
- Runtime configuration overrides.

## 2. Project Structure

```text
ansible-lab/
├── deploy-nginx.yml
└── templates/
    └── nginx.conf.j2
```

The existing deployment, validation and rollback logic
is retained.

Only the variables and template are extended.

## 3. Updated Playbook Variables

File: `deploy-nginx.yml`

```yaml
vars:
  package_state: present
  nginx_port: 8085
  nginx_config: /etc/nginx/conf.d/ansible-demo.conf

  nginx_server_names:
    - localhost
    - demo.local

  nginx_enable_access_log: true

  nginx_headers:
    - name: X-Application
      value: Ansible-Demo

    - name: X-Environment
      value: Development
```

### Variable Types

| Variable | Type |
|---|---|
| package_state | String |
| nginx_port | Integer |
| nginx_config | String |
| nginx_server_names | List of strings |
| nginx_enable_access_log | Boolean |
| nginx_headers | List of dictionaries |

The variable names are user-defined.

## 4. Jinja2 Syntax

Jinja2 provides three commonly used syntax forms.

### Expressions

```jinja2
{{ variable }}
```

Used to evaluate an expression and insert its value
into the generated file.

Example:

```jinja2
listen {{ nginx_port }};
```

### Statements

```jinja2
{% statement %}
```

Used for control structures such as conditions and loops.

Examples:

```jinja2
{% if condition %}
{% endif %}
```

```jinja2
{% for item in items %}
{% endfor %}
```

### Comments

```jinja2
{# This is a Jinja2 comment #}
```

Jinja2 comments are not included in the generated file.

## 5. Jinja2 Filters

Filters transform or process values.

General syntax:

```jinja2
{{ variable | filter }}
```

The pipe symbol passes the value on its left
to the filter on its right.

Conceptually:

```text
Input value
     |
     v
   Filter
     |
     v
Processed value
```

### join Filter

Our variable:

```yaml
nginx_server_names:
  - localhost
  - demo.local
```

Nginx expects multiple server names to be separated
by spaces.

Template:

```jinja2
server_name {{ nginx_server_names | join(' ') }};
```

Processing:

```text
["localhost", "demo.local"]
              |
              v
          join(' ')
              |
              v
      localhost demo.local
```

Generated configuration:

```nginx
server_name localhost demo.local;
```

### Common Filters

| Filter | Input | Output |
|---|---|---|
| lower | "HELLO" | "hello" |
| upper | "hello" | "HELLO" |
| int | "8085" | 8085 |
| bool | "false" | false |
| length | [10, 20, 30] | 3 |
| join(' ') | ["a", "b"] | "a b" |
| default(8085) | Undefined | 8085 |

The bool filter is provided by Ansible's templating
environment.

### Chaining Filters

Multiple filters can be applied sequentially.

```jinja2
{{ server_name | default('localhost') | lower }}
```

Execution:

1. Use localhost if server_name is undefined.
2. Convert the resulting string to lowercase.

The default filter normally handles undefined values,
not every empty or false value.

## 6. Multiple Nginx Server Names

An Nginx server block can respond to multiple hostnames.

```nginx
server {
    listen 8085;
    server_name localhost demo.local;
}
```

Both names can match the same server block.

Conceptually:

```text
localhost:8085 ----+
                   |
                   v
             Nginx server block
                   ^
                   |
demo.local:8085 ---+
```

The server_name directive is used during virtual
server selection.

A single Nginx instance can also contain multiple
server blocks for different applications.

```nginx
server {
    listen 80;
    server_name app1.example.com;
}

server {
    listen 80;
    server_name app2.example.com;
}
```

Nginx can select the appropriate server block
based on the listening address, port and requested
hostname.

Important:

- server_name does not create DNS records.
- server_name localhost does not restrict network access.
- Multiple names can point to the same application.
- Different server blocks can serve different applications.

To test a hostname without configuring DNS:

```bash
curl -i -H "Host: demo.local" http://127.0.0.1:8085/
```

## 7. Conditional Statements

Jinja2 conditions control which content appears
inside the generated configuration file.

Variable:

```yaml
nginx_enable_access_log: true
```

Template:

```jinja2
{% if nginx_enable_access_log | bool %}
access_log /var/log/nginx/ansible-demo-access.log;
{% else %}
access_log off;
{% endif %}
```

When the variable is true:

```nginx
access_log /var/log/nginx/ansible-demo-access.log;
```

When the variable is false:

```nginx
access_log off;
```

Only the selected branch appears in the generated file.

### Conditional Syntax

```jinja2
{% if condition %}
    content
{% elif another_condition %}
    alternative content
{% else %}
    default content
{% endif %}
```

The if, elif, else and endif keywords are
predefined Jinja2 syntax.

### Why Use the bool Filter?

Command-line variables supplied using key=value
syntax are generally strings.

Example:

```bash
ansible-playbook deploy-nginx.yml \
  -e "nginx_enable_access_log=false"
```

The value may be received as the string "false".

The bool filter converts recognized Boolean values
into actual Boolean values.

This ensures that the intended condition is evaluated.

## 8. Ansible when vs Jinja2 if

These are different mechanisms.

### Ansible when

```yaml
- name: Install Nginx
  ansible.builtin.apt:
    name: nginx
    state: present
  when: ansible_facts['os_family'] == "Debian"
```

Controls whether an Ansible task executes.

### Jinja2 if

```jinja2
{% if nginx_enable_access_log | bool %}
access_log /var/log/nginx/ansible-demo-access.log;
{% endif %}
```

Controls which content appears inside a rendered file.

| Feature | Ansible when | Jinja2 if |
|---|---|---|
| Purpose | Conditional task execution | Conditional content generation |
| Location | Playbook or task file | Template |
| Result | Execute or skip task | Include or omit content |

## 9. Jinja2 Loops

Loops generate repeated content inside a template.

General syntax:

```jinja2
{% for item in items %}
    {{ item }}
{% endfor %}
```

The loop variable name is user-defined.

### List Example

Variables:

```yaml
packages:
  - nginx
  - postgresql
  - git
```

Template:

```jinja2
{% for package in packages %}
{{ package }}
{% endfor %}
```

Generated output:

```text
nginx
postgresql
git
```

## 10. Iterating Through Dictionaries

Our Nginx header configuration:

```yaml
nginx_headers:
  - name: X-Application
    value: Ansible-Demo

  - name: X-Environment
    value: Development
```

This is a list containing two dictionaries.

Template:

```jinja2
{% for header in nginx_headers %}
add_header {{ header.name }} "{{ header.value }}";
{% endfor %}
```

### First Iteration

Current value of header:

```yaml
name: X-Application
value: Ansible-Demo
```

Generated content:

```nginx
add_header X-Application "Ansible-Demo";
```

### Second Iteration

Current value of header:

```yaml
name: X-Environment
value: Development
```

Generated content:

```nginx
add_header X-Environment "Development";
```

### Dictionary Access

Both forms can be used for these dictionary keys:

```jinja2
{{ header.name }}
```

```jinja2
{{ header['name'] }}
```

Bracket notation is useful when a dictionary key
conflicts with an existing object attribute.

## 11. Ansible Loop vs Jinja2 Loop

### Ansible Task Loop

```yaml
- name: Install packages
  ansible.builtin.apt:
    name: "{{ item }}"
    state: present
  loop:
    - nginx
    - git
```

The module executes for each loop item.

### Jinja2 Loop

```jinja2
{% for header in nginx_headers %}
add_header {{ header.name }} "{{ header.value }}";
{% endfor %}
```

The loop generates multiple lines inside a single
rendered configuration file.

| Feature | Ansible loop | Jinja2 for |
|---|---|---|
| Purpose | Repeat task execution | Repeat generated content |
| Location | Task file | Template |
| Default loop variable | item | User-defined |
| Module execution | Repeated | Not repeated by the template loop |

## 12. Complete Advanced Nginx Template

File: `templates/nginx.conf.j2`

```jinja2
server {
    listen {{ nginx_port }};
    server_name {{ nginx_server_names | join(' ') }};

    {% if nginx_enable_access_log | bool %}
    access_log /var/log/nginx/ansible-demo-access.log;
    {% else %}
    access_log off;
    {% endif %}

    {% for header in nginx_headers %}
    add_header {{ header.name }} "{{ header.value }}";
    {% endfor %}

    location / {
        default_type text/plain;
        return 200 "Welcome to {{ inventory_hostname }}";
    }
}
```

The inventory_hostname variable is automatically
provided by Ansible.

All other variables in this template are defined
by our automation configuration.

## 13. Generated Nginx Configuration

With the default variables, the rendered configuration
on localhost is equivalent to:

```nginx
server {
    listen 8085;
    server_name localhost demo.local;

    access_log /var/log/nginx/ansible-demo-access.log;

    add_header X-Application "Ansible-Demo";
    add_header X-Environment "Development";

    location / {
        default_type text/plain;
        return 200 "Welcome to localhost";
    }
}
```

Destination:

```text
/etc/nginx/conf.d/ansible-demo.conf
```

The Jinja2 expressions, conditions and loops are
evaluated during template rendering.

Nginx receives ordinary Nginx configuration syntax.

Nginx does not execute Jinja2.

## 14. Template Execution Architecture

```text
Playbook variables
        |
        v
Jinja2 source template
        |
        v
Ansible template rendering
        |
        +-- Resolve variables
        |
        +-- Evaluate filters
        |
        +-- Evaluate conditions
        |
        +-- Process loops
        |
        v
Generated Nginx configuration
        |
        v
Deploy to managed host
        |
        v
Validate using nginx -t
        |
        v
Reload Nginx if required
```

Template rendering occurs on the Ansible control node.

The resulting file is deployed to the managed host.

## 15. Deployment and Verification

Execute:

```bash
cd ~/ansible-lab

ansible-playbook deploy-nginx.yml
```

Inspect generated configuration:

```bash
sudo cat /etc/nginx/conf.d/ansible-demo.conf
```

Validate Nginx:

```bash
sudo nginx -t
```

Verify HTTP response:

```bash
curl -i http://127.0.0.1:8085/
```

Expected response includes:

```http
HTTP/1.1 200 OK
Content-Type: text/plain
X-Application: Ansible-Demo
X-Environment: Development

Welcome to localhost
```

Additional HTTP headers may be present.

## 16. Runtime Variable Overrides

### Change Port

```bash
ansible-playbook deploy-nginx.yml \
  -e "nginx_port=8086"
```

### Disable Access Logging

```bash
ansible-playbook deploy-nginx.yml \
  -e "nginx_enable_access_log=false"
```

### Override Server Names

Use JSON to preserve the list structure.

```bash
ansible-playbook deploy-nginx.yml \
  -e '{"nginx_server_names":["localhost","test.local"]}'
```

### Override HTTP Headers

```bash
ansible-playbook deploy-nginx.yml \
  -e '{"nginx_headers":[{"name":"X-Environment","value":"Production"}]}'
```

This replaces the existing nginx_headers list.

### Multiple Overrides

```bash
ansible-playbook deploy-nginx.yml \
  -e '{"nginx_port":8086,"nginx_enable_access_log":false}'
```

### Restore Defaults

```bash
ansible-playbook deploy-nginx.yml
```

Extra variables have high precedence and override
the corresponding default values.

## 17. Verify Access Logging

Generate an HTTP request:

```bash
curl http://127.0.0.1:8085/
```

Inspect the access log:

```bash
sudo tail -n 10 /var/log/nginx/ansible-demo-access.log
```

Disable access logging:

```bash
ansible-playbook deploy-nginx.yml \
  -e "nginx_enable_access_log=false"
```

The generated configuration should contain:

```nginx
access_log off;
```

Disabling logging does not automatically delete
existing log files.

## 18. Template Design Considerations

- Keep environment-specific values in variables.
- Avoid hardcoding values unnecessarily.
- Use lists for repeated configuration elements.
- Use dictionaries for structured configuration.
- Use conditions for optional features.
- Validate generated configuration before reload.
- Avoid embedding plaintext secrets in templates.
- Use trusted inputs for configuration generation.
- Preserve idempotency by avoiding unnecessary
  changes to rendered content.

Our current template assumes trusted variable values.

It does not implement comprehensive validation
or escaping for arbitrary Nginx configuration inputs.

## 19. Implementation Status

| Feature | Status |
|---|---|
| Variable substitution | Implemented |
| Multiple server names | Implemented |
| Jinja2 filters | Covered |
| Conditional rendering | Implemented |
| Jinja2 loops | Implemented |
| Dictionary iteration | Implemented |
| Dynamic HTTP headers | Implemented |
| Runtime overrides | Covered |
| Complete runtime verification | Pending confirmation |

## 20. Learning Outcomes

- Understanding Jinja2 expressions and statements.
- Processing variables using filters.
- Combining lists using join.
- Conditional configuration generation.
- Boolean conversion using bool.
- Iterating through lists and dictionaries.
- Understanding Nginx virtual server names.
- Differentiating task execution from template rendering.
- Generating reusable configuration files.
- Overriding structured variables at runtime.

The next stage is to organize the complete Nginx
automation into a reusable Ansible role.