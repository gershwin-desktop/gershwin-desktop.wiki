## Devuan on Raspberry Pi 5/500

> [!CAUTION]
> As of January 25, 2026 this in known to be broken.

Using the Raspberry Pi Imager tool, flash the following zip file to a microSD card (it creates the partitions automatically):
https://arm-files.devuan.org/RaspberryPi%20Latest%20Builds/rpi-5-devuan-excalibur-6.12.62-arm64-ext4-2025-12-21-0316.zip

The rest is done via SSH, which is preconfigured on the Devuan image.

```
ssh devuan@devuanpi.local # Password: devuan
```

Then follow https://github.com/gershwin-desktop/gershwin-build standard procedure:

```
#  Get the rest of the requirements for building
git clone https://github.com/gershwin-desktop/gershwin-build.git && cd gershwin-build
sudo ./bootstrap.sh
./checkout.sh
# Build and install Gershwin from sources
sudo make install
```

Finally, run `/System/Library/Scripts/SystemPrepare.sh`. It will configure the system to boot straight into Gershwin Desktop.

## Raspberry Pi OS

Should work similar as the above, but has not been tested yet.