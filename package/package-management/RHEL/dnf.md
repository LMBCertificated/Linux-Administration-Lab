# DNF

`dnf` is a RPM package management application of RHEL, Fedora, Rocky Linux, CentOS etc.

`dnf` is the successor of `yum`, it have better dependencies management and better speed. 

Now Fedora start to use DNF5, which is basically compatiable with classic `dnf`.

## Package Management Basics

Install package:

```bash
sudo dnf install PACKAGE
```

Remove package:

```bash
sudo dnf remove PACKAGE
```

Reinstall package:

```bash
sudo dnf reinstall PACKAGE
```

Upgrade all packgaes:

```bash
sudo dnf upgrade
```

Upgrade specific package:

```bash
sudo dnf upgrade PACKAGE
```

Search package:

```bash
dnf search PACKAGE
```

Examine package informations:

```bash
dnf info PACKAGE
```

List installed packages:

```bash
dnf list installed
```

List avaliable packages:

```bash
dnf list avaliable
```

*Attention*: `update` and `upgrade` is usually linked together.

## Repository Management

`dnf` use repository to get packages.

By this, word 'repository' is shorten by 'repo'.

List all repos:

```bash
dnf repolist
```

List all repos, including disabled repos:

```bash
dnf repolist --all
```

Examine detailed information of repo:

```bash
dnf repoinfo
```

Refresh repo cache:

```bash
sudo dnf makecache
```

Clean cache:

```bash
sudo dnf clean all
```

The repos configurations is usually at:

```txt
/etc/yum.repos.d/
```

Configuration files is usually `.repo` files.

For examine:

```ini
[fedora]
name=Fedora
baseurl=https://example.com/repo/
enabled=1
gpgcheck=1
```

*Attention*: `example.com` is an example url.

## Package Dependencies Management

Search for what package does the file belongs:

```bash
dnf provides /path/to/executable
```

Examine package dependencies:

```bash
dnf repoquery --requires PACKAGE
```

Examine reversed dependencies:

```bash
dnf repoquery --whatrequires PACKAGE
```

Clean useless dependencies:

```bash
sudo dnf autoremove
```

## History Management

`dnf` will record package management operations, which is useful for administrator of system.

Examine history operations:

```bash
dnf history
```

Examine detailed informations of operation ID 5:

```bash
dnf history info 5
```

Try to undo operation 5:

```bash
sudo dnf history undo 5
```

*Attention*: `undo` need the current repo still provides the package, and may censored by dependencies.

DNF5 also provides operations `redo` etc.

## Package Groups

`dnf` can also manage a group of packages.

List groups:

```bash
dnf group list
```

Examine detailed information of group:

```bash
dnf group info "GROUP NAME"
```

Install group packages:

```bash
sudo dnf install "GROUP NAME"
```

Remove group packages:

```bash
sudo dnf remove "GROUP NAME"
```

This is convenient for development, server environemnts.

## Others

Check package database problem:

```bash
dnf check
```

Check for upgrade:

```bash
dnf check-upgrade
```

Sync installed packages to repo version:

```bash
sudo dnf distro-sync
```

Downgrade package:

```bash
sudo downgrade PACKAGE
```

Download RPM package:

```bash
dnf download PACKAGE
```

Lock package version:

```bash
sudo dnf versionlock PACKAGE
```

Examine package status analyze:

```bash
dnf status
```

In this, `distro-sync` need a attention: It's not just upgrade, it will also downgrade packages, to make package version is same with repo

## DNF4 and DNF5

| |DNF4|DNF5|
|---|---|---|
|Language|Python|C++|
|Speed|Relatively slow|Faster|
|Command compatible|Classic commands|Mostly compatible|
|Used by default|Before Fedora 41|After Fedora 41|