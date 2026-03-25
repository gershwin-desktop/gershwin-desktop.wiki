Covering the month leading up to the GNUstep Official Meeeting on 2026-04-11

## GNUstep bugs affecting Gershwin
* [Application Menus and NSPopUpButtons don't stay open anymore after releasing mouse button](https://github.com/gnustep/libs-gui/issues/336)
* [clang 22 libs-base configure step fails on Linux](https://github.com/gnustep/libs-base/issues/589) - This has been patched in Gershwin to fix Arch Linux builds

## Gershwin Build ##
* Added rpcbind pkg for devuan required by DirectoryServices
* Fix libdispatch performance patch so it applies to latest upstream changes

## Gershwin Workspace
* Fixed thumbnail generation, enabled it by default, and made it automatic with FSWatcher
* Added vendor detection for X11 server to distinguish Xorg vs XLibre
* Fixed applying default wallpaper for new users

## Gershwin Components ##
* Added ALSA backend support for testing and setting sound alerts
* Added support for critical group mapping (audio, video, render, input) for all Gershwin users created by dscli
* Convert Sound prefpane from manual timers to dispatch
* Modified SudoAskPass to use Gershwin DirectoryServices to only prompt for password when required, validate password, and fix password authentication
* Modified LoginWindow to cleanup forked processes such as GNUstep pasteboard server so sessions do not launch with zombies
* Fixed missing Screenshot icon, Added icons for SudoAskPass, Console

## Gershwin SystemPreferences ##
* The app was locking up cycling between prefpanes and crashing menu.  Replaced NSTimer with dispatch and proper draining for the app and all of the prefpanes currently installed by gershwin-build which greatly improved stability

## Gershwin on FreeBSD ##
* Update pin in gershwin-build to fix ISO build
* Added /Developer to build which contains the source code and build system for Gershwin

## Gershwin on Debian ##
* Added DirectoryServices to ISO
* Fixed service for LoginWindow
* Added /Developer to build which contains the source code and build system for Gershwin

## Gershwin on Arch ##
* Fixed ISO build due to out of date PGP keys
* Added DirectoryServices to ISO
* Fixed service for LoginWindow
* Added /Developer to build which contains the source code and build system for Gershwin
