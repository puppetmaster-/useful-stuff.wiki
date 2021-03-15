| Number  | Permission Type | Symbol |
| --------------- | --------------- | --------------- |
| 0 | No Permission  | — |
| 1 | Execute | –x |
| 2 | Write | -w- |
| 3 | Execute + Write | -wx |
| 4 | Read | r– |
| 5 | Read + Execute | r-x |
| 6 | Read + Write | rw- |
| 7 | Read + Write + Execute | rwx |

![Linux Permission](https://user-images.githubusercontent.com/10463138/111156099-a2a0ca80-8595-11eb-8a50-86eca786af82.png)<br/>
(type) (owner) (group) (all users)<br/>
(d) (rwx) (r-x) (r-x)

r = 4; w = 2; x = 1<br/>
(d) (4+2+1) (4+0+1) (4+0+1)<br/>
755<br/>
[linux-file-directory-permissions-cheat-sheet](https://www.thegeekdiary.com/linux-file-directory-permissions-cheat-sheet/)
