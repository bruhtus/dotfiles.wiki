## Network Manager

### How to check saved wifi password on linux with network manager

```sh
sudo ls /etc/NetworkManager/system-connections

sudo grep ^psk /etc/NetworkManager/system-connections/<wifi-name>
```

### nmcli

- `nmcli device wifi list` or `nmcli d wifi list`.
- `nmcli d wifi list --rescan yes`.
- `nmcli d wifi connect <SSID> password "<password>"`.
- `nmcli connection down <connectionname>` or `nmcli c down <connectionname>`.
- https://www.makeuseof.com/connect-to-wifi-with-nmcli/
