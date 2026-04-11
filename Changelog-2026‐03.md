Covering the month leading up to the GNUstep Official Meeeting on 2026-04-11

![telegram-cloud-photo-size-1-5051212180023348173-y](https://github.com/user-attachments/assets/239bb53f-029c-45a6-8c08-e16776ac6d58)

## GNUstep bugs affecting Gershwin
* [Application Menus and NSPopUpButtons don't stay open anymore after releasing mouse button](https://github.com/gnustep/libs-gui/issues/336) - This and right click have been patched for now in Gershwin.
* [clang 22 libs-base configure step fails on Linux](https://github.com/gnustep/libs-base/issues/589) - This was patched in Gershwin to fix Arch Linux builds, RFM later fixed and patch was removed

## Gershwin Build is now Gershwin Developer ##
* Complete reorganization to follow the pattern of other DOMAINS as /Developer
* Now included in all ISOs to make development/bugfixing easier

## Gershwin Workspace
* Fixed thumbnail generation, enabled it by default, and made it automatic with FSWatcher
* Added vendor detection for X11 server to distinguish Xorg vs XLibre
* Fixed applying default wallpaper for new users

## Gershwin Eau Theme
* Merged new Window Decorations contributed by @okt based on design mockup by @probono

## Gershwin Window Manager
* Merged new Window Manager fixes contributed by @okt and @sheffler
* More fixes to compositing mode

## Gershwin Components ##
* Added ALSA backend support for testing and setting sound alerts
* Added support for critical group mapping (audio, video, render, input) for all Gershwin users created by dscli
* Convert Sound prefpane from manual timers to dispatch
* Modified SudoAskPass to use Gershwin DirectoryServices to only prompt for password when required, validate password, and fix password authentication
* Modified LoginWindow to cleanup forked processes such as GNUstep pasteboard server so sessions do not launch with zombies
* Fixed missing Screenshot icon, Added icons for SudoAskPass, Console
* Displays added support for saving settings and improvements for hot plug and multi monitor support
* Fixed model display for Sharing so hostname can be changed, now apply only enables when there are changes to make
* Various fixes to menu to make Command menu always appear, and more responsive when switching apps

## Gershwin System ##
* Ensured coverage of DirectoryServices, LoginWindow setup in SystemPrepare.sh for FreeBSD, Linux (sys v init + systemd)
* Added support to SystemPrepare.sh to show serial number for regular users in Linux, FreeBSD already worked

## Gershwin SystemPreferences ##
* The app was locking up cycling between prefpanes and crashing menu.  Replaced NSTimer with dispatch and proper draining for the app and all of the prefpanes currently installed by gershwin-build which greatly improved stability

## Assistants ##
* AssistantFramework helps creating wizard-style assistants that guide users through tasks such as installation, etc.
* InstallationAssistant allows users to install the system to disk
* CreateLiveMediaAssistant allows users to download and write Live images to removable disks
More assistants to come in the future

## Gershwin on FreeBSD ##
* Update pin in gershwin-build to fix ISO build

## Gershwin on Debian ##
* Added DirectoryServices to ISO
* Fixed service for LoginWindow

## Gershwin on Arch ##
* Fixed ISO build due to out of date PGP keys
* Added DirectoryServices to ISO
* Fixed service for LoginWindow

## Gershwin on Tiny Core Linux ##
Experimental port to Tiny Core Linux for x86_64 and aarch64 (Raspberry Pi) (work in progress)

<img src="https://github.com/user-attachments/assets/cb97793c-e9a9-455a-b7fb-346881bd64cf" />