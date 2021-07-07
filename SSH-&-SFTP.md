### SSH file copy
Syntax
```
scp -P <port-number> <source-file> <destination-file>
```
Port is not specified the default value is 22.

#### Examplle
```
scp -P 8022 userattr-cronjob.yml binod@bastion.bebit-dev.com:/home/binod
```

The easiest way to transfer file is using [sftp connection](https://www.digitalocean.com/community/tutorials/how-to-use-sftp-to-securely-transfer-files-with-a-remote-server)
```
sftp -oPort=custom_port sammy@your_server_ip_or_remote_hostname
get remoteFile localFile
put localFile remoteFile
```
With private file
```
sftp -i <private-file> <user>@<host>
```