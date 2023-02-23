Add these lines to the /boot/config.txt

# disable ACT and PWR LEDs
```
#disable ACT and PWR LEDs
dtparam=act_led_trigger=none
dtparam=pwr_led_trigger=default-on
dtparam=pwr_led_activelow=off
```
# disable ethernet port LEDs
```
#disable ethernet port LEDs
dtparam=eth0_led=4 # or 14 instead of 4
dtparam=eth1_led=4 # or 14 instead of 4
```