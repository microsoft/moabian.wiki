# β PLAN

Make sure [Install Moabian v3.0 from scratch](https://github.com/microsoft/moabian/wiki/%CE%B1:-Install-Moabian-3.0-from-scratch). Then log in to remove history and shut down.

```bash
rm -f $HISTFILE && unset HISTFILE && 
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
