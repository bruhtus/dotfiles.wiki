## Touchpad Config

Check the touchpad name using this command:
```sh
sudo updatedb #update database for locate command
locate Xorg.0.log #obtain the path Xorg.0.log
egrep "Using input driver 'libinput'" /path/to/Xorg.0.log #Use any path from output of the command before
```
And then check your touchpad hardware name, for example: "FocalTechPS/2 FocalTech Touchpad".

After that create/edit the file in `/etc/X11/xorg.conf.d/30-touchpad.conf` with the following content:
```sh
Section "InputClass"
	...
	Identifier "FocalTechPS/2 FocalTech Touchpad"
	Driver "libinput"
	MatchIsTouchpad "true"
	Option "Natural Scrolling" "true"
	Option "Tapping" "on"
	...
EndSection
```

> Please keep in mind that "FocalTechPS/2 FocalTech Touchpad" is the hardware name

For more info check [here](https://wiki.archlinux.org/index.php/Libinput#Via_Xorg_configuration_file).
