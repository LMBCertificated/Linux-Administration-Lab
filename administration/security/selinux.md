# SELinux (Security-Enchanced Linux)

SELinux is a Linux Kernel security mechanism, used for accomplish Mandatoty Access Control (MAC).

Easily:

> SELinux could censor a process could interact with what directory, file, port and other resources, even though this process already have Linux user permission, it may not access to everything.

It's a very important security in Linux system.

## What are the Differences Between SELinux and Traditional Linux Permssion

Look at traditional Linux Dicretionary Access Control (DAC) first.

Assuming we have a Web Server:

```bash
-rw-r--r--  root root  /var/www/html/index.html
```

In the traditional permission model:

- root can read this file
- file owner can read this file
- other users can read this file

But assuming Web Server is under attack, attacker use a vulnerability to let Web Server try to read:

```bash
/etc/shadow
```

In the traditional permission control could be influenced by running user of Web Server.

But SELinux will check further:

**Is this process allowed to access this file?**

Even the process have enough of traditional linux permissions, SELinux could also deny access.

|Comparse|DAC|SELinux(MAC)|
|:-|:-|:-|
|Control references|UID, GID, permission|Security Context|
|Who decide access permission|File owner etc.|System security strategy|
|Can root pass this?|Usually could|Usually can't|
|Main target|Basic permission control|Censor process permission|

## Working Principle of SELinux

SELinux usually related to 3 concepts:

- Subject: The entity accessing resources, e.g. process.
- Object: The entity to be accessed, e.g. file, port.
- Policy: Define what operations could Subject do to Object.

For example:

```txt
Apache Process_______
|                    |
|       httpd_t      |
|____________________|
        |
        v
SELinux Policy Check
                |
        -----------------
        |               |
        v               v
      Allow           Deny
httpd_sys_contrnt_t    No
```

SELinux use Security Context to mark process and files.

For example:

```bash
ls -Z /var/www/html
```

May see:

```bash
-rw-r--r--  root root  system_u:object_r:httpd_sys_content_t:s0 index.html
```

In:

```txt
system_u:object_r:httpd_sys_content_t:s0
```

Could separate by:

- `system_u`: SELinux user
- `object_r`: SELinux role
- `httpd_sys_content_t`: SELinux type
- `s0`: MLS/MCS level

The most important is **Type**.

Type Enforcement (TE) is one of the most important access control mechanism of SELinux.

## The 3 Mode of SELinux

There are 3 modes of SELinux:

|Mode|Explaination|
|:-|:-|
|Enforcing|Force to execute security strategy|
|Permissive|Only record illegal operations, will not block|
|Disable|Disable SELinux|

Examine current mode:

```bash
getenforce
```

Examine detailed status:

```bash
sestatus
```

Temporary change mode:

```bash
sudo setenforce 0       # Permissive
sudo setenforce 1       # Enforcing
```

*Attention*: `setenforce` can't enable already disabled SELinux.

## Useful SELinux Managing Commands

Examine current mode:

```bash
getenforce
```

Examine SELinux status:

```bash
sestatus
```

Examine file security context:

```bash
ls -Z
```

Examine process security context:

```bash
ps -eZ
```

Restore default file context:

```bash
restorecon
```

Temporary change file context:

```bash
chcon
```

Manage SELinux strategy configurations:

```bash
semanage
```

Examine SELinux Boolean:

```bash
getsebool
```

Modify Boolean:

```bash
setsebool
```

Examine audit logs:


```bash
ausearch
```

For example, examine SELinux context of Apache process:

```bash
ps -eZ | grep httpd
```

Examine logs of SELinux deny access:

```bash
sudo ausearch -m AVC -ts recent
```

Access Vector Cache (AVC) logs could help with locating SELinux deny access problems.

## What is SELinux Bootlean

SELinux Boolean is a dynamically startegy switch.

For example:

```bash
getsebool -a
```

Examine a specific Boolean:

```bash
getsebool httpd_can_network_connect
```

Allow Apache to create connections by itself:

```bash
sudo setsebool -P httpd_can_network_connect on
```

Here:

- `on`: Enable.
- `off`: Disable.
- `-P`: Permanently save configurations.

Compared to just disable SELinux, this way is much more safe.

## SELinux and AppArmor

There's another common MAC: AppArmor.

|Feature|SELinux|AppArmor|
|:-|:-|:-|
|Common Distributions|RHEL, Fedora|Ubuntu, SUSE|
|Strategy Model|Label-based|Path-based|
|Security Context|Yes|No SELinux Context|
|Strategy Complexity|Relatively complex|Relatively easy to getting started|
|MAC|Yes|Yes|

