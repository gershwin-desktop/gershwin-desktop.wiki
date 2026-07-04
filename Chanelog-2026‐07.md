# Changelog‑2026‑07

Covering the month leading up to the GNUstep Official Meeting on 2026-07-11

## Gershwin Components
* **SystemProfiler**: New application with hardware/software panels, EDID parsing, cross-platform Linux/BSD support
* **Stickies**: New application for desktop notes
* **Console, NetworkBrowser, Processes, RemoteDesktop, Screenshot**: Installed to Utilities directory
* **Player**: Internet radio improvements, volume persistence, debounced station switching, raw-socket icon downloads, ItemFlow for album art display, drag-and-drop playlist management, persist repeat/shuffle, link libdispatch for FreeBSD CI
* **Sound**: Stable ALSA device IDs using card names, fix default device persistence, apply alert volume, play confirmation on switch, highlight in-use device, fix libs-av ALSA playback, fix two bugs in device probing
* **Sharing**: Publish hostname address via mDNS so hostname.local resolves immediately, fix broken service status checks on FreeBSD/BSD, don't overwrite hostname field while typing, grey out uninstalled services
* **Screenshot**: Improve screenshot capture
* **ItemFlowView**: Fix interlaced RGB artifacts on JPEG icon textures
* **PackageManager**: New framework with OnDemand installer, Placeholders, live stderr capture, waiting detection, Details disclosure UI, auto-recover from interrupted dpkg, redesign Details disclosure layout
* **LoginWindow**: Conform buttons to AppearanceMetrics.h, skip dialog on authentication failure
* **NetworkBrowser**: Open selected service via direct NSTask launch with double-click and Cmd-O support
* **Applications submenu**: Add 'Open folder in Workspace' via D-Bus, add Firefox placeholder to Internet category
* **Swizzle NSMenuItem setSubmenu:** to preserve custom action/target
* **UIBridge**: Server-side modifier chords and arbitrary Unicode in keyboard input, install non-fatal X error handler, add x11_activate_window tool, inject synthetic input via XSendEvent, build X11 flags via pkg-config
* **OpenBSD**: Assistants framework embedded conditionally, Processes reads total memory without sysctlbyname, Sound skips OSSBackend
* CI: build against Gershwin stack via gershwin-developer

## Gershwin Workspace
* Optimize startup time: reduce kill-instance usleep from 500ms to 50ms, defer PrefController/Inspector GORM loading to next runloop, defer desktop icon population (913ms → 382ms)
* Fix zombie bounceTimer draining 8% idle CPU — stopBouncing only set isBouncing=NO but never invalidated the 30fps NSTimer
* Move mDNS browsing to background thread so it never blocks UI startup
* Add exception handling around mDNS browsing, prevent crash when Avahi/mDNSResponder is not running
* Fix Avahi assertion crash by protecting entire network thread with sigsetjmp/siglongjmp
* Exclude local machine (localhost, 127.0.0.1) from sidebar
* Add "and/or start the daemon needed for discovery" hint (e.g. avahi-daemon on Arch)
* Fix crash on startup due to +load triggering NSProcessInfo before main() — replace ObjC calls with C runtime equivalents
* Integrate Trash and Network with Spatial mode
* Remove dropdown for filesystem browsing in Spatial mode, set Atom on window instead
* Rounded square around selected icons, uniform spacing of icons in grid, fix Select All, esc to deselect, shortcuts for Browser/Spatial mode and for Open
* Only show existing directories in sidebar
* Improve drag and drop actions, improve metrics in Format Disk and ISO Write, improve Dock items behavior
* OpenBSD: fix swap16/32/64 macro clash with <sys/endian.h>, add OpenBSD build job
* CI: build against Gershwin stack via gershwin-developer (FreeBSD, Arch, Debian)

