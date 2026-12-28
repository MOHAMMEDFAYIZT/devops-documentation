# Linux Special Permissions — SUID, SGID and Sticky Bit

## 1. Understanding Linux Permission Modes

Linux permissions can be represented using four octal digits.

Example:

```text
  0       6       4       4
  |       |       |       |
Special  Owner   Group   Others
```

The last three digits represent normal permissions:

| Value | Permission |
|---|---|
| 4 | Read (r) |
| 2 | Write (w) |
| 1 | Execute (x) |
| 0 | No permission |

The first digit represents special permissions:

| Value | Special Permission |
|---|---|
| 4 | SUID (Set User ID) |
| 2 | SGID (Set Group ID) |
| 1 | Sticky Bit |
| 0 | No special permissions |

For example:

```text
0644 = No special permissions + rw-r--r--
0755 = No special permissions + rwxr-xr-x
4755 = SUID + rwxr-xr-x
2755 = SGID + rwxr-xr-x
1777 = Sticky Bit + rwxrwxrwx
```

## 2. Understanding Process User Identity

Every running process in Linux has a user identity.

Suppose the system contains three users:

- root
- developer
- tester

When developer logs in and executes:

```bash
vim notes.txt
```

The operating system creates a Vim process that normally runs
with developer's permissions.

```text
developer
    |
    | Executes vim notes.txt
    v
Vim process
    |
    | Effective user: developer
    v
Access resources permitted to developer
```

When Vim attempts to read or modify a file, the operating
system checks the process's credentials and the file's
permissions.

Vim cannot normally bypass the restrictions imposed on developer.

### Real User ID and Effective User ID

| Identity | Purpose |
|---|---|
| Real User ID (RUID) | Identifies the original user associated with the process |
| Effective User ID (EUID) | Determines the process's effective user privileges |

Under normal execution, both identities are usually the same.

### Execution Using sudo

Suppose developer has appropriate sudo authorization and runs:

```bash
sudo vim /etc/nginx/nginx.conf
```

The Vim process runs with root privileges.

```text
developer
    |
    | sudo vim /etc/nginx/nginx.conf
    v
Vim process
    |
    | Effective user: root
    v
Access root-protected resources
```

The logged-in user is still developer.

Only the newly launched program runs with elevated privileges.

## 3. SUID — Set User ID (4)

SUID allows an executable program to run with the effective
user identity of the executable file's owner rather than
the executing user's normal effective identity.

### Without SUID

Suppose a compiled executable named myprogram is owned by root.

```text
-rwxr-xr-x root root myprogram
```

Permission mode:

```text
0755
```

When developer executes the program:

```text
developer
    |
    | Executes myprogram
    v
myprogram process
    |
    | Real user: developer
    | Effective user: developer
    v
Developer's normal permissions
```

Although the executable is owned by root, it does not
automatically execute with root privileges.

### With SUID

Enable SUID on the executable:

```text
-rwsr-xr-x root root myprogram
```

Permission mode:

```text
4755
```

When developer executes the program:

```text
developer
    |
    | Executes myprogram
    v
myprogram process
    |
    | Real user: developer
    | Effective user: root
    v
Root privileges within the program
```

The operating system recognizes the SUID bit and assigns
the executable owner's user ID as the process's effective
user ID.

This does not change the user's logged-in account.

Only the executable process receives the effective identity
of the file owner.

### SUID Does Not Always Mean Root

SUID depends on the executable file's ownership.

| File Owner | Executing User | Effective User with SUID |
|---|---|---|
| root | developer | root |
| tester | developer | tester |
| devops | tester | devops |

SUID is not specifically a root privilege mechanism.

It is a mechanism for changing the effective user identity
to that of the executable's owner.

### Real-World Example — passwd

A normal Linux user can change their own password using:

```bash
passwd
```

However, Linux stores password hashes in:

```text
/etc/shadow
```

Normal users cannot directly modify this protected file.

Inspect the passwd executable:

```bash
ls -l /usr/bin/passwd
```

Typical output:

```text
-rwsr-xr-x 1 root root ... /usr/bin/passwd
```

Notice:

- The executable is owned by root.
- The owner's execute position contains s instead of x.
- SUID is enabled.

Execution flow:

