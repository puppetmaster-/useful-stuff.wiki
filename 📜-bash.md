## $(()) - arithmetic
`x=$((1+1))`

## brace expansion
`xyz{.gif,.png}` -> xyz.gif xyz.png

## array
`x=(1 2 3 4)`

## reference a variable
`${var}`

## run a command and assign output
`VAR={cat file.txt}`

## ${parameter/pattern/string} - pattern matching
`${var//search/replace}`

## ${} - parameter expansion
`month=("Jan" "Feb" "Mar" "Apr" "May" "Jun" "Jul" "Aug" "Sep" "Oct" "Nov" "Dec")`

`${month[3]}`

## run group of commands in a subshell
`(cd ~/music; pwd)`

## run group of commands in same process
`((cd ~/music; pwd))`

## [
In Bash the [ is a builtin command as well as an executable. [[ is just a keyword to Bash.

## regex example
`[[ $line =~ [[:space:]]*?(a)b ]]`

For example, the following will match a line (stored in the shell variable line) 

if there is a sequence of characters in the value consisting of any number, including zero, 

of space characters, zero or one instances of ‘a’, then a ‘b’:

## alias

use alias in script

```
alias foo="echo test"
$ echo ${BASH_ALIASES[foo]}
```

## Links
[all about curly braces bash](https://www.linux.com/topic/desktop/all-about-curly-braces-bash/)

[bash - manual](http://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html)

[b0rk - bash error](https://twitter.com/b0rk/status/1314345978963648524)

[b0rk - brackets cheat sheet](https://twitter.com/b0rk/status/1312573876640063488/photo/1)

[echo with color](https://misc.flogisoft.com/bash/tip_colors_and_formatting)