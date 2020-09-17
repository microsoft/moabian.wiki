export LC_ALL=C.UTF-8
ssh pi@raspberrypi.local
sudo apt install -yq git
git install https://github.com/microsoft/moabian moab

# remove credentials in moab/.git

time sudo moab/os/setup		# 10 min
sudo reboot now

time sudo moab/sw/setup 2.4
docker load < /boot/brain.77b0.tar.gz
docker tag 7 moab/brain:latest
up
diagnose
down

sudo rm /boot/token
sudo rm /boot/brain*
sudo rm -rf moab/.git
 rm .bash_history
 sudo shutdown now
 
(test power button shutdown)

# CLEAR HISTORY