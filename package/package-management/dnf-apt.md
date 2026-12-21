# Dnf - Apt Conversion

|Target |`dnf`|`apt`|
|:-|:-|:-|
|Refresh source cache|dnf check-update|apt update|
|Install software|dnf install software|apt install software|
|Remove software|dnf remove software|apt remove software|
|Completely remove software (include config)|dnf remove software|apt purge software|
|Upgrade all installed software|dnf upgrade|apt upgrade|
|Search software|dnf search software|apt search software|
|Clean useless dependencies|dnf autoremove|apt autoremove|
|Find file is provided by which software|dnf provides /path/to/file|apt-file search /path/to/file|
