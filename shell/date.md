# date

`date` is a command to show the current date of the current PC.

For example:

```bash
date
```

May get:

```txt
Sun Dec 27 04:00:21 PM CET 2026
```

This means:

```txt
Sunday
December, 27
4:00:21 PM at CET
2026
```

You can modify the layout format of `date`, for example:

```bash
date +"%A, %B %d %Y"
```

You may get

```txt
Sunday, December 27 2026
```

Use `date +"<seq>"` to modify output format.


Sequences of `date`

|Sequence|Description|
|:-|:-|
|%a|The abbreviated weekday name|
|%A|The full weekday name|
|%b|The abbreviated month name|
|%B|The full month name|
|%c|The date and time|
|%C|The century (e.g., 20)|
|%d|The numeric day of month|
|%D|The full numeric date|
|%e|The day of month, space padded|
|%F|The full date in SQL format (YYYY-MM-dd)|
|%g|The last two digits of year of the ISO week number|
|%G|The year of the ISO week number|
|%h|An alias for %b|
|%H|The hour in 24-hour format|
|%I|The hour in 12-hour format|
|%j|The numeric day of year|
|%k|The hour in 24-hour format, space padded|
|%l|The hour in 12-hour format, space padded|
|%m|The numeric month|
|%M|The minute|
|%n|A newline character|
|%N|The nanoseconds|
|%p|AM or PM|
|%P|Lowercase am or pm|
|%r|The full 12-hour clock time|
|%R|The full 24-hour hour and minute|
|%s|The seconds since 1970-01-01 00:00:00 UTC|
|%S|The second|
|%t|A tab character|
|%T|The full time in hour:minute:second format|
|%u|The numeric day of week; 1 is Monday|
|%U|The numeric week number of year, starting on Sunday|
|%V|The ISO week number|
|%w|The numeric day of week; 0 is Sunday|
|%W|The week number of year, starting on Monday|
|%x|The locale’s date representation as month/day/year or day/month/year|
|%X|The locale’s full time representation|
|%y|The last two digits of the year|
|%Y|The full year|
|%z|The time zone in +hhmm format|
|%:z|The time zone in +hh:mm format|
|%::z|The time zone in +hh:mm:ss fotmat|
|%:::z|The numeric time zone with: to necessary precision|
|%Z|The alphabetic time zone abbreviation|