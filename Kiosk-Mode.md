# Kiosk Mode

Kiosk mode is an optional mode that can be enabled for continuous use. This prevents damage to the servos and the power board inside the Moab.


### How to enable

To enable kiosk mode with default timeout and location (recommended):

```
cd moab
cd sw
p menu.py --kiosk```


To additionally change either timeout (default 300 seconds or 5 minutes) or dump location (default 2 o'clock hour hand):

```p menu.py --kiosk --kiosk-timeout <timeout in seconds> --kiosk-dump-location <location to dump ball as a clock hand>```