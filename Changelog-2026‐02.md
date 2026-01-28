Covering the month leading up to the GNUstep Official Meeeting on 2026-02-14

<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/39d50bf7-9e4c-49e1-8b4b-58ea79079f86" />

# Snow Gershwin

> [!NOTE]
> "Snow Gershwin" - no new features, only bugfixing and infrastructure

0. [Produced](https://github.com/gershwin-desktop/gershwin-on-debian/releases/tag/continuous) a fresh gershwin-on-debian ISO to reproduce WindowManager issues
   * [Fixed](https://github.com/gershwin-desktop/gershwin-components/commit/fa3ebc4c7667232316da22662300dd364a5bf867) LoginWindow.app being in `/` rather than `/System/Library/CoreServices/Applications`. For Menu.app it works as intended
   * [Fixed](https://github.com/gershwin-desktop/gershwin-components/commit/fa3ebc4c7667232316da22662300dd364a5bf867) `plistupdate` man page being in `/share/man/man1/plustupdate.1` - needs to go where the other man pages go
2. Fix WindowManager non-compositing mode
   * [Removed](https://github.com/gershwin-desktop/gershwin-workspace/commit/5ecda357036dd0b2e2a141700331f65997154963) excessive animation in non-compositing mode and [documented](https://github.com/gershwin-desktop/gershwin-windowmanager/commit/1ab0923f81383c4b5bc1d3b8e325ee029792e5a8) a plan to introduce it in a better way --> pkdemon, would you like me to hand over WindowManager back to you?
   * __Fixed__ Menu.app not being used by Workspace --> Timing issue. Inserting `sleep 2` between starting Menu and Workspace solves it on my RPi 5. --> Radical solution after having wasted too much time on D-Bus: Removed DBBusKit in favor of a GNUstep native IPC mechanism for Eau to talk to Menu.app. https://github.com/gershwin-desktop/gershwin-components/blob/main/Menu/PROTOCOL.md
   * In order to do the above, I need a good way to access the logs from `LoginWindow.sh` and `Gershwin.sh` --> Turns out ever since the Linux console was changed to DRM they didn't bother to implement a scrollback buffer at all, and the answer is "use systemd to get the log". This will not work on non-systemd systems, so I came up with a [working solution](https://github.com/gershwin-desktop/gershwin-system/commit/ce0c69d46da30356f82156b0c846470afc5c5f5f) using FIFOs for Linux (need to decide if we want it for FreeBSD too). This allows us (and our agents) to read the log as things are happening in real time.
   * __Fixed__ bug in how Workspace calculates the locations for everything if there is no Menu.app, causing everything to be shifted down one menu height - added 25px space at top and bottom https://github.com/gershwin-desktop/gershwin-workspace/commit/6f8fdbd86d9a60a2629a8bf5d0bfa564b8dbdb36
   * __Fixed__: Even though Menu and Workspace come up fast, there was high CPU usage in both for ~15 seconds, during which the menu items from Workspace were not being shown.
   * Fix what is in pkgdemon's upcoming bug ticket
3. **Upstreamed or swizzled** core libs and **removed forks**
   * libs-back
   * libs-base (one potential CPU usage reduction for Workspace not yet upstreamed)
   * libs-gui
   * tools-make
5. Just use applications where we need to to (GSSpeechServier) --> pkgdemon (I don't know anything about it)
6. Work with with upstream to make CoreServices a reality --> pkgdemon
7. [Fixed](https://github.com/gershwin-desktop/gershwin-build/commit/e1475eb525ad539762e3c2f2c15691f9688781cc) build system to use gershwin-assets
8. https://github.com/gershwin-desktop/gershwin-documentation/blob/main/NETWORK.md --> pkgdemon (I don't know enough about this subject to have an opinion, I've never operated more than a handful, non-managed systems. But I hear that sysadmins like things like Windows Domains)
9. Clean out the Issues
10. Get gershwin-on-ghostbsd and/or gershwin-on-freebsd going --> pkgdemon please help on GhostBSD-build
11. Get WindowManager compositing mode to work properly --> okt?

---

## MCP server to drive Gershwin Desktop and applications via AI agents

https://github.com/gershwin-desktop/gershwin-components/blob/main/UIBridge/USAGE.md#vscode-integration

## "ItemFlow"

* OpenGL based view to browse through graphical items

## Markdown

* Wrote initial MarkdownTextConverter and example application. MarkdownTextConverter provides bidirectional conversion between Markdown text and NSAttributedString, following the same architecture pattern as GNUstep's RTF text converters. This allows Markdown documents to be seamlessly integrated into GNUstep applications with rich text rendering support.

## Image based "installation"

https://github.com/gershwin-desktop/gershwin-system?tab=readme-ov-file#image-based-installation

## Writing ISO and img files to disks (e.g., USB sticks)

<img width="350" height="200" alt="image" src="https://gist.github.com/user-attachments/assets/8225351f-abbd-4500-8a13-7da3527c4ea0" />

## WindowManager

* Properly switch focus between windows
* Use icons in Alt-Tab window (FIXME: non-GNUstep applications)
* Rounded corners as defined in the theme

## Sharing

* Can switch on and off ssh and vnc servers
* Announces services on the network with dns-sd

## Console

* Log viewer utility

## Eau theme

* Do not use DBusKit anymore to talk to Menu.app
* Play UI sounds (WIP)
* Do not show Enter icon while button is being pressed
* Follow HIG for more dialogs, handle default buttons and key presses in dialogs better (WIP)
* Moved to ARC

## Menu

* Native IPC for GNUstep applications to export their menus, no more D-Bus for native GNUstep applications (still supported for non-GNUstep applications)
* Bundles for right-hand side menus (e.g., clock etc.)

## Terminal

* Improve arrow key handling (e.g., can operate `alsamixer` now)