## Mint 19.2

### Fix a shutdown error

Install Nvidia drivers through Driver Manager.

Optional (probably):
```
sudo sed -i 's/#DefaultTimeoutStopSec=90s/DefaultTimeoutStopSec=10s/g' /etc/systemd/system.conf
```

### Minimize Thunderbird to tray

`vi /usr/share/applications/thunderbird.desktop` L107 `Exec=kdocker thunderbird %u`
