Mark II robots (serial number ending in 43 through 235). 

From v3.1.1 image to latest v3.2:
https://github.com/microsoft/moabian/releases/tag/v3.1.1

Pre-requisites:

* Open Moab and remove SD Card
* Burn 3.1.1 image (moab.v3.1.1.img.gz) (https://github.com/microsoft/moabian/releases/download/v3.1.1/moab.v3.1.1.img.gz)on SD Card (download from assets https://github.com/microsoft/moabian/releases/tag/v3.1.1)
* Connect Moab to your network via ethernet.
* Attach a keyboard and HDMI monitor for console access

#### 1. Login to Moab

Connect Moab to an HDMI monitor and USB keyboard.
```sh
username: pi
password: raspberry
```

#### 2.  First Boot on 3.1 image and update

Get latest code and update firmware.

```sh
cd moab
git pull
sudo os/setup
sudo bin/flash /home/pi/moab/fw/v3.1.bin
sudo cp os/files/etc/environment /etc/environment
restart
diagnose
level
sudo reboot 0
```

#### 3. Log back in and Test

- Check splash for something like this:

```
 · IP         192.168.x.x
 · Kernel     Linux 5.4.51-v7l+ armv7l
 · Load       0.18 0.32 0.28
 · CPU        53.1° C
 · URL        https://aka.ms/moab
 · FW         3.1.3561226

 ○ Moabian    3.2.0
```

- Calibrate (x2)
- Joystick
- PID
- Brain1
- Restart (Tap power button - Take note if Moab shuts down instead of restarting)


#### 4. Shutdown

Hold power button for 3 seconds


