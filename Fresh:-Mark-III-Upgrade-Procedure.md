Moab serial number > 50 (M2-00000236) are version Moabian 2.4.1.  
Follow these steps to upgrade to v3 (as of Feb 16, 2021, in beta). 

Pre-requisites:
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

#### 2. Get version 3 and update

```bash
down
cd moab

git fetch
git reset --hard
git checkout main
git pull
sudo os/setup
sudo reboot now
```

#### 3. Log back in

```
diagnose
```

#### 4. Test

- Bot INFO (get IP Address)
- Webserver (type IP Address into web browser)
- Calibrate (x2)
- Joystick
- PID
- Brain1
- Restart (Tap power button - Take note if Moab shuts down instead of restarting)


#### 5. Shutdown

Hold power button for 3 seconds
