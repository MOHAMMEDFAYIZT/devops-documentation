# SSH Bootstrapping Using Ansible

## 1. Objective

Automate SSH key-based authentication between an Ansible control node and a target node.

The automation should:

1. Connect to the target using its existing SSH username and password.
2. Generate a new SSH key pair on the control node.
3. Store the private key on the control node.
4. Install the generated public key on the target node.
5. Enable future SSH connections without requiring the target user's login password.

This process is called **SSH bootstrapping**.

---

## 2. Architecture

We have two machines:

### Control Node

Our laptop, where Ansible is installed.

### Target Node

The remote laptop or server that Ansible will manage.

Initial connection:

```text
CONTROL NODE                         TARGET NODE
Your Laptop                          Partner Laptop
     |                                     |
     |------ SSH username + password ----->|
     |                                     |
     |<--------- Authentication -----------|
     |                                     |
```

After bootstrapping:

```text
CONTROL NODE                         TARGET NODE
Your Laptop                          Partner Laptop
     |                                     |
     | Private key                         |
     | ~/.ssh/ansible_ed25519              |
     |                                     |
     |------ SSH authentication ---------->|
     |                                     |
     |                     authorized_keys |
     |                     (public key)    |
     |                                     |
```

**Important:**

- The private key stays on the control node.
- The public key is installed on the target node.
- The target does not need our private key.
- SSH authentication uses the private key to prove possession of the key corresponding to the authorized public key.

---

## 3. Prerequisites

The target node must already have:

- Network connectivity from the control node.
- An SSH server installed and running.
- An existing user account.
- SSH password authentication enabled for initial access.

The control node must have:

- Ansible installed.
- SSH client installed.
- The required Ansible collection.
- The `sshpass` utility for password-based SSH with the standard Ansible SSH connection plugin.

On Ubuntu:

```bash
sudo apt install sshpass
```

Install the Ansible collection:

```bash
ansible-galaxy collection install ansible.posix
```

**Note:** Ansible cannot establish its first SSH connection if the target has no reachable SSH server or other supported management channel.

---

## 4. Project Structure

```text
ansible-lab/
├── inventory.ini
└── bootstrap-ssh.yml
```

After running the playbook, the generated keys will be stored in:

```text
~/.ssh/
├── ansible_ed25519
└── ansible_ed25519.pub
```

Here:

- `ansible_ed25519` is the newly generated private key.
- `ansible_ed25519.pub` is the corresponding public key.

These are keys belonging to the control node, not the partner laptop.

---

## 5. Inventory Configuration

File: `inventory.ini`

```ini
[partner]
partner1 ansible_host=192.168.1.20 ansible_user=developer
```

Explanation:

| Parameter | Meaning |
|-----------|---------|
| partner | Inventory group |
| partner1 | Inventory hostname |
| ansible_host | Target machine IP address |
| ansible_user | SSH account on the target |

Replace the example IP and username with the actual target details.

---

## 6. Complete SSH Bootstrap Playbook

File: `bootstrap-ssh.yml`

```yaml
---
- name: Bootstrap SSH key authentication
  hosts: partner
  gather_facts: false

  vars:
    ssh_key_path: "{{ lookup('env', 'HOME') }}/.ssh/ansible_ed25519"

  pre_tasks:
    - name: Generate SSH key pair on control node
      community.crypto.openssh_keypair:
        path: "{{ ssh_key_path }}"
        type: ed25519
        mode: '0600'
      delegate_to: localhost
      run_once: true

  tasks:
    - name: Install public key on target node
      ansible.posix.authorized_key:
        user: "{{ ansible_user }}"
        key: "{{ lookup('file', ssh_key_path ~ '.pub') }}"
        state: present
```

Install the additional collection used for key generation:

```bash
ansible-galaxy collection install community.crypto
```

This playbook assumes `~/.ssh` already exists on the control node.

### Explanation

#### hosts: partner

```yaml
hosts: partner
```

Selects machines from the `partner` inventory group.

#### gather_facts: false

```yaml
gather_facts: false
```

Disables automatic fact gathering because this playbook does not require operating system facts.

#### ssh_key_path

```yaml
ssh_key_path: "{{ lookup('env', 'HOME') }}/.ssh/ansible_ed25519"
```

Defines where the newly generated SSH key pair will be stored on the control node.

#### pre_tasks

```yaml
pre_tasks:
```

These tasks execute before the normal `tasks` section.

#### openssh_keypair

```yaml
community.crypto.openssh_keypair:
  path: "{{ ssh_key_path }}"
  type: ed25519
  mode: '0600'
```

Creates an Ed25519 SSH key pair.

It creates:

```text
~/.ssh/ansible_ed25519
~/.ssh/ansible_ed25519.pub
```

The private key is protected with file permissions `0600`.

