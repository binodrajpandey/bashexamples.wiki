### special characters
```
\u the username of current user
\n new line
\h host name up to the first .
\s the name of the shell
\t the current time in 24 hours format
\w the current working directory
```
Suppose the bashrc file content is like:
```
PS1="\h\u\s\t\wDaju: ";
export PS1;
```
then `source /etc/bashrc` the result should be:
`PCN-490binodraj-pandey-bash18:29:09~/projectDaju:`
  
where,
- `PCN-490` is a hostname
- `binodraj-pandey` is current username
- `bash` is the name of shell
- `18:29:09` is the current time in 24 hours date format
- `~/project` is current working directory

Color:
```
PS1="$(tput setaf 166)\h\u\s\t\wDaju:$(tput sgr0) ";
export PS1;
```
