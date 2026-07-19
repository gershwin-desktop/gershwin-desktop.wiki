# Changelog 2026-08

Covering the month leading up to the GNUstep Official Meeting on 2026-08-08

## Desktop & File Management (Workspace)

* **Extract** archive tool now supports all libarchive formats: tar.gz, tar.bz2, 7z, rar, iso, and more; it preserves file permissions and strips common root directories automatically
* **Dock** has been reworked: applications can now report their progress and badge count through a Dock Icon Protocol, with a Bring to Front context menu for running apps; the Dock auto-detects applications by process ID and no longer requires manual registration
* **About This Computer** panel shows the computer model and manufacturer
* Better X11 window matching by preferring process ID over name/class heuristics, and the desktop background window now sets the correct EWMH window type
* File operations use `sudo -A -E` for all WLAN and NetworkManager tasks

## Window Manager

* **Fullscreen** mode is now supported (EWMH `_NET_WM_STATE_FULLSCREEN`)
* **Force Quit** improved: killing a hung window destroys only that window, with a second close attempt force-quitting the whole app; the dialog only appears if the window is still frontmost
* **XRandR** display hotplug: the Window Manager now detects screen changes (monitor plug/unplug) and repositions all windows and recalculates the work area automatically
* **Window stacking** is more reliable: auxiliary and transient windows stay above their parent, tooltips and dialogs appear above the Dock, and the Menu shadow renders behind all windows
* **Compositor** shadows no longer draw over the Dock panel, and tooltip windows skip decoration and restack correctly
* **Close menu item** added; improved logging and nil-window guards

## Terminal

* **Blinking cursor** now implemented, matching typical terminal behavior
* **Ctrl+C** fixed to send SIGINT instead of a carriage return
* Terminal warns before closing when a child process is still running
* URL click detection scans all visible rows, not just a fixed window
* Shift+Enter inserts a newline without executing the command

## Preferences

* **Energy** preference pane: new power management settings for preventing sleep, hard disk sleep, wake for network access, and power failure recovery
* **Display** preference pane uses XRandR C API directly instead of the xrandr command-line tool, making resolution switching faster and more reliable
* Preferences app quits when its window is closed; the window is slightly wider for better layout
* Preference pane timers stop polling when the pane is not visible

## Look and Feel (Eau Theme)

* Dialog windows have a maximum height before a scroll view appears for the message text, keeping dialogs compact
* The default button pulse slowed to a 3-second cycle for a more relaxed feel
* Modal alerts abort cleanly when the dialog window is force-closed externally
* Removed excessive debug logging; fixed submenu positioning, disabled text color, and a crash bug

## Build & Developer Tools

* **Build.app** now offers a **catalog-driven build experience**: browse a catalog of projects, clone them asynchronously with progress display, build with per-segment progress bars, and auto-resolve GNUstep dependencies before building
* **SystemEmulator** added to the catalog for testing system preferences
* **Build** loads app icons from cloned source repositories and supports catalog install and launch
* **build-remote.sh** script added to gershwin-system for building and installing dev branches on a remote machine over SSH
* gershwin-developer now checks out **libs-steptalk**, adds libXrandr to OpenBSD dependencies, and unifies per-patch apply scripts into a single generic patch.sh
* Dropped the NextBSD-only patchelf workaround for libdispatch

## Menu

* Keyboard **media keys** (volume, brightness, microphone) now work via X11ShortcutManager and evdev
* Menu window type handling improved: the Menu uses a normal window type for proper stacking while individual menu panels restore the dock type for strut support on maximized windows
* Dock progress bar integration extended to system assistants

## Sound

* Sound framework builds on **OpenBSD** with OSS header guards; ALSA detection fixed on non-Linux platforms

## Distribution & Live ISOs

* **Gershwin on Debian**: added `spice-vdagent` and `xserver-xorg-video-qxl` for better QEMU/SPICE integration, plus `qemu-guest-agent`
* **Gershwin on Devuan**: `qemu-guest-agent` added; fixed black screen on virtio-gpu (UTM/QEMU) when X starts; graphics and firmware drivers synced with gershwin-on-debian
* **Gershwin on NextBSD**: compressed image (mkuzip) builds ~3 minutes faster with 1 MiB clusters and zstd compression, saving ~171 MB

## Under the Hood

* All component repos now use lowercase `bootstrap.sh` and `checkout.sh` script names consistently
* gershwin-systempreferences fixes main queue drain busy-loop on eventfd on Linux
* Commit history and CI screenshot updates across distribution repos