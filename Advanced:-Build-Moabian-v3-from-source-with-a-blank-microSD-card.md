Turn a blank Raspberry Pi OS Lite image into the Moabian image
developer machine (in about 25 minutes).

#### Make a bootable Raspberry Pi OS microSD card

1. Download the [Raspberry Pi Imager](https://www.raspberrypi.org/blog/raspberry-pi-imager-imaging-utility/) (v1.7.2 as of this time)

2. For the OS, choose "Raspberry Pi OS (other)" and select **Raspberry Pi
OS Lite (Legacy)**. Debian "Buster" 2022-04-04. This is tested with release 2020-08-20 (Linux Kernel 5.10).

<img width="792" alt="image" src="https://user-images.githubusercontent.com/58437613/188054145-c77ee79b-1b40-4815-aef0-3346e8222857.png">

3. You'll need an 8GB microSD card or greater. Insert and choose that storage device.

4. Click the GEAR icon, enable SSH, and set the password for the `pi` user. Typically `raspberry` has been used, but you can change it here. Leave the default username `pi`.

<img width="546" alt="image" src="https://user-images.githubusercontent.com/58437613/188054281-95b8640e-7780-49cf-9eb9-ab4bd4e89d1f.png">

It's at this point, you may pre-configure your Wi-Fi:

<img width="478" alt="image" src="https://user-images.githubusercontent.com/58437613/188054689-3afcb41a-09ec-4bea-aa3a-eca72181904c.png">


#### 1. SSH into the pi

Install the Raspberry Pi OS Lite chip into your Moab and boot it. Then from your host machine:

```sh
ssh pi@raspberrypi.local
password: raspberry
```

#### 2. Clone Moabian and install

```sh
sudo apt update -y && sudo apt upgrade -y
sudo apt install -y git

git clone https://github.com/microsoft/moabian moab

sudo moab/os/setup  # takes 12 minutes: it will fail on step 8 by design
sudo reboot now     # log back in
sudo moab/os/setup  # second pass now has the HAT wired up to the Pi for flashing
sudo reboot now
```

#### 4. Install the moab/brain docker image

```sh
cd
wget https://github.com/microsoft/moabian/releases/download/v.2.4.0/brain.77b0.tar.gz
docker load < brain.77b0.tar.gz
docker tag 77b0 moab/brain:latest
rm brain.77b0.tar.gz
docker images
sudo moab/bin/flash moab/fw/v3.bin
sudo reboot 0
diagnose
```

#### 5. Test it

Both `splash` and `diagnose` are useful for quick tests.

<img width="772" alt="image" src="https://user-images.githubusercontent.com/58437613/188331901-fabafacb-e2eb-4020-b350-0dde8b4c08d6.png">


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
