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