If your Moab is somehow missing the default *BRAIN1*, follow this script to restore:

```sg
cd ~
wget https://github.com/microsoft/moabian/releases/download/v.2.4.0/brain.77b0.tar.gz
docker load < brain.77b0.tar.gz
docker tag 77b0 moab/brain:latest
rm brain.77b0.tar.gz
```

Now restart docker and see if the brain appears using the `brains` command:bas

```sh
moab/bin/restart
brains -l
```