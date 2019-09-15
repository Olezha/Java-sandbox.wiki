## Mint 19.2

### [Fix a structurally slow shutdown](https://easylinuxtipsproject.blogspot.com/p/bugs.html#ID26)

Does shutting down your computer always last extremely long? Then you can try to fix it by forcing your system to limit the shutdown process to 10 seconds. Note: this hack might be disruptive, so only use it when shutting down always clearly takes far too long!

Proceed like this:

`sudo sed -i 's/#DefaultTimeoutStopSec=90s/DefaultTimeoutStopSec=10s/g' /etc/systemd/system.conf`

Should you ever wish to undo this, then this is the command that reverts systemd's shutdown to the defaults:

`sudo sed -i 's/DefaultTimeoutStopSec=10s/#DefaultTimeoutStopSec=90s/g' /etc/systemd/system.conf`
