# Uncomplicated Firewall (ufw)

***WIP***

`ufw` is designed to give iptables a better and clear front face.

## 1. Set default strategy

Default deny in, allow out, this is the basic of safety.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

> Default strategies will not show in the `ufw status` list, keep the rule list clear.

*(optional, more strict)*: default deny forward *(normal servers don't need forward)*

```bash
sudo ufw default deny routed
```

## 2. Allow necessary port

```bash
# you must allow ssh, 