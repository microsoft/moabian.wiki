Mark II robots (serial number ending in 43 through 235). 
Latest (v3.3) image:
https://github.com/microsoft/moabian/releases/tag/v3.3.0

Pre-requisites:

* Open Moab and remove SD Card
* Burn 3.3.0 image (v3.3.0.img.gz) on SD Card (download from assets https://github.com/microsoft/moabian/releases/tag/v3.3.0)
* Connect Moab to your network via ethernet.
* Attach a keyboard and HDMI monitor for console access

#### 1. Login to Moab

Connect Moab to an HDMI monitor and USB keyboard.
```sh
username: pi
password: raspberry
```

#### 2.  First Boot on 3.1 image and update to 3.2

Get latest code and update firmware.

```sh
cd moab
sudo os/setup
sudo reboot 0

diagnose
level
sudo shutdown 0
```

#### 3. Log back in and Test

- Check splash for something like this:

```
 · IP         http://192.168.1.200
 · OS         Raspbian GNU/Linux 10 (buster)
 · Kernel     Linux 5.10.103-v7l+ armv7l
 · Load       0.01 0.14 0.12
 · CPU        47.2° C
 · URL        https://aka.ms/moabian
 · FW         3.3.2301608

 ○ Moabian    3.3.0 · main:D177 # this will be current branch
```

- Calibrate (x2)
- Joystick
- PID
- Brain1
- Restart (Tap power button - Take note if Moab shuts down instead of restarting)


#### 4. Shutdown

Hold power button for 3 seconds


