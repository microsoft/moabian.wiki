If you are already on a v3 release, login to Moab and do the following:

```
cd ~/moab
git fetch
git checkout $(git describe --tags $(git rev-list --tags --max-count=1)) # Get the latest tagged release
git pull        
sudo os/setup
sudo reboot 0
```
