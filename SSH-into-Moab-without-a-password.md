On your host computer, create a public/private keypair.

```sh
cd ~/.ssh
ssh-keygen -f moabkey -t ed25519
ssh-add moabkey
ssh-copy-id -i moabkey pi@moab.local
```

Next, create an ssh alias so you can simply type `ssh moab` to log in.

```sh
cd ~/.ssh
cat <EOF >> config
Host moab
    Hostname moab.local
    User pi
    IdentityFile ~/.ssh/moabkey
EOF
```
