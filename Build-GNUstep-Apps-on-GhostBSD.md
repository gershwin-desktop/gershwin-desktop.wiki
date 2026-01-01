> [!NOTE]
> This page is outdated. Use https://github.com/gershwin-desktop/gershwin-build instead.

GhostBSD by default does not include libraries and tools needed to build applications.  Run the following commands to install the necessary additional packages for this:

```
sudo pkg install -g 'GhostBSD*-dev'
sudo pkg install gershwin-developer
```

As long as zsh is used nothing else should be needed for this.  If zsh is not used make sure to source GNUstep.sh:

```
. /System/Library/Makefiles/GNUstep.sh
```

After this after downloading your applications sources run the following:

```
gmake
sudo gmake install
```