```text
developer
    |
    | Executes passwd
    v
/usr/bin/passwd
    |
    | Owner: root
    | SUID: enabled
    v
passwd process
    |
    | Real user: developer
    | Effective user: root
    v
Validate user identity and authorization
    |
    v
Perform authorized password update
    |
    v
/etc/shadow
```

The passwd program receives the privileges required to
perform authorized password updates.

The program itself contains logic that prevents ordinary
users from changing other users' passwords without
appropriate authorization.

The user does not receive unrestricted root access.

### SUID Commands

Enable SUID:

```bash
chmod u+s filename
```

Disable SUID:

```bash
chmod u-s filename
```

Numeric representation:

```bash
chmod 4755 filename
```

Verify permissions:

```bash
ls -l filename
```

### Security Considerations

SUID must be used carefully.

A vulnerable root-owned SUID executable may allow
unauthorized privilege escalation.

Linux ignores SUID on shell scripts for security reasons.

SUID is primarily used on executable binaries.

Other security mechanisms, such as nosuid filesystem mounts
and no_new_privs, can prevent SUID from taking effect.

Do not enable SUID on arbitrary executables merely to
provide access to protected resources.

## 4. SGID — Set Group ID (2)

SGID is similar to SUID, but it deals with group identity
instead of user identity.

SGID has two different behaviours:

- When applied to executable files.
- When applied to directories.

### 4.1 SGID on Executable Files

Suppose an executable has the following ownership:

```text
root:project_team
```

Without SGID:

```text
-rwxr-xr-x root project_team myprogram
```

Permission mode:

```text
0755
```

With SGID:

```text
-rwxr-sr-x root project_team myprogram
```

Permission mode:

```text
2755
```

Suppose developer executes this program.

Without SGID:

```text
developer
    |
    | Executes myprogram
    v
myprogram process
    |
    | Effective user: developer
    | Effective group: developer
```

With SGID:

```text
developer
    |
    | Executes myprogram
    v
myprogram process
    |
    | Effective user: developer
    | Effective group: project_team
```

The process receives the effective group identity of the
executable's group.

This can allow the program to access resources available
to project_team even when the executing user is not a
member of that group.

The user's effective user identity does not change
merely because SGID is enabled.

### 4.2 SGID on Directories

SGID on directories is particularly useful for shared
project directories and collaborative environments.

Consider the shared directory used in our Linux lab:

```text
/opt/devops_lab
```

Directory ownership:

```text
devops:project_team
```

Suppose developer and devops are both members of
project_team, but their primary groups are different.

#### Without SGID

Directory permission mode:

```text
0770
```

Directory structure:

```text
/opt/devops_lab
Owner: devops
Group: project_team
│
├── app.py
│   Owner: developer
│   Group: developer
│
└── deploy.sh
    Owner: devops
    Group: devops
```

On a typical Linux filesystem, newly created files
normally inherit the creating process's effective group.

Consequently, files created by different users may
have different group ownership.

This can cause problems in shared project directories.

#### With SGID

Enable SGID on the directory:

```bash
sudo chmod 2770 /opt/devops_lab
```

Verify:

```bash
ls -ld /opt/devops_lab
```

Expected output:

```text
drwxrws--- devops project_team /opt/devops_lab
```

Newly created files inherit the parent directory's
group ownership.

```text
/opt/devops_lab
Owner: devops
Group: project_team
SGID: enabled
│
├── app.py
│   Owner: developer
│   Group: project_team
│
└── deploy.sh
    Owner: devops
    Group: project_team
```

Both files have consistent group ownership even though
they were created by different users.

New subdirectories also inherit the SGID bit.

```text
/opt/devops_lab
Group: project_team
SGID: enabled
│
└── backend/
    Group: project_team
    SGID: enabled
    │
    └── main.py
        Group: project_team
```

### SGID Commands

Enable SGID:

```bash
chmod g+s directory
```

Disable SGID:

```bash
chmod g-s directory
```

Numeric representation:

```bash
chmod 2770 directory
```

Verify:

```bash
ls -ld directory
```

### Important Considerations

SGID controls group identity or group ownership inheritance.

It does not automatically grant read or write permissions
to group members.

Actual access permissions still depend on:

- File permission modes.
- Directory permission modes.
- umask.
- Access Control Lists (ACLs).

