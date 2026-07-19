# Changelog 2026-08

Covering the month leading up to the GNUstep Official Meeting on 2026-08-08

## Desktop & File Management (Workspace)

* **Extract** archive tool now supports all libarchive formats: tar.gz, tar.bz2, 7z, rar, iso, and more; it preserves file permissions and strips common root directories automatically
* **Dock** has been reworked: applications can now report their progress and badge count through a Dock Icon Protocol, with a Bring to Front context menu for running apps; the Dock auto-detects applications by process ID and no longer requires manual registration
* **About This Computer** panel shows the computer model and manufacturer
* Better X11 window matching by preferring process ID over name/class heuristics, and the desktop background window now sets the correct EWMH window type
* File operations use `sudo -A -E` for all WLAN and NetworkManager tasks
* Fixed screen artifacts during icon drag and Clean Up animation (dev branch)

## Window Manager

* **Fullscreen** mode is now supported (EWMH `_NET_WM_STATE_FULLSCREEN`)
* **Force Quit** improved: killing a hung window destroys only that window, with a second close attempt force-quitting the whole app; the dialog only appears if the window is still frontmost
* **XRandR** display hotplug: the Window Manager now detects screen changes (monitor plug/unplug) and repositions all windows and recalculates the work area automatically
* **Window stacking** is more reliable: auxiliary and transient windows stay above their parent, tooltips and dialogs appear above the Dock, and the Menu shadow renders behind all windows
* **Compositor** shadows no longer draw over the Dock panel, and tooltip windows skip decoration and restack correctly
* **Close menu item** added; improved logging and nil-window guards
* Compositor loads desktop wallpaper from Workspace preferences (dev branch)
* Compositor delays window painting 3 seconds until content is ready, preventing flash of empty frames (dev branch)
* Shadow paint order and clipping fixed in compositor (dev branch)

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
* Panes now include **compatibility checks**: incompatible panes show a disabled/greyed icon with an explanation alert on click (dev branch)
* Preference panes load lazily on click, deferring initialization to startup and deduplicating bundles (dev branch)
* PrefPane search field uses the themed **NSSearchField** with cancel button, cursor tracking, and Escape handling (dev branch)
* Tools searched via `$PATH` instead of hardcoded paths (dev branch)
* Load errors shown in an NSAlert with stderr capture (dev branch)
* `NSPreferencePaneCompatibility` protocol added (dev branch)

## Look and Feel (Eau Theme)

* Dialog windows have a maximum height before a scroll view appears for the message text, keeping dialogs compact
* The default button pulse slowed to a 3-second cycle for a more relaxed feel
* Modal alerts abort cleanly when the dialog window is force-closed externally
* Removed excessive debug logging; fixed submenu positioning, disabled text color, and a crash bug
* **StepTalk** scripting auto-detected at build time, enabling scripting support in all apps (dev branch)
* NSSearchField text vertically centred in the title rect (dev branch) 
* Themed **NSSearchField** with cancel button, cursor tracking, Escape handling, and transparent field editor (dev branch)
* Blue GNUmakefile document icon (dev branch)
* Menu items with only an icon (no title) now draw the image as the title (dev branch)
* Icon-as-title fix: swizzles `drawImageWithFrame:` instead of `imageWidth:` for correct rendering (dev branch)

<img width="420" height="260" alt="image" src="https://github.com/user-attachments/assets/e6e9289c-c2c2-49c8-8ff8-5f4c8cb0251d" />

## Build & Developer Tools

* **Build.app** now offers a **catalog-driven build experience**: browse a catalog of projects, clone them asynchronously with progress display, build with per-segment progress bars, and auto-resolve GNUstep dependencies before building
* **SystemEmulator** added to the catalog for testing system preferences
* **Build** loads app icons from cloned source repositories and supports catalog install and launch
* Build includes a **search/filter box** with themed NSSearchField and edge-to-edge table view (dev branch)
* **build-remote.sh** script added to gershwin-system for building and installing dev branches on a remote machine over SSH
* gershwin-developer now checks out **libs-steptalk**, adds libXrandr to OpenBSD dependencies, and unifies per-patch apply scripts into a single generic patch.sh
* Dropped the NextBSD-only patchelf workaround for libdispatch

## Menu

* Keyboard **media keys** (volume, brightness, microphone) now work via X11ShortcutManager and evdev
* Menu window type handling improved: the Menu uses a normal window type for proper stacking while individual menu panels restore the dock type for strut support on maximized windows
* Dock progress bar integration extended to system assistants
* Console, Player, and Menu search fields converted to themed NSSearchField (dev branch)

## Sound

* Sound framework builds on **OpenBSD** with OSS header guards; ALSA detection fixed on non-Linux platforms
* SoundExtra: fixed Volume Up/Down menu titles being overwritten by `refreshMenuItems` (dev branch)

## Networking

* NMBackend: fixed connected WLAN detection when the same SSID has multiple BSSIDs (dev branch)

## Keyboard & Input

* Keyboard layout persists across sessions on **FreeBSD** (dev branch)
* Fixed Raspberry Pi keyboard USB detection and efivar handling on FreeBSD (dev branch)
* KeyboardManager: fixed xkbcomp inline keymap syntax when keyboard variant is absent (dev branch)

## Login & System

* LoginWindow: fixed SIGCHLD signal handler crash; replaced fragile background loading with robust desktop wallpaper loader (dev branch)
* **CreateLiveMediaAssistant** runs GUI as user, uses `clm-helper` via sudo for privileged operations (dev branch)
* Fix build system for `gmake && sudo gmake install` (dev branch)

## Distribution & Live ISOs

* **Gershwin on Debian**: added `spice-vdagent` and `xserver-xorg-video-qxl` for better QEMU/SPICE integration, plus `qemu-guest-agent`
* **Gershwin on Devuan**: `qemu-guest-agent` added; fixed black screen on virtio-gpu (UTM/QEMU) when X starts; graphics and firmware drivers synced with gershwin-on-debian
* **Gershwin on NextBSD**: compressed image (mkuzip) builds ~3 minutes faster with 1 MiB clusters and zstd compression, saving ~171 MB

## Under the Hood

* All component repos now use lowercase `bootstrap.sh` and `checkout.sh` script names consistently
* gershwin-systempreferences fixes main queue drain busy-loop on eventfd on Linux
* Commit history and CI screenshot updates across distribution repos