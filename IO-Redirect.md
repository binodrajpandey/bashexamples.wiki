## I/O redirect
In Linux, everything is a file. Regular file, directory, or even devices, all of them are files. Every file has a number called FD. FD can be either 0, 1, or 2.
1. Standard Input(FD=0)
2. Standard Output(FD=1)
3. Standard Error(FD=2)

### Commands
#### 1. STDOUT redirect
```
date 1>stdout.log
```
Where 1 is optional because the default value is 1.
If you want to append the log.
```
date >>stdout.log
cat stdout.log
```
File content has
```
Sat Oct 24 12:30:24 JST 2020
Sat Oct 24 12:32:29 JST 2020
```
#### 2. STDERR redirect
```
ls -l randomfile.txt 2>stdout.log
cat stdout.log
ls: randomfile.txt: No such file or directory
```
#### 3. Redirect both STDOUT and STDERR 
```
(date; ls -al random) &>stdout.log
```
or
```
(date;ls -al random)>>stdout.log 2>>stdout.log
```
or 
```
(date;ls -al random)>>stdout.log 2>&1
```