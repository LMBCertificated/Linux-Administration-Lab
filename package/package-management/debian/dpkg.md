# Dpkg

`dpkg` is a low-end package manager, is also basics of Ubuntu, Debian or Kali Linux etc.

## Install and Remove

Install `.deb` package:

```bash
sudo dpkg -i package.deb
```

Remove package, keep configuration files:

```bash
sudo dpkg -r PACKAGE
```

Remove package and it's configuration files:

```bash
sudo dpkg -P PACKAGE
```

Force overwrite package conflicts:

```bash
sudo dpkg -i --force-overwrite package.deb
```

*Attention*: `dpkg -i` won't install missing dependencies from internet.

If having problem after installation:

```bash
sudo apt --fix-broken install
```

## Examine Installed Packages

List all installed packages:

```bash
dpkg -l
```

Examine a specific package:

```bash
dpkg -l PACKAGE
```

Examine details of a package (status, version, dependencies etc.):

```bash
dpkg -s PACKAGE
```

List all files installed by package:

```bash
dpkg -L PACKAGE
```

Search for which package does the file belongs:

```bash
dpkg -s /path/to/file
```

## Examine Not Installed Packages

`dpkg` can also check local `.deb` files:

Examine metadata:

```bash
dpkg-deb -I package.deb
```

Examine folder tree inside package:

```bash
dpkg-deb -c package.deb
```

Examine controlling informations:

```bash
dpkg-deb -f package.deb
```

For example:

```bash

dpkg-deb -f package.deb Package Version Architecture Depends
```

## Package Database Management

Examine if there's a configuration error or installation not complete package:

```bash
dpkg --audit
```

Configure all unpackaged but configutaion not finished packages:

```bash
sudo dpkg --configure -a
```

List package selections status:

```bash
dpkg --get-selections
```

## Dpkg -l

While running `dpkg -l`, this output all of the informations about current installed.

```bash
dpkg -l
```

Could see output like this:

```txt
ii  bash      5.3-2ubuntu1  amd64  GNU Bourne Again SHell
```

Explainations:

- `ii ` This is the package status, the package status is separated by 3 characters: Desired, Status and Error.

Desired Table:

|Desired|Meaning|
|:-|:-|
|`u`|Unknown|
|`i`|Install Desired|
|`r`|Remove Desired|
|`p`|Purge Desired|
|`h`|Version Hold Desired|

Status Table:

|Status|Meaning|
|:-|:-|
|`n`|Not installed|
|`i`|Installed|
|`c`|Only configuration files left (use purge to remove them)|
|`U`|Unpacked, not configured|
|`F`|Configurations not complete|
|`H`|Installation not complete|
|`W`|Trigger awaited|
|`t`|Trigger pending|

Err Table:

|Err|Meaning|
|:-|:-|
|` `|No error|
|`R`|Reinstallation required|

- `bash`: Package name
- `5.3-2ubuntu1`: Package version
- `amd64`: Package architecture
- `GNU Bourne Again SHell`: Explainations

## Where are the Databases?

The dpkg database in Ubuntu / Debian is usually at:

```txt
/var/lib/dpkg/
├── available
├── diversions
├── info/
├── lock
├── status
├── status-old
└── updates/
```

Some important to remeber files:

- `/var/lib/dpkg/status`: Known packages' status, version, dependencies informations.
- `/var/lib/dpkg/info/`: File list of a package, maintaining scripts etc.
- `/var/lib/dpkg/updates/`: Temporary files while database updating.

*Suggestion*: Not to write `/var/lib/dpkg/status` directly, and not to delete any file under `/var/lib/dpkg/`, by deleting files may break the package system