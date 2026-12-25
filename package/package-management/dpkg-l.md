# Dpkg -l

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