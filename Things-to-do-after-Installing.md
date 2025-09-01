The current community preview offers booting directly to a GNUstep based desktop environment.  It uses xfce-panel with vala-panel-app-menu along with dbuskit to provide global menus for both GNUstep and non GNUstep apps.  It uses xfce window manager as the window manager.  These components are being replaced as the project evolves with more GNUstep native solutions but are intended to demonstrate a high level of GNUstep integration with non GNUstep applications. 

Here is a snapshot of the functionality included in the current preview:

* Install GhostBSD
* Manage boot environments
* Update the system
* Install more packages
* Run additional non GNUstep applications by using Tools -> Run and simply typing the typing the name with or without full path
* Shutdown, restart functionality added to Workspace

After installing some additional wrappers which offer better integration can be installed by cloning a repo:

https://github.com/gershwin-desktop/gershwin-universe-wrappers

New wrappers can be created and contributed by using this repo:

https://github.com/gershwin-desktop/gershwin-wrapper-tools

As wrappers are created, validated they can be contributed to the gershwin-universe-wrappers repo by making a fork, creating a PR.  These will eventually be part of an app store where the install process will be automated.

This repo can also be used to install GNUstep applications that are known to work well or have been fixed to work with with Gershwin integrations

https://github.com/gershwin-desktop/gershwin-universe-apps
