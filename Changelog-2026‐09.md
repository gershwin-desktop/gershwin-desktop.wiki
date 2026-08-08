# Changelog 2026-09

Covering the month leading up to the GNUstep Official Meeting on 2026-09-12

## Upstream PR overview

| Patch | Upstream repo | PR | Status |
|---|---|---|---|
| `libs-av/metadata.patch` | gnustep/libs-av | [#1](https://github.com/gnustep/libs-av/pull/1) | Open |
| `libs-back/gpbs-incr-timeout.patch` | gnustep/libs-back | [#231](https://github.com/gnustep/libs-back/pull/231) | Open |
| `libs-back/inter-bold.patch` | gnustep/libs-back | - | [#174](https://github.com/gnustep/libs-back/pull/174) instead |
| `libs-back/net-wm-pid.patch` | gnustep/libs-back | [#159](https://github.com/gnustep/libs-back/pull/159) | Merged |
| `libs-back/screen-frame-not-workarea.patch` | gnustep/libs-back | [#217](https://github.com/gnustep/libs-back/pull/217) | Open |
| `libs-gui/dropdown-tracking.patch` | gnustep/libs-gui | [#818](https://github.com/gnustep/libs-gui/pull/818) | Merged |
| `libs-gui/gsuppressappicon-no-create.patch` | gnustep/libs-gui | - | Not submitted |
| `libs-gui/menu-transient.patch` | gnustep/libs-gui | - | Not submitted |
| `libs-gui/nsopenurl-no-alert.patch` | gnustep/libs-gui | - | Not submitted |
| `swift-corelibs-libdispatch/fix-timer-spin.patch` | apple/swift-corelibs-libdispatch | - | Not submitted |


## For discussion

* Making standalone .app bundles that run on any Linux distribution (and FreeBSD with the Linuxulator), and making similar AppImages - https://github.com/gnustep/tools-make/pull/70 and [make_standalone and make_appimage](https://github.com/gershwin-desktop/gershwin-components/tree/dev/make_appimage)
* We need a default theme to ship with those. The GNUstep theme should not be the GNUstep default theme since it is very different from what users expect today (e.g., scroll bars on the left side, strange `NSMiniWindow` windows in the bottom left, vertical menus, unfriendly colors, etc.), and gives the wrong first impression that GNUstep is stuck in the 80s
* Make `NSMiniWindow` opt-in rather than opt-out ([Patch](https://github.com/gershwin-desktop/gershwin-developer/blob/dev/Library/Patches/libs-gui/gsuppressappicon-no-create.patch))
* A git suitable text representation for `.gorm` files is needed. There used to be support for `.gmodel` files (plist files) but it was removed from Gorm: https://github.com/gnustep/apps-gorm/commit/3037cc008eeae86de1ba97e16b1f6873ad9b6baa. Could it be re-introduced and fixed?
* It would be nice if https://www.gnustep.org/resources/documentation/ had "edit me on GitHub" buttons. E.g., https://www.gnustep.org/resources/documentation/User/GNUstep/gnustep-faq/How-do-I-update-the-task-list_003f.html contains an outdated link...

## Desktop and File Management (Workspace)

* **Volume unmount** is now fully asynchronous - no more UI freeze when a network drive or disk takes time to unmount; conflict resolution and concurrent-unmount protection are built in
* **Dock** auto-detects applications by process ID and no longer requires manual registration; a new kernel-level process monitor (pidfd on Linux, kqueue on BSD) eliminates PID-reuse races and polling
* **Dock icon protocol** extended: GNUstep apps keep their running dot even after sudo re-exec; the Dock refreshes launched state every 2 seconds via X11 window visibility
* **About This Computer** has a "More Info..." button that opens SystemProfiler directly
* **Low disk space** monitor alerts you when the root partition falls below 3% free space, checking at startup and every 2 minutes
* **File extensions** can be hidden or shown via a preference, with live updates across all views
* **Open With** menu now works: right-click any file to see and launch associated applications
* **Audio file thumbnails**: embedded album art is extracted automatically for audio files via AVFoundation
* **Spatial mode** icon positioning rewritten: positions persist reliably, support .DS_Store metadata, and the layout policy handles edge cases correctly
* Screen artifacts during icon drag and Clean Up animation are fixed
* Keyboard shortcuts added: Cmd+Up/Cmd+Shift+Up for enclosing folder, Cmd+Shift+Down to open a folder, Spacebar for Get Info
* Moving an app to the Trash now offers to move its related application data (preferences, caches, logs) to the Trash as well
* **AppImage** applications can be launched straight from the Open With menu, and their icons now appear in List view too
* **DMG** disk images mount through apfs-fuse as a fallback when built-in support is not available

<img width="700" height="303" alt="image" src="https://github.com/user-attachments/assets/d7d5ab48-c075-451c-98a3-879398d6793c" />

* Directories show a short description as a tooltip in icon view and in a Description column in list view

<img width="1061" height="398" alt="image" src="https://github.com/user-attachments/assets/0f25c6ec-235b-4266-887a-c0f5f1a8fedf" />

* Descriptions now also cover **files** and symlinked paths, plus the whole /dev and /sys trees; opening the /dev folder no longer hangs the file manager
* **Archive Inspector**: inspect the contents of an archive without unpacking it, including the inner data of .deb packages
* **Metadata file interop**: user tags, colored labels and custom icons are read and written in a compatible format, and unknown records written by other tools are preserved
* Window geometry and icon positions are persisted in .DS_Store files that interoperate with other systems, with icon positions scoped to their folder
* The **Dock** keeps pinned apps on the shelf when they quit, deduplicates duplicate entries, and stops stuck or endlessly bouncing app icons
* **Go menu** jumps straight to Music, Pictures and Videos, and navigation commands stay available in every view
* **Show/Hide Sidebar** toggles the sidebar of browsing views with a menu checkmark
* **Run...** accepts a path that contains spaces, and typing in the dialog no longer wedges the app
* **Inspector** now offers a popup to switch between Info, Contents and Comments, with a preview of the file contents; DEB archives show their payload files
* All translations synced and deduplicated across all supported languages

## New Applications

* **Whisper** - speech-to-text transcription app using OpenAI's Whisper model: auto-downloads models at startup, supports ffmpeg and SoundBackend capture, custom vocabulary panel, Dock progress bar, and BSD compatibility
* **BuildMonitorExtra** - menu bar extra that displays the status of your GitHub Actions workflows: green checkmark on success, red X on failure, configurable owner/repo/token, async networking with NSAlert on rate limit
* **make_gorm** - command-line tool for compiling and decompiling Gorm interface files, enabling text-based editing of .gorm files in version control (did not work out as planned, will probably be removed; awaiting official solution from GNUstep)
* **SystemEmulator** - manage QEMU virtual machines from an assistant-style app, with the other desktop assistants given a proper menu bar too

## Preferences

* **Color** preference pane: enumerate displays via Xrandr, parse ICC profiles with lcms2, apply profiles via xcalib - all from a programmatic UI (WIP)
* **TimeZone** pane can now set the system time zone system-wide (via sudo); UTC checkbox added; changes notify ClockExtra via Distributed Objects (WIP)
* **Mouse** preference pane uses xinput for libinput pointer device configuration with numeric device IDs and broader device pattern detection
* **Sharing** pane reworked with tabbed services and AppearanceMetrics layout, no scrolling
* Preferences app has catch-all exception guards to prevent crashes from misbehaving panes, and load failures show a suppressed alert instead of crashing
* Pane compatibility checks and PATH-based tool detection applied across all panes

## Display Scaling

* A new **Scale Factor** slider in the Display preferences scales the entire desktop, from below 1.0 up to arbitrary values, with live updates
* The **menu bar** keeps its full-screen width and scales its height with the scale factor, and re-applies its position shortly after resolution changes
* The **Dock** re-tiles itself after resolution changes and scales its icons, and the **Desktop** scales its window, picture, grid, icons, and labels with the scale factor
* **Window Manager** reacts live to scale factor changes: windows are re-framed, titlebars re-rendered, and the titlebar height stays in sync with the scale factor, fixing a resize gap
* Window frame extents are published (via EWMH) so GNUstep apps place their content flush below the decorations instead of leaving a gap
* The **Eau theme** scales all window decoration metrics - radii, line widths, fonts, and orb insets - with the scale factor
* The X screen is resized for real after the resolution in System Preferences changes

## TextEdit

* **Undo and Redo** now work for plain text editing
* Menu separator items restored in all menus for better visual grouping

## Window Manager

* **UTILITY** windows now get window decorations and are excluded from the task bar and pager
* **Window Properties** dialog available from the snapping menu, showing X11 window attributes via XCB
* X11 PutImage uploads are now banded to the server's maximum request length, fixing rendering issues on some hardware
* Tooltip windows restack correctly above the Dock and are handled as undecorated windows
* Desktop window no longer accepts focus or raises on click, preventing accidental keyboard input to the desktop
* Menu.app shadow now renders at the bottom z-order behind all other windows
* Shadow painting clips to exclude the window area via XFixes regions for a cleaner look
* Close menu item added; a second close attempt force-quits the application
* Window placement now dodges the menu bar strut by using the work area, and the screen dimensions used for placement are read live after resolution changes
* **Window zoom animations**: opening a window fades it in and grows it out of the folder icon that launched it, and closing shrinks it right back onto that icon
* **Crash resilience**: windows are added to the X save-set, so if the window manager ever crashes and restarts, your windows come back instead of being destroyed
* Maximize and unmaximize are now exact reverses - no more windows jumping to the wrong size or position
* Fixed stray stacking so windows no longer unexpectedly sit on top of one another

## Look and Feel (Eau Theme)

* **NSAlert** dialogs no longer become modal when message text and informative text are both empty, and alert panels float above all windows at the screen saver window level
* Icon-only menu items now draw the image as the title, with the fix applied to the correct drawing method
* Buttons now always fit their translated titles - the width adjusts so no title is clipped
* An app's **Dock icon now mirrors its progress bar**, so you can see downloads or file copies update from the Dock
* Fixed the alert button pulse causing CPU and event storms while the dialog sits open
* Menu rendering avoids CPU bursts by caching available font families
* Text drawn in an unavailable system font falls back to the closest matching family with real glyphs

## Menu Bar

* **Battery menu extra** shows a battery-charged icon when AC is plugged in and battery is full; uses monochrome SVG icons converted to PNG at build time
* **Clock** width is now computed dynamically from the locale time format instead of a hardcoded reference; 12-hour formats with seconds are fully supported
* Menu extra icons are sized dynamically to the menu bar height and support icon-only mode for Brightness, Sound, WLAN, and Battery
* Width calculations fixed to match the actual NSMenuView layout, and Clock extra shows the date as a disabled menu item instead of a toggle
* Search panel stays open correctly when its window level is set to NSStatusWindowLevel, and the app menu is not cleared while the search panel is open
* Menu extra widths are computed per-item, preventing jitter when icons change
* New **CPU** and **RAM** menu extras show live system load with a stable fixed width; a menu preference lets you toggle extras on and off
* App menus stay in sync when switching apps, and menu actions are routed to the currently running app instance after it has been relaunched
* The global menu no longer clears or hangs while its window tracking races, and shortcuts stay registered after an app switch
* The menu bar placement is computed from the real screen geometry, not the window position, and the menu bar repositions correctly after resolution changes
* The **power button** is now watched directly via evdev, so the physical power key always works, and logging out ends the session reliably

## Sound and Networking

* Sound framework uses shared backend libraries, supporting ALSA and OSS on their respective platforms
* WLANExtra and SoundExtra share a common SoundBackend and NetworkBackend library, reducing code duplication
* Volume Up/Down titles no longer get overwritten by refreshMenuItems
* **NetworkBrowser** opens discovered services directly via NSTask with double-click or Cmd-O
* Captive portal detection extracted to shared code and hooked into WLANExtra
* WLANExtra uses shared backends (SoundBackend + NetworkBackend) with wlanauth helper for WLAN connections

## Login Window

* **Language and keyboard layout** dropdown menus let you choose your preferences before logging in
* **French and Spanish** localizations added; German translation improved ("Shut Down" -> "Ausschalten")
* Runtime language switching reads .strings files directly
* SIGPIPE is ignored to prevent broken-pipe error loops; passwordless accounts no longer show a password field; PAM nullok fix prevents accepting any password on passwordless accounts
* Keyboard layout detection runs at login, setting the UI language before NSApplication initializes
* The login screen starts Xorg on the boot console, handing off to the X session seamlessly from the boot splash on the same terminal
* The boot splash (plymouth) is now installed and configured consistently on Debian and Arch

## Keyboard and Input

* Keyboard layout detection added for **Raspberry Pi** on BSD systems
* efivarfs is mounted automatically if not already available
* Config-file staleness check uses a 1-hour safety margin; /etc/default/keyboard is parsed as fallback
* xkbcomp inline keymap syntax fixed when keyboard variant is absent

## OnDemand (Package Manager)

* **Direct file install** for .deb, .txz, .tbz, .tgz, .pkg.tar.* packages with dependency confirmation
* **Installer Log window** replaces the old Details panel, streaming stdout live
* **Progress parsers** for apt-get, pacman, and FreeBSD pkg with byte-level progress tracking
* App wrapping with make_services registration for document type support
* OnDemand installs into the Utilities folder, where make_services scans it for the document types it handles
* Lock detection with retry for all backends; custom About dialog via NSInfoPanel

## Console and Screenshot

* **Console**: a **User Logs** category added to the outline view, pointing to ~/Library/Logs
* **Screenshot**: **Copy Text** (OCR) via tesseract CLI - select a region and get text on your clipboard

## Build and Developer Tools

* **Catalog** expanded with Gorm (Interface Builder), ProjectCenter (IDE), McLaren Labs apps (MidiTalk, Synth80, MidiMon, MskFilterDemo, MskOrganDemo), SimpleAgenda, and Grr RSS Reader
* Library auto-detection: Build looks for Libraries/ and libs/ subdirectories in cloned repos and builds them before the app
* German localization added to Build.app
* Build attaches the menu bar on every launch path and quits cleanly after a build finishes

## FreeBSD Installer

* UEFI boot entries managed with efibootmgr: activate new entries, purge stale ones by GUID
* Boot environments are only offered when the system root is ZFS, verified at install time
* devd service stopped before partitioning to prevent conflicts
* Dangling symlinks pointing into excluded directories are resolved
* NextBSD detected and used for boot entry label and EFI directory naming

## Distribution and Live ISOs

* **Gershwin on Debian**: added libao, iw/wireless-tools, and openssh-server
* **XLibre** replaces Xorg on the Debian (now built on trixie), Devuan, and Arch Linux live ISOs; the Arch ISO is roughly 220 MB smaller thanks to UEFI booting via GRUB instead of systemd-boot
* Gershwin components now include commitcheck tool for scanning all repos for dirty files and unpushed commits
* FreeBSD package list adds nano and xdotool (the latter so Whisper can type into windows)
* **make_appimage** now takes a pre-built .app bundle as input, locates appimagetool on PATH, and handles app icons; no submodule is needed anymore
* **make_services** registers AppImage applications from their .desktop files and installs to /System/Library/Tools

## Testing

* UI automation scripts can now simulate pointing and clicking by driving the real component windows, and assert on what is shown (from window titles to checkmarks and table contents)
* The scripts run against every build: they open certain windows and check for the presence of the expected text on Linux, FreeBSD, and OpenBSD
* `make test` fails the build as soon as a UI test fails
* The Window Manager gained a test suite covering crash recovery

## Under the Hood

* All gershwin-on-* Live ISOs are built in one repository, https://github.com/gershwin-desktop/gershwin-desktop
* All component repos now consistently use lowercase bootstrap.sh and checkout.sh script names
* RANDR/Xrandr handling moved out of the compositing manager into a hybrid event handler
* Force C locale on all spawned tools across the codebase for consistent output parsing
* Multiple nil-window and null-pointer guards added across Window Manager, Preferences, and Eau Theme
* Menu D-Bus menu importer and parser fixes for autoenablesItems and item ID dispatch
* OpenBSD compatibility fixes for process monitoring and menu bar extras (library linking, kinfo_proc)
* Zorin support in the build scripts; make uninstall support added for NextBSD
* The libs-gui patch now only creates the app icon/miniwindow when explicitly requested (see For discussion)
* Bundle identifiers normalized to io.github.gershwin-desktop across apps and extras
* Utility modules (FileSystem, Themes and Volumes, Fonts) are no longer built into System Preferences
