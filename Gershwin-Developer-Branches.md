## Installing Gershwin Desktop from developer branches

```
git clone -b dev https://github.com/gershwin-desktop/gershwin-developer.git /Developer
/Developer/Library/Scripts/bootstrap.sh
BRANCH=dev /Developer/Library/Scripts/checkout.sh
cd /Developer && make install
. /System/Library/Makefiles/GNUstep.sh
dscli init
/System/Library/Scripts/SystemPrepare.sh
reboot
```

After the reboot is complete you can login as `admin` with no password. Passwords can be set and users can be managed with `sudo dscli`.

