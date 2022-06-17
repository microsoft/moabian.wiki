Follow these steps to upgrade to v3 (as of Feb 16, 2021, in beta). 

Pre-requisites:
* Open Moab and remove SD Card
* Burn 3.1 image on SD Card

* Connect Moab to your network via ethernet.
* Attach a keyboard
* Attach an HDMI monitor

#### 1. Login to Moab

(Option 1) ssh into Moab
```sh
ssh pi@moab.local
password: raspberry
```

(Option 2) Connect Moab to an HDMI monitor and USB keyboard.
```sh
username: pi
password: raspberry
```

#### 2.  First Boot on 3.1 image and update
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

#### 3. Log back in

```
diagnose
```

#### 4. Test

- Check splash for valid IP Address 

 · IP         192.168.1.200

 · Kernel     Linux 5.4.51-v7l+ armv7l


 · Load       0.18 0.32 0.28

 · CPU        53.1° C

 · URL        https://aka.ms/moab

 · FW         3.1.3561226

 ○ Moabian    3.2.0

 (if IP Address looks like above 192.168....  not starting with 169 or 127 )

- Calibrate (x2)
- Joystick
- PID
- Brain1
- Restart (Tap power button - Take note if Moab shuts down instead of restarting)


#### 5. Shutdown

Hold power button for 3 seconds


