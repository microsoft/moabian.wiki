# β PLAN

After testing all aspects of alpha, now repeat, but stop after building container.

```bash
ssh pi@raspberrypi.local

export LC_ALL=C.UTF-8
sudo apt install --no-install-recommends -yq git
git clone https://github.com/microsoft/moabian moab

# remove credentials in moab/.git

time sudo moab/os/setup		# 7 min
sudo reboot now

time moab/sw/setup 2.4.1          # 12 min

wget -q https://github.com/microsoft/moabian/releases/download/v.2.4.0/brain.77b0.tar.gz
docker load < brain.77b0.tar.gz
docker tag 77b0 moab/brain:latest
rm brain.77b0.tar.gz

up
diagnose
down

cat /dev/null > ~/.bash_history && history -c && sudo shutdown now

```

### Eject and insert into card reader on macOS

# on mac w/STICK
```bash
cd containers
scp pi-dev:containers/control.sha.tar
pigz control.sha.tar
cd usbstick
make-stick.sh
```

# on clean-pi, mount STICK 
lsblk
sudo mount /dev/sda1 /mnt
tar xvf /mnt/moabian.tar
sudo moabian/install.sh
sudo reboot now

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
