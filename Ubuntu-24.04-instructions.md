I followed most of the ubuntu 22.04 instructions. I have included the stuff I did specifically for 24.04 here

## remapping some keys
The XPS computer I have does not have dedicated home or end keys. they are shared with the f11 and f12 keys. That is kind of annoying because I use those keys all the time. I found out how to swap them so that they for only those keys i have to push fn + f12 to do f12 and fn + f11 do f11 
I found an ask ubuntu question that solves this [here](https://askubuntu.com/questions/749660/how-can-i-persistently-remap-keys-in-ubuntu-16-04)

to do this, we need to edit the evdev file
`sudo vim /usr/share/X11/xkb/keycodes/evdev`
then fine <FK12> and <END> and swap the numbers on them and <FK11> and <HOME> and swap those. To help keep it reversible I commented out the old ones so they are still there to mark what I did.

Below is a snippet of the code to show what it looks like afterwards
```
        <FK10> = 76;
        // <FK11> = 95;
        <FK11> = 110;
        // <FK12> = 96;
        <FK12> = 115;

        <PRSC> = 107;
        <SCLK> = 78;
        <PAUS> = 127;

        <INS> = 118;
        // <HOME> = 110;
        <HOME> = 95;
        <PGUP> = 112;
        <DELE> = 119;
        // <END> = 115;
        <END> = 96;
        <PGDN> = 117;
```

NOTE: I realized that this kind of screws up external keyboards. In my testing it looks like <kbd>F11</kbd> and <kbd>F12</kbd> are still mapped to <kbd>home</kbd> and <kbd>end</kbd>. But the home and end keys on that one do work. I just couldnt figure out how to do F11 or F12. Which I dont use very much anyways so I will leave it like this for now but there is a caveat

## Disable Terminal Beep
gsettings set org.gnome.desktop.sound event-sounds false

## Wayland
Wayland doenst allow global key bindings from programs so terminator doesnt work in wayland. You can get guake to work and I found another one that works pretty well

for guake: just make a keyboard shortcut with `guake -t`
<img width="513" height="384" alt="image" src="https://github.com/user-attachments/assets/0adc8912-847a-4c16-ab33-d5c6d897d15c" />

Then the other one is a gnome plugin `ddterm` then I just configure that to F1 in the settings and then have it auto launch TMUX for a terminator experience