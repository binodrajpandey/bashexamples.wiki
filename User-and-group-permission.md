1. Create a new file

`$ touch new-file.sh`

2. List out the result with file permission
```
$ls -al
total 16
-rw-r--r--  1 binodraj-pandey  BEBIT\Domain Users  2326 Sep 12 12:12 gram-agent.yaml
-rw-r--r--  1 binodraj-pandey  BEBIT\Domain Users   743 Sep 10 19:46 log4j2.xml
-rw-r--r--  1 binodraj-pandey  BEBIT\Domain Users     0 Sep 12 12:54 new-file.sh
```
where a is used to show hidden file which will starts from . like .gitignore
l is used to list the result with permission.

We can see the permission sets.

- user --> binodraj-pandey -->will have read and write permission (rw-)
- group --> anyone in the BEBIT\Domain group --> will have only read permission (r--)
- rest of the world --> will have only read permission (r--)
```
octal value
1 --> execute
2 --> write
4 --> read
```
So based on the above
```
- If we have a number 5 we have read and execute permission.
- If we ahve a number 6 we have read and write permission
- If we have a number 7 we have all read write and execute permission'
```
eg: for -rw-r--r-- set -->644 where 6 is for a user, 4 is for user group and last 4 is for rest of the world.

3. Modify the permission
```
$ ls -l
total 16
-rw-r--r--  1 binodraj-pandey  BEBIT\Domain Users  2326 Sep 12 12:12 gram-agent.yaml
-rw-r--r--  1 binodraj-pandey  BEBIT\Domain Users   743 Sep 10 19:46 log4j2.xml
-rwxrwxr--  1 binodraj-pandey  BEBIT\Domain Users     0 Sep 12 12:54 new-file.sh
```
Here we can see, for new-file.sh, both user and user group has file read, write and execute permission.

4. Change ownership of a directory

`sudo chown -R alice:alice sample-dir` here left value is user and right value of colon is a group.