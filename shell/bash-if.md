# Bash: If

`if` in bash is used for condition judging, is similar with C / C++.

## Basic Grammar

```bash
if [ CONDITION 1 ]; then
        # Run when CONDITION 1 is met
elif [ CONDITION 2 ]; then
        # Run when CONDITION 2 is met
else
        # Run when all CONDITIONs are not met
fi      # Important, if must be closed by fi
```

*Attention*:

- `then` can make a new line, or put after `;`.
- `fi` is the finish sign of `if`.
- `[` is actually a command, so space of inside and outside can't be omitted.

## Numerical Comparison

Bash doesn't use `==`, `>` to compare numbers, it use a specialized comparison operators.

|Operator|Explaination|
|---|---|
|`-eq`|Equal|
|`-ne`|Not equal|
|`-gt`|Greater than|
|`-lt`|Lower then|
|`-ge`|Greater or equal|
|`-le`|Lower or equal|

For example:

```bash
#!/bin/bash

num=10

if [ "$num" -gt 5 ]; then
        echo "Greater than 5"
else
        echo "Less than or equal to 5"
fi
```

## String Comparison

|Operator|Explaination|
|---|---|
|`=`|String is same|
|`!=`|string is not same|
|`-z`|Length of string is 0|
|`-n`|Length of string is not 0|

For example:

```bash
name="Ubuntu"

if [ "$name" = "Ubuntu" ]; then
        echo "Hello Ubuntu"
fi
```

Check if the string is empty:

```bash
if [ -z "$name" ]; then
        echo "Name is empty"
fi
```

## File Judging

This is a really common way to use `if`.

|Operator|Explaination|
|---|---|
|`-e`|File or directory exist|
|`-f`|Is a normal file|
|`-d`|Is a directory|
|`-L`|Is a symlink|
|`-r`|Able to read|
|`-w`|Able to write|
|`-x`|Able to execute|
|`-s`|Exists and size is greater than 0|
|`-b`|Is a block device|
|`-c`|Is a character device|

For example:

```bash
if [ -f "/etc/os-release" ]; then
        echo "OS Release file exists"
fi

if [ -d "/var/log" ]; then
        echo "Log directory exists"
fi
```

## Multiple Conditions

AND:

```bash
if [ "$num" -gt 0 ] && [ "$num" -lt 100 ]; then
        echo "Between 0 and 100"
fi
```

OR:

```bash
if [ "$name" = "Ubuntu" ] || [ "$name" = "Debian" ]; then
        echo "Debian-based system"
fi
```

Use `[[ ]]`:

Bash also provides a stronger condition expression:

```bash
if [[ "$num" -gt 0 && "$num" -lt 100 ]]; then
        echo "Valid"
fi
```

Use more `[[ ]]` is recommended while having Bash-only scripts.

It supports:

- `&&` and `||`
- String mode comparing
- ERE comparing
- Safer string processing

For exmaple:

```bash
if [[ "$name" == U* ]]; then
        echo "Starts with U"
fi
```

ERE:

```bash
if [[ "$name" =~ ^Ubuntu[0-9]+$ ]]; then
        echo "Matched"
fi
```

## Examine Command Running Status

This is very important on maintaining.

Bash can judge conditions directly by exit code of command.

```bash
if ping -c 1 127.0.0.1 &>/dev/null; then
    echo "Network is working"
else
    echo "Network failed"
fi
```

Exit status:

- `0`: Success (`true`)
- Not `0`: Fail (`false`)

For example, check service:

```bash
if systemctl is-active --quiet ssh; then
    echo "SSH is running"
else
    echo "SSH is not running"
fi
```

## A Important Difference

- [ ... ]: POSIX test command.
- [[ ... ]]: Bash/Ksh conditions expression.
- ( ... ): Child shell.
- { ...; }: Command group in current shell

*Suggestion*:

If you're writing a Bash script:

- Use more `[[ ]]` on condition.
- Use `-f`, `-d`, `-e` etc. to judge file.
- Judge if the command is success, just `if command; then`.
- Use more `""` on variable, to avoid of space and wildcard to get a accident.