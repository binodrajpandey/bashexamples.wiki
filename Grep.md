## grep (global regular expression print)
### 1. Search keyword in the file
```
grep "Jane Williams" names.txt
```
Result:
```
John Williams
John Williamson
```
### 2. Search Keyword with the exact word
```
 grep -w "John Williams" names.txt
```
Result:
```
John Williams
```
### 3. Case insensitive
```
grep -wi "John Williams" names.txt
```
Result:
```
john williams
John Williams
```
### 4. Line number
```
grep -win "John Williams" names.txt
```
Result:
```
51: john williams
431: John Williams
```
### 5. Before Line
``` 
grep -win -B 4 "John Williams" names.txt
```
Result:
```
47- .....
48- .....
49- .....
50- .....
51: john williams
427- .....
428- .....
429- .....
430- .....
431- John Williams
```
### 6. After Line
```
grep -win -A 4 "John Williams" names.txt`
```
### 7. Before and after line
```
grep -win -C 2 "john Williams" names.txt
```
### 8. Multiple files
```
grep -win "John Williams" ./*
grep -win "John Williams" ./*.txt
grep -winr "John Williams" ./
```
### 9. Matching file names only
```
grep -wirl "John Williams" .
```
Result:
```
./memo.txt
./names.txt
./Personal/email.txt
```
### 10. Number of matches
```
grep -wirc "John Williams" .
```
Result:
```
./.DS-store: 0
./memo.txt: 1
./names.txt: 2
./Personal/email.txt: 1
```
### 11. Pipe
```
history | grep "git commit" | grep "dotfiles"
grep "...-...-...." names.txt
```
Result:
```
999-897-6663
```
Mac grep version is of BSD and Linux version is GNU. To install gnu grep on the mac hit following command.
``` 
brew install grep
ggrep -V 
ggrep -P "\d{3}-\d{3}-\d{3}" names.txt
```
