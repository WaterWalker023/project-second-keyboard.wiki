## formatting

nameofkey.txt

every file follows the same format of
1. type of macro
2. nothing yet (you can put some notes here)
3. first var
4. second var
5. third var
6. ...

***
### send keys
```
send

send delay between lines (int)
enter on line end (bool)
send line 1 (string)
send line 2 (string)
send line 3 (string)
send line 4 (string)
...
```
***
### toggle shortcut
```
toggle

send (string)
send (string)
```

toggle always send the first string first after restart

***
### run program
```
run

program path (string)
folder where the program opens (string)
min max hide
```

min: launch minimized

max: launch maximized

hide: launch hidden

***
### toggle program
```
toggleapp

program path (string.exe)
program path with launch parimters (string)

```
***

### reload macroboards
```
reload
```
restarts the macroboard program

***

### tooltip
```
tooltip

show text as tooltip (string)
```

***

### shutdown/restart computer
```
shutdown

shutdown code (int)
confirm tooltip (string)
```
0 = Logoff
1 = Shutdown
2 = Reboot
4 = Force
8 = Power down

you can add numbers together so 4 + 2 = 6 which forces a reboot 

you need to press this hotkey twice to confirm

***

### open website
```

website

link to website (string)
```
can also be a html file on the computer