SGID also does not automatically change the ownership
of existing files inside a directory.

It primarily affects newly created files and directories.

## 5. Sticky Bit (1)

The sticky bit restricts the deletion and renaming of
files inside shared directories.

### Understanding File Deletion

Deleting a file is primarily controlled by the permissions
of its parent directory, not the permissions of the file
itself.

Suppose a shared directory exists:

```text
/shared
```

Its permissions are:

```text
drwxrwxrwx root root /shared
```

Permission mode:

```text
0777
```

Every user has read, write and execute permissions
on the directory.

Suppose developer and tester create their own files.

```text
/shared
│
├── app.py
│   Owner: developer
│   Permissions: 0644
│
└── test.py
    Owner: tester
    Permissions: 0644
```

Developer cannot modify the contents of test.py because
the file does not grant developer write permission.

However, developer can normally delete test.py because
developer has write and execute permissions on its
parent directory.

This is because deleting a file removes its directory
entry rather than directly modifying its contents.

### Without Sticky Bit

```text
/shared (0777)
│
├── app.py   (Owner: developer)
└── test.py  (Owner: tester)
```

Behaviour:

| Operation | Allowed |
|---|---|
| developer deletes app.py | Yes |
| developer deletes test.py | Yes |
| tester deletes test.py | Yes |
| tester deletes app.py | Yes |

This is undesirable in shared temporary directories.

### With Sticky Bit

Enable the sticky bit:

```bash
chmod 1777 /shared
```

Directory permissions:

```text
drwxrwxrwt root root /shared
```

Directory structure:

```text
/shared (1777)
│
├── app.py   (Owner: developer)
└── test.py  (Owner: tester)
```

Behaviour:

| Operation | Allowed |
|---|---|
| developer deletes app.py | Yes |
| developer deletes test.py | No |
| tester deletes test.py | Yes |
| tester deletes app.py | No |

Assuming the directory is owned by root, ordinary users
can delete or rename their own files but cannot delete
or rename files belonging to other users.

### Who Can Delete Files in a Sticky Directory?

Subject to normal directory access requirements:

- The owner of the file.
- The owner of the directory.
- A process with appropriate privileges, such as root.

### Real-World Example — /tmp

Linux uses the sticky bit on the /tmp directory.

Inspect its permissions:

```bash
ls -ld /tmp
```

Typical output:

```text
drwxrwxrwt root root /tmp
```

Permission mode:

```text
1777
```

Every user can create temporary files inside /tmp.

However, ordinary users cannot delete or rename
temporary files belonging to other users.

### Sticky Bit Commands

Enable sticky bit:

```bash
chmod +t directory
```

Disable sticky bit:

```bash
chmod -t directory
```

Numeric representation:

```bash
chmod 1777 directory
```

Verify:

```bash
ls -ld directory
```

### Important Considerations

The sticky bit does not prevent users from:

- Reading files when read permission is granted.
- Modifying file contents when write permission is granted.
- Creating files when directory permissions allow it.

It specifically restricts deletion and renaming of
directory entries.

On modern Linux systems, its practical use is primarily
on directories.

## 6. Understanding Special Permission Notation

Special permission bits are displayed in the execute
positions of normal Linux permission notation.

```text
- rwx rwx rwx
  |   |   |
Owner Group Others
```

| Special Permission | Position | With Execute | Without Execute |
|---|---|---|---|
| SUID | Owner execute | s | S |
| SGID | Group execute | s | S |
| Sticky Bit | Others execute | t | T |

### Examples

```text
-rwxr-xr-x    0755    Normal executable

-rwsr-xr-x    4755    SUID enabled

-rwxr-sr-x    2755    SGID enabled

drwxrws---    2770    SGID directory

drwxrwxrwt    1777    Sticky directory

-rwSr--r--    4644    SUID without owner execute

-rwxr-Sr--    2744    SGID without group execute

drwxrwxrwT    1776    Sticky bit without others execute
```

Lowercase s or t indicates that the corresponding
execute permission is also enabled.

Uppercase S or T indicates that the special permission
is enabled but the corresponding execute permission
is disabled.

## 7. Combining Special Permissions

Special permissions can be combined by adding their
numeric values.

