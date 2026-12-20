# Linux FHS

## 1. /

**/bin**  
Basic command in binary file  

**/sbin**  
System manage command, usually can only executed by root  

**/etc**  
Specific config files for local (e.g. networking)  

**/boot**  
Bootloaders, inclued vmlinuz and initrd  

**/dev**  
Devices interface  

**/lib**  
Shared libs for */bin* and */sbin*, kernel modules  

**/home**  
Home directory for normal users  

**/root**  
Home directory for root  

**/tmp**  
Temporary directory for every user, clean up on every reboot  

**/usr**  
2-leveled structure, for user data and programs in read-only mode, usually can be shared by couple systems  

**/var**  
Changeable data (files which will changes a lot while executing something)  

**/opt**  
Third-party packs, programs usually saved in independent subdirectory  

**/proc**  
Virtual filesystem, no disk usage, providing the real-time information of kernel and tasks  

**/sys**  
Virtual filesystem, no disk usage, providing informations about kernel device and drivers  

**/mnt**  
Temporary mount point for administrators  

**/media**  
Automatically mount portable storage medium mount point  

## 2. /usr/

**/usr/bin**  
Most of the user command  

**/usr/sbin**  
Not crucial system manage command  

**/usr/lib**  
Shared libs for */usr/bin* and */usr/sbin*  

**/usr/local**  
Local installed software by administrator, structure inside is usually similar with */usr/*  

**/usr/share**  
Irrelevant shared data (e.g. docs */usr/share/doc*)  

**/usr/include**  
Headers for C/C++  

**/usr/src**  
Source code of kernel and headers  

## 3. /var/

**/var/log**  
Log files by system and apps  

**/var/cache**  
Caches by apps (safe to delete)  

**/var/lib**  
Status informations of apps (e.g. databases)  

**/var/spool**  
Queue data of printing or mail  

**/var/tmp**  
Temporary files, but keep on reboot  

**/var/lock**  
.lock files when coordinate resources  

**/var/run**  
Running data, usually soft link to */run*  

**/var/opt**  
Variable data for */opt*  

**/var/local**  
Variable data for */var/local*  