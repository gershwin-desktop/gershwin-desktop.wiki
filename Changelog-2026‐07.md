Covering the month leading up to the GNUstep Official Meeting on 2026-07-11

## New Applications
* **SystemProfiler** - see hardware and software info about your computer
* **Stickies** - post notes on your desktop
* **Player** - new media player using __libs-av__ with internet radio catalog, album art view, and playlist management; volume and playback settings remembered across sessions

## Desktop & File Management (Workspace)
* Workspace starts up more than twice as fast and no longer drains CPU when idle
* Network browsing (mDNS) no longer slows down startup or crashes if the discovery service isn't running
* Under "Network" in the sidebar, your own computer is no longer shown
* Spatial mode: better icon grid layout, rounded selection squares, working Select All and escape to deselect
* Trash and network volumes now work properly in Spatial mode
* Only existing directories are listed in the sidebar
* Improved drag-and-drop behavior
* Branch `metadata` implements Spatial persistence of items in an interoperable way for Finder compatibility

## Look and Feel (Eau Theme)
* Buttons are now pill-shaped throughout the desktop, with a consistent minimum width
* Dialog windows open centered on screen using the golden ratio
* Alert dialogs look better and you can press Cmd-C to copy all text to clipboard
* Long menus finally scroll when they don't fit the screen, with scroll indicators
* Keyboard shortcut symbols in menus use proper Unicode (⌃⌥⌘⇧) with Shift after Command
* The system beep respects your alert volume setting
* About panels show a centered layout with clickable website links and app icons from the theme

## Windows (Window Manager)
* No more screen tearing or frozen pixels in compositor mode
* Window minimize/restore animations are noticeably smoother
* Menus, popups, and dropdowns always appear above the Dock
* Dialog windows are centered (golden ratio); other windows open at a pleasant offset
* The window switcher (Alt-Tab) shows windows ordered by most recently used
* Windows preserve their aspect ratio during animations
* Active window detection is more reliable

## Terminal
* Web addresses (http/https) in terminal output are now underlined, blue, and clickable
* Right-click a terminal for a context menu with Copy, Paste, and other options
* Text selection auto-scrolls when you drag past the visible area
* Better cursor handling — programs like alsamixer display correctly

## Sharing & Networking
* Your computer is now announced on the network immediately via mDNS, so `hostname.local` works right away
* More reliable service status checks on FreeBSD and other BSDs
* The Sharing preference pane no longer overwrites the hostname field while you are typing

## Sound
* Audio devices have stable IDs, so your default device choice is remembered
* Alert volume is now applied properly and confirmed with a sound
* The currently active device is highlighted
* Sound playback via ALSA works more reliably

## Login & System
* Cleaner login window after a failed authentication attempt
* PC speaker beeps are disabled on Devuan

## Under the Hood
* Gershwin now builds and runs on OpenBSD
* All component repos now build against a pinned Gershwin stack via gershwin-developer, ensuring consistent builds on FreeBSD, Arch Linux, Debian, and OpenBSD
