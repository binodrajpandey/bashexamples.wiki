Welcome to the bashexamples wiki!
### How to kill the process if you know port number
```
netstat -anv| grep -i "<port-number>"
kill -9 <pid>
example:

netstat -anv| grep -i "6565"
kill -9 1234
```
