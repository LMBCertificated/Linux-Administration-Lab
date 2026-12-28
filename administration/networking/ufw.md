# Uncomplicated Firewall (ufw)

`ufw` (Uncomplicated Firewall) is a firewall management tool of Ubuntu / Debian, it controls what internet traffic is allowed to enter or leave the server.

It's basically a managing frontend of Netfilter, can use iptables or nftables in the base.

## Enable ufw

Examine status:

```bash
sudo ufw status
```

Examine detailed status:

```bash
sudo ufw status verbose
```

Enable firewall:

```bash
sudo ufw enable
```

Disable firewall:

```bash
sudo ufw disable
```

*Attention*: If you're managing a server using SSH, remember to allow SSH service in / out the server before you enable ufw, to make sure that you won't be locked outside.

## Default Rules

Those are common server configurations:

Deny all incoming connections by default:

```bash
sudo ufw default deny incoming
```

Allow all outgoing connections by default:

```bash
sudo ufw default allow outgoing
```

This means:

|Traffic|Default Behavior|
|---|---|
|Incoming|Deny|
|Outgoing|Allow|
|Established connections|Allow normal return traffic|

## Port Management

This is the most common feature of ufw.

Allow TCP 80:

```bash
sudo ufw allow 80/tcp
```

Allow UDP 53:

```bash
sudo ufw allow 443/tcp
```

Allow TCP and UDP 25565 both:

```bash
sudo ufw allow 25565
```

Deny TCP 8080:

```bash
sudo ufw deny 8080/tcp
```

Limit connections frequency:

```bash
sudo ufw limit 22/tcp
```

`limit` could censor source that frequently establish connections, useful on SSH.

## IP Address Access Control

ufw can also control source IP.

For example, only allow 192.168.1.100 access SSH:

```bash
sudo ufw allow from 192.168.1.100 to any port 22 proto tcp
```

Allow the whole LAN

```bash
sudo ufw allow from 192.168.1.0/24
```

Only allow a specific IP access HTTP:

```bash
sudo ufw allow from 192.168.1.100 to any port 80 proto tcp
```

## Delete Rules

Check rule number first:

```bash
sudo ufw status numbered
```

For example:

```txt
[ 1] 22/tcp             ALLOW IN        Anywhere
[ 2] 80/tcp             ALLOW IN        Anywhere
[ 3] 443/tcp            ALLOW IN        Anywhere
```

Delete rule number 2:

```bash
sudo ufw delete 2
```

Can also delete rule directly:

```bash
sudo ufw delete allow 80/tcp
```

## Examine Application Rules

Some of the applications have built-in UFW Application Profile.

Examine:

```bash
sudo ufw app list
```

Examine a specific Profile:

```bash
sudo ufw app info Samba
```

Allow a specific application:

```bash
sudo ufw allow Samba
```

## Debugging and Logging

Turn on logging:

```bash
sudo ufw logging on
```

Examine log:

```bash
sudo jornalctl -k -g UFW
```

Examine base rules:

```bash
sudo ufw show raw
```

Simulate a rule, not apply:

```bash
sudo ufw --dry-run allow 8080/tcp
```

## Common Commands Table

|Command|Feature
|---|---|
|`ufw enable`|Enable UFW|
|`ufw disable`|Disable UFW|
|`ufw reload`|Reload rules|
|`ufw reset`|Reset rules|
|`ufw status`|Examine status|
|`ufw status verbose`|Detailed status|
|`ufw status numbered`|Examine status numbered|
|`ufw allow PORT`|Allow port|
|`ufw deny PORT`|Deny port|
|`ufw delete RULE`|Delete rule|
|`ufw logging on`|Enable logging|
|`ufw show raw`|Examine base rules|