By default, the module does not replace an existing matching key pair.

This example generates a key without a passphrase for unattended automation. In a production environment, protect private keys appropriately, such as with passphrases and SSH agents or managed automation credentials.

#### delegate_to: localhost

```yaml
delegate_to: localhost
```

Normally, Ansible executes tasks on the target node.

Here, we explicitly instruct Ansible to execute the key-generation task on the control node.

This is important because the private key must remain on the control node.

#### run_once: true

```yaml
run_once: true
```

Executes the task once for the current host batch rather than separately for every target.

For this simple single-batch bootstrap, one key pair is generated.

#### authorized_key

```yaml
ansible.posix.authorized_key:
  user: "{{ ansible_user }}"
  key: "{{ lookup('file', ssh_key_path ~ '.pub') }}"
  state: present
```

This task runs on the target node.

It:

1. Reads the generated public key from the control node.
2. Connects to the target using the existing SSH authentication.
3. Adds the public key to the target user's `authorized_keys`.
4. Ensures the public key is present without adding unnecessary duplicates.

For the `developer` user, the destination is:

```text
/home/developer/.ssh/authorized_keys
```

The `lookup('file', ...)` operation reads the public key locally on the control node.

---

## 7. Execute the Bootstrap Playbook

Run:

```bash
ansible-playbook -i inventory.ini bootstrap-ssh.yml -k
```

Explanation:

| Option | Meaning |
|--------|---------|
| -i inventory.ini | Use the specified inventory |
| bootstrap-ssh.yml | Playbook to execute |
| -k | Ask for the target SSH login password |

Ansible prompts for the SSH password.

It then executes the bootstrap playbook.

On first connection, SSH may also ask you to verify the target host's fingerprint. Verify it before accepting.

---

## 8. Test SSH Key Authentication

After bootstrapping, test direct SSH:

```bash
ssh -i ~/.ssh/ansible_ed25519 developer@192.168.1.20
```

The target account's SSH login password should no longer be required.

Next, test Ansible:

```bash
ansible partner \
  -i inventory.ini \
  --private-key ~/.ssh/ansible_ed25519 \
  -m ping
```

Expected result:

```text
partner1 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

This confirms that Ansible can authenticate and execute its ping module on the target.

Note: `ansible.builtin.ping` is not an ICMP network ping. It tests Ansible connectivity and remote module execution.

---

## 9. Configure the Private Key in Inventory

Instead of supplying `--private-key` every time, update the inventory:

```ini
[partner]
partner1 ansible_host=192.168.1.20 ansible_user=developer ansible_ssh_private_key_file=~/.ssh/ansible_ed25519
```

Now execute:

```bash
ansible partner -i inventory.ini -m ping
```

Ansible uses the configured private key automatically.

---

## 10. What Happens Internally?

### Initial connection

```text
1. Ansible reads inventory.ini.

2. It identifies the target IP and SSH username.

3. The SSH client connects to the target's SSH server.

4. SSH authenticates using the existing account password.

5. Ansible executes the authorized_key module.

6. The generated public key is installed on the target.

7. The bootstrap process completes.
```

The key-generation task is delegated to the control node and runs before the public-key installation task.

### Future connections

```text
1. Ansible reads inventory.ini.

2. It identifies the configured private key.

3. SSH connects to the target.

4. The target checks its authorized_keys file.

5. SSH performs public-key authentication.

6. Ansible executes its tasks.
```

The target does not receive the private key.

---

## 11. Important: SSH and Sudo Are Different

SSH authentication and sudo privilege escalation are separate operations.

SSH key authentication allows us to log in as the target user.

It does not automatically provide root privileges.

For example:

```bash
ansible partner -i inventory.ini -b -K -a "whoami"
```

Here:

- SSH uses our configured private key.
- `-b` enables privilege escalation.
- `-K` prompts for the sudo password.

Therefore, passwordless SSH does not necessarily mean passwordless sudo.

---

## 12. Security Considerations

1. Never copy the private key to the target node.
2. Never commit private keys to Git.
3. Protect private keys using restrictive file permissions.
4. Verify the remote SSH host key on first connection.
5. Use separate automation identities where appropriate.
6. Remove authorized public keys when access is no longer required.
7. Prefer securely managed automation credentials in production.

If using a Git repository, ensure private keys are excluded.

---

## 13. Summary

SSH bootstrapping is the process of establishing key-based authentication using an existing authorized connection.

Our Ansible automation:

- Connects using the target user's existing SSH password.
- Generates a new SSH key pair on the control node.
- Keeps the private key on the control node.
- Installs the public key on the target node.
- Enables future key-based SSH authentication.

**Key concept:**

Ansible needs initial authorized access to a machine. Once that access exists, Ansible can automate the configuration of more secure and convenient authentication methods.