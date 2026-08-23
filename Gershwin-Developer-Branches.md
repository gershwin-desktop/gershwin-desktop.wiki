## Installing Gershwin Desktop from developer branches

Note it would be important to disable existing loginmanagers, and install xlibre beforehand.  Xorg should work as well but is less tested, and therefore may have more issues.  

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

