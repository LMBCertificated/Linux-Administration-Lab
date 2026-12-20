# POSIX Standard Signal List

|Signal |Operation |Illustrate|
|:-|:-|:-|
|SIGABRT|Abort+core|triggered with abort()|
|SIGALRM|Abort     |alarm() / settimer timer finish|
|SIGBUS |Abort+core|bus error|
|SIGCHLD|Ignore    |child process stop or abort|
|SIGCONT|Continue  |continue stopped process|
|SIGFPE |Abort+core|arithmetic exception (e.g. divide by 0)|
|SIGHUP |Abort     |terminal hang up / parent process exit|
|SIGILL |Abort+core|illegal operation|
|SIGINT |Abort     |terminal ctrl-c|
|SIGKILL|Abort     |cannot be caught, blocked or ignored|
|SIGPIPE|Abort     |writing to a pipe with no reader|
|SIGQUIT|Abort+core|terminal ctrl-\ |
|SIGSEGV|Abort+core|segmentation fault|
|SIGSTOP|Stop      |same as SIGKILL|
|SIGTERM|Abort     |universal stop request|
|SIGTSTP|Stop      |terminal ctrl-z|
|SIGTTIN|Stop      |background process reading terminal|
|SIGTTOU|Stop      |background process writing terminal|
|SIGUSR1|Abort     |user custom|
|SIGUSR2|Abort     |user custom|
|SIGPOLL|Abort     |asynchronous i/o event|
|SIGIO  |Abort     |same as SIGPOLL|
|SIGPROF|Abort     |profilling timer|
|SIGSYS |Abort+core|illegal system invoke|
|SIGTRAP|Abort+core|trap|
|SIGURG |Ignore    |out-of-band data arrival|
|SIGVTALRM|Abort   |virtual timer|
|SIGXCPU|Abort+core|exceed CPU time limit|
|SIGXFSZ|Abort+core|exceed file size limit|