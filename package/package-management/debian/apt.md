# Apt

`apt` (Advanced Package Tool) is the core package managing application in Debian / Ubuntu, you can't leave it while install, update, delete packages in daily in basic.

## Package Management Basics

Update application index:

```bash
sudo apt update
```

Upgrade installed packages:

```bash
sudo apt upgrade
```

Auto update, used for adjusting dependencies to complete the update:

```bash
sudo apt full-upgrade
```

Install package:

```bash
sudo apt install PACKAGE
```

Remove package, keep configuration files:

```bash
sudo apt remove PACKAGE
```

Remove package and it's configuration files:

```bash
sudo apt purge PACKAGE
```

Clean unused dependencies:

```bash
sudo apt autoremove
```

Clean installed cache of packages:

```bash
sudo apt clean PACKAGE
```

Clean out-dated cache of packages:

```bash
sudo apt auto-clean
```

## Examine for Information

Search package:

```bash
apt search PACKAGE
```

Examine package details:

```bash
apt show PACKAGE
```

List packages:

```bash
apt list
```

List installed packages:

```bash
apt list --installed
```

List upgradeable packages:

```bash
apt list --upgradeable
```

Examine version and package source information:

```bash
apt policy PACKAGE
```

## Dependencies Management

This is a really important part of APT.

Assuming you install:

```bash
sudo apt install nginx
```

APT will automatically process:

- Nginx itself
- Nginx dependencies
- Other necessary packages
- Dependencies between packages

So there's some commands for finding them:

Examine dependencies:

```bash
apt depends nginx
```

Examine reversed dependencies (what package is depended on this package):

```bash
apt rdepends nginx
```

Do not install recommeded package, only package and necessary dependencies:

```bash
sudo apt install --no-install-recommends nginx
```

Reinstall package:

```bash
sudo apt install --reinstall nginx
```

## Version and Source Managing

Examine sources:

- For systems later then Debian 13 / Ubuntu 24.04, using DEB822 format:

```txt
/etc/apt/sources.list.d/*.sources
```

- For systems earlier then Debian 13 / Ubuntu 24.04, using One-line-stype format:

```txt
/etc/apt/sources.list
/etc/apt/sources.list.d/*.list
```

Examine package version:

```bash
apt list -a PACKAGE
```

Install specificated version:

```bash
sudo apt install PACKAGE=VERSION
```

Block update:

```bash
sudo apt-mark hold PACKAGE
```

Unblock update:

```bash
sudo apt-mark unhold PACKAGE
```

Examine update blocked packages:

```bash
apt-mark showhold
```

## APT and dpkg

[dpkg.md](./dpkg.md)

Those 2 tools always show together.

- APT:

```md
**High-End Package Management**

- Automatic dependencies
- Manage package sources
- Download packages online
- Upgrade and remove packages
```

- dpkg:

```md
**Low-End Package Management**

- Install local `.deb` files
- Examine installed packages
- Manage package database
- Doesn't automatically process with dependencies
```

For example:

Use APT install local `.deb`:

```bash
sudo apt install ./package.deb
```

Use dpkg:

```bash
sudo dpkg -i package.deb
```

If there's dependencies problem while installation:

```bash
sudo apt --fix-broken install
```

## Quick Finding

|Command|Function|
|---|---|
|`sudo apt update`|Update package database|
|`sudo apt upgrade`|Update installed packages|
|`apt list --upgradeable`|List upgradeable packages|
|`apt search KEYWORD`|Search for packages|
|`apt show PACKAGE`|Examine package informations|
|`dpkg -l`|List installed packages|
|`dpkg -s PACKAGE`|Examine if the package is installed|
|`dpkg -L PACKAGE`|List files installed by package|
|`dpkg -S FILE`|Search for file belonging|
|`sudo apt autoremove`|Clean useless dependencies|

## Used Places of APT

The common distributions which using APT:

- Ubuntu
- Debian
- Linux Mint
- Kali Linux
- Pop!_OS
- elementary OS
- Deepin