# XFCE4 Cheat Sheet

### Xfce 4 Window Manager Keyboard Shortcuts


| key(s) | Description |
|------------ | ------------------------------ |
|Alt + F4 |	Close window|
|Alt + F5 |	Maximize window|
|Alt + F6 |	Maximize vertically|
|Alt + F7 |	Maximize horizontally|
|Alt + F8 |	Hide window|
|Alt + F9 |	Shade window|
|Alt + F10 |	Stick window|
|Alt + Tab	| Cycle windows focus|
|Ctrl + Shft + Alt + Arrow (up, down, left, or right) |	Move window|
|Shft + Alt + Arrow (up, down, left, or right) |	Resize window|
|Shft + Alt + Page_Up |	Raise window|
|Shft + Alt + Page_Down |	Lower window|
|Alt + F11 |	Toggle fullscreen|
|Ctrl + Alt + Arrow right arrow |	Next workspace|
|Ctrl + Alt + Arrow left |	Previous workspace|
|Alt + Insert |	Add a workspace|
|Alt + Delete |	Delete a workspace|
|Ctrl + F(N) |	Go to workspace number N (1-9)|
|Alt + Ctrl + [Home\|End] |	Move the window to previous|next workspace|
|Alt + Ctrl + keypad key number N |	Move a window to workspace number N (1-9)|
|Alt + F1 |	Start xfhelp4|
|Alt + F2 |	Start xfrun4|
|Alt + Ctrl + Delete |	Lock the screen|

### Swap Control and Caps Lock Keys
**Option 1: Make the Caps Lock key another control key (with no Caps Lock key)**
```bash
/usr/bin/setxkbmap -option 'ctrl:nocaps'
```

**Option 2: Swap them**
```bash
/usr/bin/setxkbmap -option 'ctrl:swapcaps'
```

Note: setxkbmap is additive. To clear previous set options, use an empty
argument first:
```bash
/usr/bin/setxkbmap -option '' -option 'ctrl:swapcaps'
```

To make sure this happens every time XFCE4 comes up, add an entry to
_Settings_ > _Session and Startup_ > _Application Autostart_, as shown below:

![Swaping caps](https://lh3.googleusercontent.com/KWB5eyR7mf09WVLR1wh-Oc4ltnB88hMQwZZHMEIdJTE8L2GpzeXl8FA42qVmhphLCri9EoDH=w1894-h899-rw)

### xfce4 whiskermenu key

_All Settings_ > _Keyboard_ > _Application Shortcuts_. Add a shortcut
for the command `xfce4-popup-whiskermenu` and bind it to the keyboard
shortcut of your choice.