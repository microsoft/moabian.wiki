# α PLAN

Turn a blank Raspberry Pi OS Lite image into the Moabian image
developer machine (in about 25 minutes).

#### Make a bootable Raspberry Pi OS microSD card

Download the [Raspberry Pi Imager](https://www.raspberrypi.org/blog/raspberry-pi-imager-imaging-utility/).

For the OS, choose "Raspberry Pi OS (other)" and select **Raspberry Pi
OS Lite (32-bit)**. This is tested with release 2020-08-20 (Linux Kernel 5.4).

You'll need an 8GB microSD card or greater. 

These steps assume a Cat-5 connected Moab to your home network, with
mDNS on your host.

After burning, you must enable SSH access (it's off by default).
Reinsert it into your host and create a file called `ssh` on the `/boot`
partition. On macOS:

```sh
touch /Volumes/boot/ssh
```

#### 1. SSH into the pi

Install the Raspberry Pi OS Lite chip into your Moab and boot it. Then from your host machine:

```sh
ssh pi@raspberrypi.local
password: raspberry
```

#### 2. Clone Moabian and install

```sh
sudo apt install -yq git

git clone --branch dev https://github.com/microsoft/moabian moab  # for dev branch testing
git clone https://github.com/microsoft/moabian moab               # for main branch testing

time sudo moab/os/setup
sudo reboot now
```

#### 3. Build the moab/control docker image

```sh
ssh pi@moab.local
moab/sw/setup 2.4.1  # 6 minutes
```

#### 4. Install the moab/brain docker image

```sh
wget -q https://github.com/microsoft/moabian/releases/download/v.2.4.0/brain.77b0.tar.gz
docker load < brain.77b0.tar.gz
docker tag 77b0 moab/brain:latest
rm brain.77b0.tar.gz
```

#### Balance some ping-pong balls

```sh
up
```

#### Commands

All commands below assume current directory is `~/moab`

| To... | Type |
| ----- | ---- |
| Level 1 Diagnostic | `diagnose` | 
| Watch controller log | `logs` |
| Watch all logs | `dc logs -f` |
| Stop controller | `down` |
| Start controller | `up` |
| Restart controller | `restart` |
| Lift plate half-way for level testing | `level 0.5` |
| Quick firmware restart | `fw-restart` |
| Shutdown Moab | Hold down power button 3 sec or `sudo shutdown now` |


#### Optional: install bare-metal packages for "control" development

> New name is now moab.local

```sh
host % ssh pi@moab.local

cd moab/sw

sudo bin/packages     # ~8m : (for compilers, etc.) 
sudo bin/bcm2835      # 10s : makes /usr/local/lib/libbcm2835.a
sudo bin/pymoab       # 30s : makes /usr/local/lib/libmoab.a
sudo pip3 install -r requirements.txt



# Run moab now in one of two ways:
down                        # ensure docker version isn't running
sudo bin/start              # will auto start a brain
sudo python3 main.py        # without a brain

# press Ctrl-C to quit

```


Development Tips
================

If you plan on developing on the Moab unit, do this section first.

#### 1. Set up an ssh shortcut
```sh
cd ~/.ssh
cat <EOF >> config
Host moab
    Hostname moab.local
    User pi
    IdentityFile ~/.ssh/moabkey
EOF
```

#### 2. Setup an ssh keypair to share with your moab.

```sh
cd ~/.ssh
ssh-keygen -f moabkey -t ed25519
ssh-add moabkey
ssh-copy-id -i moabkey pi@moab.local
```
