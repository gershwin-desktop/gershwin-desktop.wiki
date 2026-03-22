Covering the month leading up to the GNUstep Official Meeeting on 2026-04-11

## Gershwin Build ##
* Added rpcbind pkg for devuan required by DirectoryServices
* Fix libdispatch patch
* Arch now build broken, and broken upstream as well https://github.com/gnustep/libs-base/issues/589

## Gershwin Components ##
* Added ALSA backend support for testing and setting sound alerts
* Added support for critical group mapping (audio, video, render, input) for all Gershwin users created by dscli
* Convert Sound prefpane from manual timers to dispatch

## Gershwin on FreeBSD ##
* Update pin in gershwin-build to fix ISO build