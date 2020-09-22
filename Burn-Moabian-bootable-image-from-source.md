# β PLAN

```bash
ssh pi@raspberrypi.local

export LC_ALL=C.UTF-8
sudo apt install -yq git
git clone https://github.com/microsoft/moabian moab

# remove credentials in moab/.git

time sudo moab/os/setup		# 7 min
sudo reboot now

time moab/sw/setup 2.4          # 12 min

wget -q https://github.com/microsoft/moabian/releases/download/v.2.4.0/brain.77b0.tar.gz
docker load < brain.77b0.tar.gz
rm brain.77b0.tar.gz
docker tag 77b0 moab/brain:latest

up
diagnose
down

sudo rm /boot/token
sudo rm /boot/brain*
 rm .bash_history
 sudo shutdown now

```