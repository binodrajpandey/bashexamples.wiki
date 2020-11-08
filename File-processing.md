## 1. Display content of the file with line number.
```
cat -b a.txt
```
## 2. word count
```
wc a.txt
       2       7      33 a.txt
```
which gives the number of lines, number of words, and number of bytes.
## 3. Go to other users home directory
```
cd ~username
```
### 4. Create parent directory
```
mkdir -p /tmp/amrood/test
```
### 5. Change permission Symbolic mode
```
$ls -l testfile
-rwxrwxr--  1 amrood   users 1024  Nov 2 00:10  testfile
$chmod o+wx testfile
$ls -l testfile
-rwxrwxrwx  1 amrood   users 1024  Nov 2 00:10  testfile
$chmod u-x testfile
$ls -l testfile
-rw-rwxrwx  1 amrood   users 1024  Nov 2 00:10  testfile
$chmod g = rx testfile
$ls -l testfile
$chmod o+wx,u-x,g = rx testfile
$ls -l testfile
-rw-r-xrwx  1 amrood   users 1024  Nov 2 00:10  testfile
```
### 6. Change owner and group
```
chown USER FILE
chown :GROUP FILE
chown USER:GROUP FILE
```