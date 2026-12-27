# Systemctl

`systemctl` is a **systemd** management tool in Linux, for managing system services, examine running status, set startup applications, managing system startup targets etc.

It's one of the most important command in daily maintaining

## Basic Grammar

```bash
systemctl [OPTIONS] COMMAND [UNIT]
```

for example:

```bash
systemctl status ssh
```

## Service Management

Assuming we're managing `ssh.service`:

Start service:

```bash
systemctl start ssh
```

Stop service:

```bash
systemctl stop ssh
```

Restart service:

```bash
systemctl restart ssh
```

Reload service configurations:

```bash
systemctl reload ssh
```

Examine service status:

```bash
systemctl status ssh
```

Examine if the service is running:

```bash
systemctl is-active ssh
```

Examine if the service is a startup application:

```bash
systemctl is-enabled ssh
```

Restart one or more units if active:

```bash
systemctl try-restart ssh
```

Reload first, not supported then restart:

```bash
systemctl reload-or-restart ssh
```

*Attention*:

- `restart`: Stop and start, usually abort existing connections.
- `reload`: Let service read configurations again, may abort connections.
- `daemon-reload`: Read again systemd's Unit files, not same with `reload` of a service.

## Startup Application

Set as startup application:

```bash
sudo systemctl enable ssh
```

Unset as startup application:

```bash
sudo systemctl disable ssh
```

Set as startup application, and start right now:

```bash
sudo systemctl enable --now ssh
```

Unset as startup application, and stop right now:

```bash
sudo systemctl disable --now ssh
```

Mask service (disable manually start or dependencies start):

```bash
sudo systemctl mask ssh
```

Unmask service:

```bash
sudo systemctl unmask ssh
```

It's different between `start` and `enable`:

|Operation|Current Startup|Next Startup|
|:-|:-|:-|
|`start`|Yes|Maybe|
|`enable`|No|Yes|
|`enable --now`|Yes|Yes|
|`disable --now`|No|No|

## Examine Services

List all running services:

```bash
systemctl list-units --type=service
```

List all loaded services:

```bash
systemctl list-units --type=service --all
```

List all installed service unit files:

```bash
systemctl list-unit-files --type=service
```

List failed services:

```bash
systemctl --failed
```

Examine configurations of a specific service:

```bash
systemctl cat ssh
```

## Make a Systemd Service

Assuming you have a Python service:

```bash
/opt/myserver/server.py
```

And you want it to be managed by systemd.

First create unit file:

```bash
sudo nano /etc/systemd/system/myserver.service
```

Write:

```ini
[Unit]
Description=My Python Server
After=network.target

[Service]
Type=simple
User=www-data
WorkingDirectory=/opt/myserver
ExecStart=/usr/bin/python3 /opt/myserver/server.py
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Explainations:

|Parameter|Feature|
|:-|:-|
|`[Unit]`|Service basic informations and dependencies|
|`Description`|Service description|
|`After`|Startup order|
|`[Service]`|Service running parameters
|`Type=simple`|Normal process running in front end|
|`User`|Running user|
|`WorkingDirectory`|Working directory|
|`ExecStart`|Startup command|
|`Restart`|Restart strategy|
|`RestartSec`|Restart waiting time|
|`[Install]`|Install configurations while enable|
|`WantedBy`|Related startup target|

And execute:

```bash
sudo systemctl daemon-reload

sudo systemctl start myserver

sudo systemctl enable myserver
```

after changing file, remember to run `daemon-reload` and `restart`

## Useful Targets

|Name|Description|
|:-|:-|
|`graphical.target`|Provides multiple users access to the system via local terminals and/or through the network. Graphical user interface (GUI) access is offered.|
|`multi-user.target`|Provides multiple users access to the system via local terminals and/or through the network. No GUI access is offered.|
|`runleveln.target`|Provides backward compatibility to SysVinit systems, where n is set to 1–5 for the desired SysV runlevel equivalence.|