```text
SUID       = 4
SGID       = 2
Sticky Bit = 1
```

| First Digit | SUID | SGID | Sticky Bit |
|---|---|---|---|
| 0 | No | No | No |
| 1 | No | No | Yes |
| 2 | No | Yes | No |
| 3 | No | Yes | Yes |
| 4 | Yes | No | No |
| 5 | Yes | No | Yes |
| 6 | Yes | Yes | No |
| 7 | Yes | Yes | Yes |

### Example — SGID and Sticky Bit

```text
SGID + Sticky Bit = 2 + 1 = 3
```

Permission mode:

```text
3777
```

Apply:

```bash
chmod 3777 directory
```

Result:

```text
drwxrwsrwt
```

This combines:

- Consistent group ownership for newly created files.
- Restrictions on deleting or renaming other users' files.

## 8. Special Permissions in Ansible

Ansible supports numeric permission modes through
the mode argument in applicable modules.

### Normal Configuration File

```yaml
ansible.builtin.template:
  src: templates/nginx.conf.j2
  dest: /etc/nginx/conf.d/ansible-demo.conf
  owner: root
  group: root
  mode: '0644'
```

The leading zero indicates that no special permissions
are enabled.

### Shared Project Directory with SGID

```yaml
ansible.builtin.file:
  path: /opt/devops_lab
  state: directory
  owner: devops
  group: project_team
  mode: '2770'
```

Newly created files inherit project_team group ownership.

### Shared Directory with Sticky Bit

```yaml
ansible.builtin.file:
  path: /opt/shared
  state: directory
  owner: root
  group: root
  mode: '1777'
```

Users can create files but cannot normally delete or
rename files belonging to other users.

### Why Permission Modes Are Quoted

Recommended:

```yaml
mode: '0644'
mode: '0755'
mode: '2770'
mode: '1777'
```

Quoting ensures that YAML passes the permission mode
to Ansible as a string.

Without quotes, YAML may interpret the value as a
numeric value, potentially resulting in unexpected
permissions.

## 9. Practical DevOps Use Cases

| Resource | Mode | Purpose |
|---|---|---|
| Nginx configuration | 0644 | Normal configuration file |
| Shell script | 0755 | Executable script |
| Vault password file | 0600 | Private credentials |
| Sudoers configuration | 0440 | Protected configuration |
| Private backup directory | 0700 | Owner-only access |
| Shared project directory | 2770 | Consistent group ownership |
| Shared temporary directory | 1777 | Prevent unauthorized deletion |
| Shared group directory | 3770 | Group inheritance and deletion restrictions |
| Privileged executable | 4755 | Controlled effective user elevation |

## 10. Inspecting Special Permissions

Inspect file permissions:

```bash
ls -l filename
```

Inspect directory permissions:

```bash
ls -ld directory
```

Display numeric and symbolic permissions:

```bash
stat -c '%a %A %U %G %n' /usr/bin/passwd
```

Inspect the temporary directory:

```bash
stat -c '%a %A %U %G %n' /tmp
```

Find SUID files under /usr:

```bash
find /usr -type f -perm -4000 2>/dev/null
```

Find SGID files under /usr:

```bash
find /usr -type f -perm -2000 2>/dev/null
```

Find SGID directories under /opt:

```bash
find /opt -type d -perm -2000 2>/dev/null
```

Find sticky directories under /var:

```bash
find /var -type d -perm -1000 2>/dev/null
```

These commands are useful for permission inspection
and security auditing.

## 11. Summary

| Permission | Value | Applied To | Behaviour |
|---|---|---|---|
| SUID | 4 | Executable | Changes effective user identity to the executable owner |
| SGID | 2 | Executable | Changes effective group identity to the executable group |
| SGID | 2 | Directory | Newly created files inherit directory group ownership |
| Sticky Bit | 1 | Directory | Restricts deletion and renaming of other users' files |

### Mental Model

SUID:

    Whose user identity should the program execute with?

SGID on an executable:

    Whose group identity should the program execute with?

SGID on a directory:

    Which group should newly created files inherit?

Sticky Bit:

    Who is allowed to delete or rename files inside
    this shared directory?

These are three independent mechanisms, not different
levels of the same permission.

The first digit of a four-digit permission mode
determines which special permission bits are enabled.