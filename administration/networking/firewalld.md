# Firewalld (RHEL)

`firewalld` is a firewall application based on Netfilter / nftables on Red Hat Enterprise Linux(RHEL).

It's biggest feature is: Using Zone to manage internet port and source, and using Service, Port and Rich Rule to control internet traffic.

Daily management can be finished by `firewall-cmd`, no need to control iptables or nftables.

## 1. Basic Management

First check if firewalld is running:

```bash
systemctl status firewalld
```

Enable and set start on poweron:

```bash
systemctl enable --now firewalld
```

Stop, restart and reload:

```bash
systemctl stop firewalld

systemctl restart firewalld

firewall-cmd --reload
```

Check version:

```bash
firewall-cmd --version
```

Check status:

```bash
firewall-cmd --state
```

*Attention*: Differences between operations:

- `stop`: Stop firewall.
- `restart`: Restart firewall.
- `--reload`: Reload all of the rules, usualy don't stop current connections.
- `--complete-reload`: Completely reload, include delete current connection status.

## 2. Zone Management

This is one of the most important part of firewalld.

Zone is used for define a group of internet port or source's firewall strategy to use.

Common Zone:

|Zone|Usage|
|:-|:-|
|`drop`|Throw away unpermitted inbound traffic.|
|`block`|Decline unpermitted inbound traffic.|
|`public`|Public internet, usually by default.|
|`external`|External internet, usually used by gateway.|
|`internal`|Internal internet.|
|`home`|Home internet.|
|`trusted`|Trust all of the traffics.|
|`work`|Working internet.|

Examine all of the Zones:

```bash
firewall-cmd --get-zones
```

Examine default Zone:

```bash
firewall-cmd --get-default-zone
```

Examine current acvive Zone:

```bash
firewall-cmd --get-active-zones
```

Examine full configurations of a Zone `public`:

```bash
firewall-cmd --zone=public --list-all
```

For example:

```txt
public (active)
        target: default
        interfaces: ens160
        services: cockpit
dhcpv6-client ssh
        ports:
        protocols:
        forward: yes
        masquerade: no
        rich rules:
```

This means `ens160` port is for `public`, and allow listed services.

## 3. Service Management

firewalld pre-defined a lot of Service, for example:

- `ssh`: SSH
- `http`: HTTP (TCP 80)
- `https`: HTTPS (TCP 443)
- `dns`: DNS
- `dhcpv6-client`: DHCPv6 Client
- `cockpit`: Cockpit Web management interface

Examine all supported Service:

```bash
firewall-cmd --get-services
```

Examine current allowing Service:

```bash
firewall-cmd --list-services
```

Allow HTTP:

```bash
firewall-cmd --add-service=http
```

Permanetly allow HTTP:

```bash
firewall-cmd --permanent --add-service=http

firewall-cmd --reload
```

Permanetly delete HTTP Service:

```bash
firewall-cmd --permanent --remove-service=http

firewall-cmd --reload
```

Specify Zone:

```bash
firewall-cmd --zone=public --permanent --add-service=http

firewall-cmd --reload
```

*Attention*: If there's no specified Zone, use default Zone by default.

## 4. Port Management

If you're running a not pre-defined Service application, can open the port directly.

For example, allow TCP 8080:

```bash
firewall-cmd --permanent --add-port=8080/tcp

firewall-cmd --reload
```

Allow UDP 5353:

```bash
firewall-cmd --permanent --add-port=5353/udp

firewall-cmd --reload
```

Allow port in scope:

```bash
firewall-cmd --permanent --add-port=8000-8100/tcp

firewall-cmf --reload
```

Delete port:

```bash
firewall-cmd --permanent --add-port=8000-8100/tcp
```

Examine allowed ports:

```bash
firewall-cmd --list-ports
```

Examine specificated Zone's allowed ports:

```bash
firewall-cmd --zone=public --list-ports
```

### What are the differences between Service and Port?

|Service|Port|
|:-|:-|
|`--add-service=http`|`--add-port=80/tcp`|
|Use pre-defined Service configurations|Specify protocol and port manually|
|Can include other firewall configurations|Usually for port allowcation|

Usually use Service first, because it's more convenient, and easier to maintaining.

## 5. Runtime and Permanent

This is a very important feature in firewalld.

firewalld have 2 different configurations:

- Runtime: Current running configurations.
- Permanent: Permanent saved configurations.

|Operation|Runtime|Permanent|
|:-|:-|:-|
|`--add-service=http`|Change|Keep|
|`--permanent --add-service=http`|Keep|Change|
|`--reload`|Reload from Permanent|Keep|

For exmaple:

```bash
firewall-cmd --add-port=8080/tcp
```

Now:

```bash
firewall-cmd --list-ports
```

Can see:

```txt
8080/tcp
```

But:

```bash
firewall-cmd --list-ports --permanent
```

Can't see, because you only changed Runtime.

If you confirm that rules in Runtime have no problem, you can run:

```bash
firewall-cmd --runtime-to-permanent
```

This will sync current Runtime configurations to Permanent

And another way to do it is change Permanent directly:

```bash
firewall-cmd --permanent --add-port=8080/tcp

firewall-cmd --reload
```

The second solution is more recommended, especially daily server maintaining.

RHEL official documentations have also provided a detailed introduction to 2 ways of configuraions [RHEL 9 firewalld Documentations](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_firewalls_and_packet_filters/using-and-configuring-firewalld_firewall-packet-filters)

## 6. Rich Rules

When you need to set firewall configurations based on source IP, target IP, protocol etc., you'll need Rich Rules.

For example:

Allow `192.168.1.100` to access server SSH:

```bash
firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.1.100" service name="ssh" accept'

firewall-cmd --reload
```

Allow whole `192.168.1.0/24` segment to access TCP 8080:

```bash
firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.1.0/24" port port="8080" protocol="tcp" accept'

firewall-cmd --reload
```

Delete Rich Rule:

```bash
firewall-cmd --permanent --remove-rich-rule='rule family="ipv4" source address="192.168.1.100" service name="ssh" accept'

firewall-cmd --reload
```

List Rich Rules:

```bash
firewall-cmd --list-rich-rules
```

Rich Rules can have more refined control then normal Service and Port.

## 7. Interface and Zone Binding

Assuming a server have 2 internet cards:

```txt
ens160  192.168.1.10
ens192  10.0.0.10
```

You wanted:

- `ens160` belongs to `public`
- `ens192` belongs to `internal`

You can execute:

```bash
firewall-cmd --permanent --zone=public --change-interface=ens160

firewall-cmd --permanent --zone-internal --change-interface=ens192

firewall-cmd --reload
```

Check results:

```bash
firewall-cmd --get-active-zones
```

Example:

```txt
public
        interfaces: ens160

internal
        interfaces: ens192
```

*Attention*: Changing internet card belongs may change existing connections' access permissions, confirm the ssh connection won't be aborted before execution if using a remote terminal.