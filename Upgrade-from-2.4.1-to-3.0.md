Moab serial number > 50 (M2-00000050) are version Moabian 2.4.1.  
Follow these steps to upgrade to v3 (as of Feb 16, 2021, in beta). 

Prerequisite: Connect Moab to your network via ethernet or wifi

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

> Your 2.4.1 image looks like this when logged in:

```
pi@192.168.2.239's password:
Linux moab 5.4.51-v7l+ #1333 SMP Mon Aug 10 16:51:40 BST 2020 armv7l
Last login: Mon Sep 21 22:52:35 2020 from fe80::46e:8b9a:a58b:7a79%eth0

 · IP         192.168.2.239
 · Kernel     Linux 5.4.51-v7l+ armv7l
 · Load       1.00 0.46 0.17
 · CPU        52.1° C
 · URL        https://aka.ms/moab
 ○ Moabian    2.4.1


SSH is enabled and the default password for the 'pi' user has not been changed.
This is a security risk - please login as the 'pi' user and type 'passwd' to set a new password.


Wi-Fi is currently blocked by rfkill.
Use raspi-config to set the country before use.

pi@moab~ $

```


#### 2. Get version 3 and update

```bash
down
cd moab
cp docker-compose.yml ~
git reset --hard && git clean -f -d

git fetch
git checkout v3
sudo os/setup       # takes about 6 minutes
sudo reboot now
```

#### 3. Log back in

```diagnose    # if tests fail see troubleshooting guide```

This saves the log to `log.csv` and enables the debug window

```sh
cd moab/sw
p run.py
p run.py -d                              # show camera view in web page
p run.py -l -d                           
p run.py -l -d -c brain
p run.py -l -lf log.csv -d -c custom1
```

#### 4. Start the web server manually

In a new terminal window, ssh to pi@moab.local

```
p moab/sw/stream/app.py
```


#### Commands

| To... | Type |
| ----- | ---- |
| Level 1 Diagnostic | `diagnose` | 
| Stop brains | `down` |
| Start brains | `up` |
| Restart brains | `restart` |
| Quick firmware restart | `fw-reset` |
| Shutdown Moab | Hold down power button 3 sec or `sudo shutdown now` |



Development Tips
================

If you plan on developing on the Moab unit, do this section first.

#### 1. Setup an ssh keypair to share with your moab.

```sh
cd ~/.ssh
ssh-keygen -f moabkey -t ed25519
ssh-copy-id -i moabkey pi@moab.local
```

#### 2. Set up an ssh shortcut

On your computer (Mac):

```sh
cd ~/.ssh
cat <<EOF >> config
Host moab
    Hostname moab.local
    User pi
    IdentityFile ~/.ssh/moabkey
EOF
```



