# Nmap (Network Mapper)

*Attention*: Using some of the operations of `nmap` in some of the envonment is a cybercrime in most of the contries, read:

- United States of America: [Computer Fraud and Abuse Act (CFAA)](https://www.justice.gov/jm/jm-9-48000-computer-fraud)
- United Kingdom of Great Britain and Northern Ireland: [Computer Misuse Act 1990](https://www.legislation.gov.uk/ukpga/1990/18/contents)
- European Union: [Directive 2013/40/EU](https://eur-lex.europa.eu/eli/dir/2013/40/oj/eng)
- People's Republic of China: [Cybersecurity Law of the People's Republic of China](https://www.cac.gov.cn/2025-12/29/c_1768735112911946.htm)

Nmap is a very classic network scanning tool of Linux, used for internet discoveration, port scanning, service identication and network safety analyzing.

## How to Use Nmap

The basic grammar of nmap:

```bash
nmap [OPTIONS] <TARGET>
```

The `TARGET` could be:

- IP Address: `192.168.1.1`
- Domain: `example.com`
- Network Segment: `192.168.1.1/24`
- Multiple Targets: `192.168.1.1 192.168.1.2`

### Basic Scan

Scan a host (scan common 1000 ports by default):

```bash
nmap 192.168.1.1
```

Scan a specific port:

```bash
nmap -p 22,80,443 192.168.1.1
```

Scan port scope:

```bash
nmap -p 1-1024 192.168.1.1
```

Scan all TCP ports:

```bash
nmap -p- 192.168.1.1
```

Scan the whole LAN:

```bash
nmap 192.168.1.0/24
```

## Host Discovery

If you want to know what devices is online in LAN:

```bash
nmap -sn 192.168.1.0/24
```

`-sn` means only do host discovery, don't scan for ports

Layout may looks like:

```txt
Nmap scan report for 192.168.1.1
Host is up (0.0012s latency)

Nmap scan report for 192.168.1.100
Host is up (0.0040s latency)

Nmap done: 256 IP addresses (2 hosts up)
```

## Service Version Identification

This is a very useful function in Nmap:

```bash
nmap -sV 192.168.1.1
```

It will try to identificate the service behind the port and version.

For example:

```txt
PORT    STATE SERVICE VERSION
22/tcp  open  ssh     OpenSSH 9.6
80/tcp  open  http    nginx 1.24.0
443/tcp open  ssl/http nginx 1.24.0
```

*Attention*: This is only a discoveration result, not fully correct.

## OS Identification

```bash
sudo nmap -O 192.168.1.1
```

Nmap will try to identify the operation system based on network protocol stash.

You can also combine:

```bash
sudo nmap -sV -O 192.168.1.1
```

## Useful Options Table

|Operations|Function|
|:-|:-|
|`-sn`|Only do host discovery|
|`-sT`|TCP Connect scan|
|`-sS`|TCP SYN scan|
|`-sU`|UDP scan|
|`-sV`|Service version identification|
|`-O`|OS identification|
|`-p`|Specify port|
|`-p-`|Scan all TCP ports|
|`-Pn`|Skip host discovery|
|`-n`|No DNS resolution|
|`-v`|Verbose|
|`-oN`|Save normal formatted report|
|`-oX`|Save XML report|
|`-oA`|Save multiple formats|

## The Important Concepts

|Status|Meaning|
|:-|:-|
|`open`|The port is open for connection|
|`closed`|Port is able to reach, but there's no service listening|
|`filtered`|Can't confirm port status, usually affected by filter|
|`unfiltered`|Port is able to reach, but can't know open or close|
|`open\|filtered`|Can't know open or filtered|

*Attention*: Scan only the devices that you're allowed to.