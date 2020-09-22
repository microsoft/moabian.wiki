# α PLAN

Turn a blank Raspberry Pi OS Lite image into the Moabian image
developer machine (in about 25 minutes).

Make a Raspberry Pi OS microSD card
-----------------------------------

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
moab/sw/setup 2.4  # 6 minutes
```

#### 4. Install the moab/brain docker image

> TODO: until github.com/microsoft/moabian: contact Scott until suitable download spot is found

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
| Lift plate half-way for level testing | `zaxis 0.5` |
| Quick firmware restart | `fw-restart` |
| Shutdown Moab | Hold down power button 3 sec or `sudo shutdown now` |


#### Optional: install bare-metal packages for "control" development

> New name is now moab.local

```sh
host % ssh pi@moab.local

cd moab/sw/scripts

sudo scripts/packages     # ~8m : (for compilers, etc.) 
sudo scripts/bcm2835      # 10s : makes /usr/local/lib/libbcm2835.a
sudo scripts/pymoab       # 30s : makes /usr/local/lib/libmoab.a
sudo pip3 install -r requirements.txt

# Run moab now two ways:
sudo scripts/start              # will auto start a brain
sudo python3 main.py            # without a brain


```

Optional: One-time Host Keys Setup
----------------------------------

Generate a Github [personal access token](https://github.com/settings/tokens).

Name it **moab**. Check "repo", then Generate Token button.  Save
contents on your host to a file called `token` and copy it to the pi:

```sh
scp token pi@raspberrypi.local:.
password: raspberry
```

Now you can log in with simply `ssh moab`.

99. IMPORTANT

```sh
docker save sha > ~/control.sha.tar
```
> clear hidden files from ~
> tag that moab/control docker image

Development Tips
================

If you plan on developing on the Moab unit, do this section first.

#### 1. Set up an ssh shortcut
```sh
cd ~/.ssh
cat <EOF >> config
Host moab
    Hostname raspberrypi.local
    User pi
    IdentityFile ~/.ssh/moab
EOF
```

#### 2. Setup an ssh keypair to share with your moab.

```sh
cd ~/.ssh
ssh-keygen -f moab -t ed25519
ssh-add moab
ssh-copy-id -i m2 pi@moab.local
```

#### 3. Switch to a better shell: zsh

```bash
sudo apt install -y --no-install-recommends neovim zsh git
git clone https://github.com/scottstanfield/dmz
dmz/install.sh      # ignore error on solarized8_flat (hit enter)
chsh -s /usr/bin/zsh
exit                # log back in from host
```

# on mac w/STICK
cd containers
scp pi-dev:containers/control.sha.tar
pigz control.sha.tar
cd usbstick
make-stick.sh

# Burn Raspbian lite
> Burn rpi os lite on 16GB microSD
> put back in moab and boot (w/HDMI)

# on clean-pi, mount STICK 
lsblk
sudo mount /dev/sda1 /mnt
tar xvf /mnt/moabian.tar
sudo moabian/install.sh
sudo reboot now

# now you have a clean Moabian, but no docker containers

# reboot
sudo mount /dev/sda1 /mnt
/mnt/containers/dockerload.sh       # don't run this as sudo

sudo mount /dev/sda1 /mnt
> gunzip -c /mnt/brain1.tar.gz | docker load
> gunzip -c /mnt/moab-control.tar.gz | docker load
> docker tag 77b0 moab/brain
> docker tag 77b0 moab/brain:2.0
> docker tag e49c moab/moab-control
> docker tag e49c moab/moab-control:2.2

history -c
 sudo shutdown now

# back on macOS

a) do a block copy of the sd card (20 min. for 16 GB microSD)
b) use pishrink.sh on the raw image to create the FINAL img

https://github.com/Drewsif/PiShrink

```sh
diskutil list           # locate the microSD /dev/disk4 
sudo dcfldd if=/dev/disk2 of=moabian.img
scp moabian.img moana:sdcard
ssh moana
sudo ./pishrink.sh -v -a -p -Z moabian.img
```

# helpful raspbian / debian commands

lsmod       # show installed linux modules
uname -r    # show linux version (5.4.51-v7l+ GNU?Linux)
