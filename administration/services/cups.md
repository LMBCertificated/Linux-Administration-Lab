# CUPS (Common UNIX Printing System)

CUPS (Common UNIX Priniting System) is a useful printing service on Linux/Unix. Simply, it's for managing printers and printing queue.

## CUPS Web Managing Page

CUPS have a local Web page for managing, simply, open it with your browser:

[**CUPS Administration Page**](http://localhost:631)

The page is on http://localhost:631.

Pages:

- Printers: Examine currently set up printers.
- Jobs: Examine printing jobs queue.
- Administration: Add printer, managing server.
- Classes: Manage printer group.

When adding a printer, usually need to choose USB, IPP or internet printer, and configure driver or driver-less printer support.

## Use Command Line to Manage Printers

Examine all printers:

```bash
lpstat -p -d
```

Examine printer devices URI:

```bash
lpinfo -v
```

Examine avaliable drivers:

```bash
lpinfo -m
```

Examine printing queue:

```bash
lpstat -o
```

Examine detailed status:

```bash
lpstat -t
```

Add printer, assuming printer supports IPP Everywhere, IP location is `192.168.1.100`:

```bash
sudo lpadmin -p OfficePrinter -E -v ipp://192.168.1.100/ipp/print -m everywhere
```

Parameters explainations:

- `-p`: Specify printer name.
- `-E`: Enable printer and allow connections.
- `-v`: Specity printer device URI.
- `-m everywhere`: Use IPP Everywhere, drive-less mode.

This is a modern internt printer configurations way.

## Print File

CUPS use `lp` and `lpr` commands.

Use default printer:

```bash
lp document.pdf
```

Specify printer:

```bash
lp -d OfficePrinter document.pdf
```

Specify A4 paper:

```bash
lp -d OfficePrinter -o media=A4 document.pdf
```

Print 3 pieces:

```bash
lp -d OfficePrinter -n 3 document.pdf
```

Double-sided printing (if the printer supports)L

```bash
lp -d OfficePrinter -o sides=two-sided-long-edge document.pdf
```

Cancel task:

```bash
cancel JOB_ID
```

Cancel all of the tasks of a printer:

```bash
cancel -a OfficePrinter
```

## Auto Detect Printers

You'll need the following packages to do auto detect printers:

```txt
avahi-daemon
avahi-utils
```

Avahi is used for finding devices which broadcast in LAN through mDNS

Searching printers:

```bash
ipinfo -v
```

It lists all of the devices which CUPS could found, for example:

```txt
network ipp
network ipps
network dnssdL//HP%20Printer._ipp._tcp.local/network socket://192.168.1.100:9100
```

Could also search for IPP services in internet:

```bash
avahi-browse -rt _ipp._tcp
```

Search for IPPS:

```bash
avahi-browse -rt _ipps._tcp
```

## Make CUPS Into LAN Printing Service

Assuming:

- Ubuntu Server: 192.168.1.10
- USB printer is connected at Ubuntu Server
- Other devices in LAN need to use this printer

First start printer sharing:

```bash
sudo cupsctl --share-printers
```

And specify printer to share:

```bash
sudo lpadmin -p OfficePrinter -o printer-is-shared=true
```

*Attention*: **DO NOT** open to the whole internet, only allow trusted LAN to access TCP 631 is recommended.