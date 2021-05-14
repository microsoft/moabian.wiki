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
sudo apt update -y
sudo apt install -y git

git clone https://github.com/microsoft/moabian moab

sudo moab/os/setup. # takes 12 minutes: it will fail on step 8 by design
sudo reboot now     # log back in
sudo moab/os/setup  # second pass now has the HAT wired up to the Pi for flashing
sudo reboot now
```

#### 4. Install the moab/brain docker image

```sh
cd
wget -q https://github.com/microsoft/moabian/releases/download/v.2.4.0/brain.77b0.tar.gz
docker load < brain.77b0.tar.gz
docker tag 77b0 moab/brain:latest
rm brain.77b0.tar.gz
docker images
sudo moab/bin/flash moab/fw/v3.bin
sudo reboot 0
diagnose
```

#### 5. Test it

Calibrate your Moab. Then run Joystick, PID and Brain mode.

Password-less SSH Access
========================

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