## Gershwin Eau Theme
* Make all buttons pill-shaped globally, restore pill shape for normal buttons while keeping popups/combos at radius 4
* Bump minimum button width to 100px for pill-shaped buttons
* Transparently morph GSAlertPanel into EauAlertPanel using object_setClass so NSRunAlertPanel() renders with Eau
* Auto-position dialog windows centered using golden ratio
* EauAlertPanel: Cmd-C copies all dialog text to clipboard
* Fix segfault in EauAlertPanel dealloc by marking panel as one-shot, fix crash after dismissal by keeping associated object alive
* Implement overflowing menu scrolling with new EauMenuScrollManager, scroll-wheel, edge autoscroll, ▲/▼ indicators
* NSBeep: respect alert volume setting from sound-defaults.plist
* Override keyForKeyEquivalent: to show Shift after Command with Mac Unicode symbols (⌃⌥⌘⇧)
* Place Shift symbol after Command symbol in menu keyboard shortcut display (Control→Option→Command→Shift)
* GSInfoPanel+Eau: centered layout, clickable URL/Website, app icon from theme, About title
* Defer terminate from eau_lastWindowClosed to the runloop
* Fix infinite recursion when setting a default button cell
* Fix NSSearchField infinite-recursion crash (SIGSEGV)
* Fix signed/unsigned comparison warnings in tab/segmented drawing
* Fix compiler warnings: move private method declarations to categories
* Remove no-op exception-masking @try/@catch in NSButtonCell+Eau.m
* Use standard NSDebugLog instead of bespoke EAULOG macro

## Gershwin Window Manager
* Fix XRender compositor tearing, stale pixels, and screen freeze
* Fill full rootBuffer with background colour instead of clipping to damage
* Reset shadowWidth/Height when shadow picture is freed
* Remove NameWindowPixmap — causes flicker via ambiguous XID alias
* Preserve window aspect ratio during animations and sync geometry after completion
* Unify animation durations at 0.8s, slow down minimize/restore animations by 5x (0.42s → 2.1s)
* Fix choppy minimize animation by deferring unmap until compositor finishes
* Stack menu/popup/dropdown windows above Dock at map time, ensure they float above regular windows
* Only skip drop shadow for Dock windows with _NET_WM_NAME = "Dock"
* Place dialogs centered (golden ratio), other windows at 22,44 offset
* Order windows in window switcher by most recently used (MRU)
* Improve window switcher
* Detect active window solely by which one receives keyboard input
* Spatial path dropdown in title bar when _GW_SPATIAL_PATH atom is set on the window
* Improve corner rounding, window positioning when mapping, handling escape key
* Remove artefact at top-left of windows without close button
* Use X11 icon rather than Xorg icon, add resize icon
* Ensure [super finishLaunching] is called for timers to run
* CI: build against Gershwin stack via gershwin-developer

## Gershwin Developer
* Add SystemProfiler
* Major OpenBSD port — DSBuddyAllocator/DSStoreCodecs swap patches, X11 paths, sed portability, libexecinfo, openpam, gzip packaging
* Add granular per-repo build targets (make corelibs, make workspace, make terminal, etc.) with SKIP_REPOS support
* Drop pkgwrap from component build
* Add gershwin-components/Player with gnustep/libs-av
* Install NetworkBrowser
* Add libarchive(-dev) for Workspace
* Add metadata patch from gnustep/libs-av PR
* Documentation: OpenBSD support, build targets, SKIP_REPOS

## Gershwin Terminal
* Quote dropped file paths and convert file:// URIs to Unix paths
* Make http(s):// links underlined, clickable, and multiline-aware — blue with underline, open via NSTask, pointing hand cursor
* Add right-click context menu to TerminalView (Copy, Paste, Paste Selection, Select All, Clear Buffer)
* Add auto-scroll during mouse text selection with proportional scroll speed
* Fix REP (repeat character) escape sequence and cursor visibility — implements ECMA-48 REP, fixes alsamixer display, implements DECSET/DECRST 25 cursor visibility toggling
* Replace custom InfoPanel with system GSInfoPanel using TerminalInfo.plist
* Link -liconv on OpenBSD
* CI: add OpenBSD build job, build against Gershwin stack via gershwin-developer

## Gershwin System
* Add *.old entries for Devuan
* Hide /private (for NextBSD)

## Gershwin System Preferences
* CI: build against Gershwin stack via gershwin-developer

## Gershwin TextEdit
* CI: build against Gershwin stack via gershwin-developer

## Gershwin on Arch
* Enable avahi-daemon and openssh-server with empty password support
* Configure sshd_config

## Gershwin on Debian
* Add openssh-server and sshd_config
* Allow empty password for sshd

## Gershwin on FreeBSD
* Add /etc/ssh/sshd_config
* Allow empty password for sshd

## Gershwin on Devuan
* Enable avahi-daemon and openssh-server
* Disable PC speaker beeps
* Set up passwordless sshd and lastLoggedInUser