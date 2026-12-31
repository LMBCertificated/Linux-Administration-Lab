# Grep

`grep` is one of the most useful text searching command in Linux, used for finding specified line from file or command output.

For system maintaing, this is a very important tool, especially for log checking, configuration file and process information.

## Basic Grammar

```bash
grep [OPTIONS] PATTERN [FILE...]
```

For example:

```bash
grep "root" /etc/passwd
```

This search for every line include `root` in `/etc/passwd`.

```bash
grep "error" /var/log/syslog
```

This search for every line include `error` in `/var/log/syslog`

## Options

|Option|Function|
|---|---|
|`-i`|Ignore uppercase / lowercase|
|`-v`|Reversed matching, not include lines with specific context|
|`-n`|Show line number|
|`-r`|Recursive search|
|`-R`|Recursive search, follow symlinks|
|`-l`|Only show matched filenames|
|`-c`|Count matching lines|
|`-w`|Match the whole word|
|`-x`|Match the whole line|
|`-o`|Output only matched part|
|`-E`|Use extend regular expression|
|`-F`|Assuming PATTERN as normal text|
|`-A N`|Show N lines after matched lines|
|`-B N`|Show N lines before matched lines|
|`-C N`|Show N lines around matched lines|

## Examples

Ignore uppercase / lowercase:

```bash
grep -i 'error' syslog
```

Can match:

```txt
error
ERROR
Error
eRrOr
...
```

Show line number:

```bash
grep -n 'root' /etc/passwd
```

Output is like:

```txt
1:root:x:0:0:root:/root:/bin/bash
```

Reversed matching:

```bash
grep -v '^#' /etc/ssh/sshd_config
```

Exclude all lines starting with `#`

If also want to exclude empty lines:

```bash
grep -vE '^(#|$)' /etc/ssh/sshd_config
```

Recursive search:

```bash
grep -rn 'PermitRootLogin' /etc/ssh/
```

This search specified context in the whole directory, and show filename and line number.

Show contexts:

```bash
grep -C 3 'Failed Password' /var/log/auth.log
```

Show 3 lines around matched lines.

Useful for troubleshooting SSH login problem.

## Grep and Pipe

This is the most valueable function.

You can make other command's output to grep.

For example:

Finding running processes:

```bash
ps aux | grep nginx
```

Finding loaded Kernel module:

```bash
lsmod | grep vbox
```

Finding systemd service:

```bash
systemctl list-units | grep ssh
```

Finding disk devices:

```bash
lsblk | grep nvme
```

*Attention*: `ps aux | grep nginx` may also find grep itself, can use:

```bash
pgrep -a nginx
```

## Regular Expression

`grep` support Basic Regular Expression (BRE) by default.

Use `-E` can enable Extended Regular Expression (ERE).

|ERE|Explaination|
|---|---|
|`^abc`|Starting with abc|
|`abc$`|Ending with abc|
|`a.c`|Any character between a and c|
|`a*`|Repeat the character once or many times|
|`[0-9]`|Any number|
|`[a-z]`|Any lowercase character|
|`a\|b`|OR in BRE (use `a\|b` in ERE)|

*Attention*: In ERE, OR is written as `|` instead of `\|`.

For example:

```bash
grep -E 'error|warning|failed' syslog
```

Search for `error`, `warning` and `failed` in a same time.

Search for numbers:

```bash
grep -E '[0-9]+' file.txt
```

Easy for to search IPv4:

```bash
grep -E '[0-9]{1,3}(\.[0-9]{1,3}){3}' file.txt
```

This is just a format finding, won't check if the IP address is legal.

## grep, egrep and fgrep

|Command|Meaning|
|---|---|
|`grep`|BRE|
|`grep -E`|ERE|
|`grep -F`|No RE|
|`egrep`|Old form for `grep -E`|
|`fgrep`|Old form for `grep -F`|

In modern linux, `grep -E` and `grep -F` is more recommended.