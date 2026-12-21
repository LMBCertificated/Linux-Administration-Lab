# Rpm - Dpkg Conversion

|Target    |`rpm`|`dpkg`|
|:-|:-|:-|
|Install local package|rpm -i package.rpm|dpkg -i package.deb|
|Upgrade local package|rpm -U package.rpm|dpkg -i package.deb|
|Remove package (keep config)|rpm -e package|dpkg -r package|
|Remove package (delete config)|rpm -e package|dpkg --purge package|
|List all installed package|rpm -qa|dpkg -l|
|Query installed package info|rpm -qi package|dpkg -s package|
|List files included in installed package|rpm -ql package|dpkg -L package|
|Query local package info|rpm -qpi package.rpm|dpkg -I package.deb|
|List files included in local package|rpm -qpl package.rpm|dpkg -c package.deb|
|Find which package included the file|rpm -qf /path/to/file|dpkg -S /path/to/file|