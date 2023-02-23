This information originated from here: 

https://www.jeffgeerling.com/blogs/jeff-geerling/controlling-pwr-act-leds-raspberry-pi

Add these lines to the /boot/config.txt

# disable ACT and PWR LEDs
```
#disable ACT and PWR LEDs
dtparam=act_led_trigger=none
dtparam=pwr_led_trigger=default-on
dtparam=pwr_led_activelow=off
```
The above parameters will cause the PWR and ACT to go off after booting the PI, and will come back on when the PI has been given the shutdown command.

# disable ethernet port LEDs
```
#disable ethernet port LEDs
dtparam=eth0_led=4
dtparam=eth1_led=4
```
or 
```
#disable ethernet port LEDs
dtparam=eth0_led=14
dtparam=eth1_led=14
```
So far I noticed that neitheir set of parameters works for the ETH activity LED's on my PI4 running Bullseye.

```
PRETTY_NAME="Raspbian GNU/Linux 11 (bullseye)"
NAME="Raspbian GNU/Linux"
VERSION_ID="11"
VERSION="11 (bullseye)"
VERSION_CODENAME=bullseye
ID=raspbian
ID_LIKE=debian
HOME_URL="http://www.raspbian.org/"
SUPPORT_URL="http://www.raspbian.org/RaspbianForums"
BUG_REPORT_URL="http://www.raspbian.org/RaspbianBugs"
```