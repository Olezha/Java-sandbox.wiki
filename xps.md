## Mint 19.2

### Fix a structurally slow shutdown

```
sudo sed -i 's/#DefaultTimeoutStopSec=90s/DefaultTimeoutStopSec=10s/g' /etc/systemd/system.conf
```
