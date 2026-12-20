# Sed

## Basic

1. `sed` ***DO NOT*** changes the original file, just output.

## Environment

GNU sed 4.9

Have a file `test`, include:

```txt
AAA
BBB
AAA
BBB
CCC
AAABBB
```

Have a file `operations`, include:

```txt
s/AAA/changedA
CCC/d
```

## Operation s

```bash
$ sed 's/var1/var2/' file
```

Change all of the "var1" into "var2" in file "file"

example:

```bash
$ sed 's/AAA/changed/' test
changed
BBB
changed
BBB
CCC
changedBBB
```

## Operation d

```bash
$ sed '/var1/d' file
```

Delete all of the lines include "var1" in file "file"

example:

```bash
$ sed '/AAA/d' test
BBB
BBB
CCC
```

## Operation c

```bash
$ sed '${number}ctext' file
```

Change the ${number} line into "text" in file file

example:

```bash
$ sed '4cDDD' test
AAA  
BBB  
AAA  
DDD
CCC  
AAABBB
```

## Option -e

```bash
$ sed -e 'operation1' ; 'operation2' file
$ sed -e 'operation1' ; 'operation2' ; 'operation3' ... file
```

-e allow to do 2 or more operations to one file

example:

```bash
$ sed -e 's/AAA/changedA/' ; '/CCC/d' test
changedA
BBB
changedA
BBB
changedABBB
```

## Option -f

```bash
$ sed -f operationfile file
```

Do operations from file operationfile to file file

You don't need to specify `-e` if there are 

example:

```bash
$ sed -f operations test
changedA
BBB
changedA
BBB
changedABBB
```