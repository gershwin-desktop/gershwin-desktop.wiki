Covering the month leading up to the GNUstep Official Meeting on 2026-07-11

## Sound
* On Linux with ALSA, now uses __dmix__ which allows multiple output streams to be played at the same time; this seems to fix Jitsi
* Sound playback via ALSA works more reliably

## New Preferences panels

* Energy
* Mouse/Touchpad
* Bluetooth (WIP)

## New Applications
* **SystemProfiler** - see hardware and software info about your computer
* **Stickies** - post notes on your desktop
* **Player** - new media player using __libs-av__ with internet radio catalog, album art view, and playlist management; volume and playback settings remembered across sessions


<img width="598" height="712" alt="image" src="https://github.com/user-attachments/assets/e676bef5-0479-4921-ae8e-5776d97c7705" />


* **Build** - GUI and command-line developer tool for building GNUstep projects from source; opens GNUmakefiles with a native file dialog, runs autoreconf and configure automatically when needed, then builds and installs with progress display and live log output; accepts custom make arguments and falls back to headless console mode when no display is available, making it suitable for both interactive development and automated build scripts - Test e.g., with [this](https://github.com/gcasa/Breakout), [this](https://github.com/gcasa/Billiards)

## Terminal

It starts to behave... properly

* TUI applications like `alsamixer`, `opencode` work reliably 
* Web addresses (http/https) in terminal output are now underlined, blue, and clickable
* Right-click a terminal for a context menu with Copy, Paste, and other options
* Text selection auto-scrolls when you drag past the visible area
* Better cursor handling — programs like alsamixer display correctly
* Bracketed paste mode: pasting multiline text into bash and readline apps handles newlines properly
* Shift-Enter to enter a newline without command execution

## Desktop & File Management (Workspace)
* Fixed columns view bug
* File extensions hidden by default for a cleaner look
* Initial performance optimizations
* Network browsing (mDNS) no longer slows down startup or crashes if the discovery service isn't running
* Under "Network" in the sidebar, your own computer is no longer shown
* Spatial mode: better icon grid layout, rounded selection squares, working Select All and escape to deselect
* Trash and network volumes now work properly in Spatial mode
* Only existing directories are listed in the sidebar
* implements **Spatial persistence** of items in an interoperable way for Finder compatibility (WIP)
* File extensions can be hidden or shown via a preference (hidden by default), with live updates across all views
* Improved drag-and-drop behavior (WIP)
* View menu shows checkmarks for the current view mode (Icons/List/Columns) and navigation mode (Browsing/Spatial)
* Keyboard shortcuts: Cmd+Up/Cmd+Shift+Up to open the enclosing folder, Cmd+Shift+Down to open a folder, Spacebar for Get Info
* Arrow keys auto-select the first item when nothing is selected; desktop arrow navigation behaves correctly
* Thumbnails are generated automatically when enabled in preferences
* Type-to-select is now case-insensitive
* "Open as Folder" in the context menu for app bundles
* Browser column count stays consistent when resizing the window
* Fixed a rare crash in icon layout animation
* "Log Out" renamed from "Logout" in menus and dialogs
* Disk format and ISO write dialogs use standard alert-style confirmation

## WindowManager
* Shows navigation dropdown on Spatial windows (WIP)
* Asks to force quit unresponsive applications

## Look and Feel (Eau Theme)
* Buttons are now pill-shaped throughout the desktop, with a consistent minimum width
* Dialog windows open centered on screen using the golden ratio
* Alert dialogs look better and you can press Cmd-C to copy all text to clipboard
* Long menus finally scroll when they don't fit the screen, with scroll indicators
* Keyboard shortcut symbols in menus use proper Unicode (⌃⌥⌘⇧) with Shift after Command
* The system beep respects your alert volume setting
* About panels show a centered layout with clickable website links and app icons from the theme
* Full keyboard navigation for menus (arrow keys, Enter, Escape) and dialogs (arrow keys cycle between buttons)
* Disabled menu items shown in lighter grey
* Submenu positioning fixed when overflowing past the screen edge
* Fixed a bug that caused high CPU usage when idle

## Windows (Window Manager)
* No more screen tearing or frozen pixels in compositor mode
* Window minimize/restore animations are noticeably smoother
* Menus, popups, and dropdowns always appear above the Dock
* Dialog windows are centered (golden ratio); other windows open at a pleasant offset
* The window switcher (Alt-Tab) shows windows ordered by most recently used
* Windows preserve their aspect ratio during animations
* Active window detection is more reliable

## Sharing & Networking
* Your computer is now announced on the network immediately via mDNS, so `hostname.local` works right away
* More reliable service status checks on FreeBSD and other BSDs
* The Sharing preference pane no longer overwrites the hostname field while you are typing

## Login & System
* Apple EFI variable for keyboard language is honored
* Keyboard layout detection added for Raspberry Pi
* Cleaner login window after a failed authentication attempt
* SHELL defaults to bash when currently set to sh or unset
* Automounter improvements and better Devuan support

## Under the Hood
* Experimental gershwin-on-nextbsd Live ISO is now available
* Gershwin now builds and runs on OpenBSD
* All component repos now build against a pinned Gershwin stack via gershwin-developer, ensuring consistent builds on FreeBSD, Arch Linux, Debian, and OpenBSD
* NextBSD build fixes: non-Mach libdispatch, mDNS zeroconf support, and BlocksRuntime linkage