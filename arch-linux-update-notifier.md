## Notification if there's an updates in arch linux

### Make a notifier script

First, make a script that gonna notify us if there's an update (whether from official repo or AUR). Here's the script:
```sh
#!/bin/sh

err=$(checkupdates 2>&1 1> /dev/null | wc -l)
ofi=$(checkupdates 2> /dev/null | wc -l)
aur=$(yay -Qua 2> /dev/null | wc -l)
n=$(($ofi+$aur))

[ $err != 0 ] && notify-send "No internet" "Try again" || [ $n != 0 ] && notify-send "$ofi update(s) (main repo)" "$aur update(s) (aur)"
```

That script first check if there's an internet connection or not, if there's no internet connection then abort mission.

### Create systemd service file

After that, run the script automatically using systemd timer which need systemd service file. Make the file inside directory `~/.config/systemd/user/` (if there's none, then create it). The name of the file is `updates-notifier.service`. Here's the content of systemd service file:
```sh
[Unit]
Description=Check and notify pacman and AUR updates

[Service]
Type=simple
ExecStart=/home/bruhtus/.local/bin/updates-notifier
```

### Create systemd timer file

After that, create a systemd timer file so that the script periodically start every hour. Make the file inside directory `~/.config/systemd/user/`. The name of the file is `updates-notifier.timer`. Here's the content of systemd timer file:
```sh
[Unit]
Description=Runs updates-notifier.service every hour

[Timer]
# time to wait after booting
OnBootSec=5min
# time between running each consecutive time
OnUnitActiveSec=1h
Unit=updates-notifier.service

[Install]
WantedBy=timers.target
```

### Enable the systemd timer

The last step is to enable systemd time by using this
```sh
systemctl --user enable updates-notifier.timer --now
```
or
```sh
systemctl --user enable updates-notifier.timer
systemctl --user start updates-notifier.timer
```

### Reference

[Notification updates using systemd](https://eang.it/notifications-of-pacman-updates/)
