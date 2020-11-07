### sed
- Sed stands for stream editor.
Consider we have text.txt with following content.
```
10 tiny toes
this is that
5 funny 0
one two three
tree twice
```
### 1. Substitute the only first occurrence in each line.
```
$ cat text.txt | sed 's/t/T/'
10 Tiny toes
This is that
5 funny 0
one Two three
Tree twice
```
```
$sed 's/t/T/' text.txt
10 Tiny toes
This is that
5 funny 0
one Two three
Tree twice
```
Case insensitive 

### 2. Replace all occurrences in the file 
```
$ sed 's/t/T/g' text.txt
10 Tiny Toes
This is ThaT
5 funny 0
one Two Three
Tree Twice
```
Specific line 
```
 sed '2s/t/T/g' text.txt
10 tiny toes
This is ThaT
5 funny 0
one two three
tree twice
```
### 3 replace in original file
```
$ sed -i 's/t/T/g' text.txt
```
For MAC
```
$ sed -i '' 's/t/T/g' text.txt 

``` 
### 4. Replace only if it is in the begining of the line
```
$ sed 's/^t/ooo/g' text.txt
10 tiny toes
ooohis is that
5 funny 0
one two three
oooree twice
```
### 5. Replace only if it is in the end of the line
```
$ sed 's/e$/ooo/g' text.txt
10 tiny toes
this is that
5 funny 0
one two threooo
tree twice
```
### 6. Replace alpha numeric character
```
$ sed 's/[0-9]/*/g' text.txt
** tiny toes
this is that
* funny *
one two three
tree twice
```
**NOTE:** [0-9A-Za-z]=[0-z]
```
$ sed 's/[0-z]/*/g' text.txt
** **** ****
**** ** ****
* ***** *
*** *** *****
**** *****
```

### 7. Replace by itself with extra value
```
$ sed 's/[0-9][0-9]*/(&)/g' text.txt
(10) tiny toes
this is that
(5) funny (0)
one two three
tree twice
```
Where * means 0 or more.
### 8. Delimeter
```
$ echo a/bc|sed 's/\//*/g'
a*bc
```
OR
```
$ echo a/bc|sed 's_/_*_g'
a*bc
```
ie. we can replace `/` by any character
### 9. Except some pattern
```
$ sed 's/[^0-z]/*/g' text.txt
10*tiny*toes
this*is*that
5*funny*0
one*two*three
tree*twice*
```
some examples:
```
$ sed 's/[][0-z] /*/g' text.txt
```
### 10. multiple replace
```
$ sed 's/twice/None/g;s/three/All/g' text.txt
10 tiny toes
this is that
5 funny 0
one two All
tree None
```
### 11. Delete line
Delete first line
```
$ sed '1d' text.txt
this is that
5 funny 0
one two three
tree twice
```
Delete 2-4 lines
```
$ sed '2,4d' text.txt
10 tiny toes
tree twice
```
Delete 1st and 3rd line
```
sed -e '1d' -e '3d' text.txt
```
### 12. Print lines
```
$ sed -n '1p' text.txt
10 tiny toes
$ sed -n '2,4p' text.txt
this is that
5 funny 0
one two three
```
Print pattern matching line
```
$ sed -n '/funny/p' text.txt
5 funny 0
```
### 13. case insensitive
 (MAC does not support so use gnu sed with the following command)
```
$ gsed 's/Tiny/Mini/gi' text.txt 
10 Mini toes
this is that
5 funny 0
one two three
tree twice
```
### 14. Change line
```
$ gsed '/tiny/c\i changed it' text.txt
i changed it
this is that
5 funny 0
one two three
tree twice
```
### 15. using file
```
echo -e "1d\n2d\n5d" > commands.txt
sed -f commands.txt books.txt
``` 
Deletes 1st, 2nd and 5th line.
