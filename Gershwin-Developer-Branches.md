## Installing Gershwin Desktop from developer branches

Note that it would be important to disable existing login managers and install XLibre beforehand. Xorg should work as well but is less tested, and therefore may have more issues.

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

After the reboot is complete you can log in as `admin` with no password. Passwords can be set and users can be managed with `sudo dscli`.