https://mediawiki.gnustep.org/index.php/Monthly_Meetings

## Questions for next GNUstep Official Meeting

* Introduce Applications/Utilities?
* If e.g., Workspace doesn't find `org.gnustep.Workspace.plist` in `$HOME`, should it then also look for it in `/Local/Library/Preferences` and in `/System/Library/Preferences/` in that order? Is there a system-wide mechanism for this?
* Should we have been using https://github.com/gnustep/libs-renaissance for everything?
* We want some more automated positioning of items but we don't want gorm/nib since we need AI to be able to read and write the UI files
* How can a prefPane prevent itself from being shown as an icon? https://github.com/gershwin-desktop/gershwin-components/issues/1
* Is there interest to review/standardize https://github.com/gershwin-desktop/gershwin-components/blob/main/Menu/PROTOCOL.md?
* Can the commit mentioned in https://github.com/gnustep/libs-gui/issues/336 be reverted? It causes NSMacintoshInterfaceStyle menus to misbehave (especially bad for touchpad users)

## Joining the meeting from Gershwin

Here is one combination that is known to work on Devuan on Raspberry Pi 5:

Jitsi on Chrome with pure ALSA. Works but is a UX nightmare.

* Apple iPods USB3
* Set mic volume to max using alsamixer
* Not sure whether all other audio setting in the system matter
* Open Jitsi, enable mix access in Chrome via the taskbar icon - you must get one of the many microphones shown there go have a visible signal
* Click on the small arrow next to the microphone icon in Jitsi, there you have to select the correct device AGAIN (not sure the other selections even matter). In my case to working one was so far at the top of the list that I had to set browser zoom to 60% in order to see it. This is easily missed, cost me an hour.
* Then it should work
* Camera is straightforward
* To hear any sound, I strangely have to select one of the two HDMI devices that are shown to me. Sound out over HDMI does not work at all - but when I do this, I hear sound over my USB Bose Companion...! Bug is NOT in Gershwin itself, must be somewhere else.
* Screensharing is straightforward