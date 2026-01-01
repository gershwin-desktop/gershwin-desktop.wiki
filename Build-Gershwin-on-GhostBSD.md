> [!NOTE]
> This page is outdated. Use https://github.com/gershwin-desktop/gershwin-build instead.

This article explains how to build some of the Gershwin components using another desktop.  This is for advanced developers who want to work on components that are normally provided by package.  This will result in a very plain installation with no global defaults for GNUstep or extra preferences for integrations.

```
sudo pkg install gershwin-tools-make
sudo pkg install gershwin-libs-base
sudo pkg install gershwin-libs-gui
sudo pkg install gershwin-libs-back
```


GhostBSD by default does not include libraries and tools needed to build applications.  Run the following commands to install the necessary additional packages for this:

```
sudo pkg install -g 'GhostBSD*-dev'
sudo pkg install gershwin-developer
```

GNUstep.sh is automatically installed by gershwin-ghostbsd-settings but we are not using that so source GNUstep.sh:

```
. /System/Library/Makefiles/GNUstep.sh
```

After this after download, build and install Workspace from sources by run the following:

```
git clone https://github.com/gershwin-desktop/gershwin-workspace.git
cd gershwin-workspace
./configure
gmake
sudo -E gmake install
openapp GWorkspace
```

Repeat the process for System Preferences:

```
git clone https://github.com/gershwin-desktop/gershwin-systempreferences.git
cd gershwin-systempreferences
gmake
sudo -E gmake install
openapp SystemPreferences
```