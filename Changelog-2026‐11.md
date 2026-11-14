# Changelog 2026-11

Covering the month leading up to the GNUstep Official Meeting on 2026-11-14

## Multiple Monitors and HiDPI

* **Display** preferences set a different scale for each monitor, with a recommended scale taken from each monitor's physical size; windows, title bars, text and the pointer follow the monitor they are on (dev branch)
* Arrange, enable, resize and **mirror** monitors in the Display pane; the arrangement is remembered per set of monitors and applied again at login and whenever a monitor is plugged or unplugged, and windows are rescued from a monitor that went away (dev branch)
* The menu bar, the desktop icons and the **Dock** live on the main monitor and move with it when another monitor becomes the main one; inner monitors keep their strip of the menu bar free and the menu bar no longer lands a pixel too high (dev branch)
* **Title bars** are drawn at the scale of the monitor their window is on and switch where the window itself switches; maximize and full screen fill the window's own monitor; the **Alt-Tab** switcher stays on the main screen (dev branch)
* The **mouse pointer** takes the size of the monitor it is on (dev branch)
* The desktop picture is sharp on every monitor at any scale, covers all monitors, and shrinks again when a monitor is unplugged; list view rows and **Terminal** text rows stay sharp at every scale (dev branch)
* **LoginWindow** and new users start at the scale their panel needs, a recommended system scale is refreshed on every start without ever touching your own choice, and the system scale follows a new main monitor when scales are mixed (dev branch)
* Fixed windows that switched scale in a loop when the pointer sat on a screen edge, and windows that got stale sizes after a monitor change (dev branch)

## Workspace (File Management)

* Every way of opening an item plays the **open animation**: double-click, Cmd-Down, desktop icons, Dock stacks, Look Inside, Open With and dropping a file on an application; it zooms from the right place on a second monitor (dev branch)
* **Copies to USB sticks and network shares finish only when the data is really on the device**, with honest progress, and moves delete the source only after that, so pulling the stick no longer loses files (dev branch)
* Eject works from folder windows, and pulling a volume out raises one alert instead of many, none for ejects you announced; copying a folder no longer opens up the links inside it (dev branch)
* Browsing windows get a **customizable toolbar** with Back and Forward, view mode, Look Inside, an Action menu and a search field that searches everything below the shown folder; Customize Toolbar offers the default set and more (dev branch)
* Back and Forward return to visited folders, sidebar clicks become steps of the history, and the buttons redraw when they change state (dev branch)
* **List view** shows compact rows and expands folders inline; **column view** has its own View Options (text size, icons, preview column) and the same column width everywhere; icons keep their place while a window is resized; dates, sizes and names sort and read the way you expect in every language (dev branch)
* **View Options** can set the background picture by dropping it on the well, and the panel stays the same size from restart to restart (dev branch)
* **Undo** and **Redo** for file operations in the Edit menu; Duplicate works again; Make Alias no longer deletes the original when the alias is made in its own folder; renaming in place and selecting behave consistently in all views, and Shift-arrows no longer open items (dev branch)
* **Look Inside** (Space) previews all selected items, can be resized, remembers its size, steps through items with the arrow keys, goes full screen with Option-Space and shows a poster frame and Play button for videos (dev branch)
* **Smart folders** open in a window that lists what they find, **Find** can search by label color and tag and save a search as a smart folder, and opening one again re-runs the search (dev branch)
* Labels, comments, tags, custom icons and file types now **travel with your files** to FAT and exFAT sticks, NTFS volumes, SMB shares and archives, and are understood by other desktop systems; aliases and Internet location files made elsewhere open here; document packages show as single items (dev branch)
* **Folder views** open in the kind of window they were saved with, remember their place across restarts and monitors, and cope with folders whose view settings cannot be written (dev branch)
* The **Dock** has three styles, Classic, Modern and a glass shelf in 3D with reflections that follow magnification; Preferences can put it back at the bottom, and its names show as larger labels with an arrow (dev branch)
* The Dock shows **minimized windows live** in their own tile, items grow into it instead of popping in, it is filled at once when Workspace starts, and it no longer flickers when the pointer enters or leaves (dev branch)
* Dock fixes: running applications are found after a Workspace restart, including Chromium based browsers; one application's window is no longer mistaken for a docked one by its title; link arrows sit on the artwork; Workspace and Trash have tooltips; its menus follow the language; clicking a running application without windows brings it to the front (dev branch)
* The **low disk space** warning no longer blocks the desktop and keeps the theme's alert layout; Network no longer lists SMB hosts that are long gone; Qt programs started from the desktop come up at the right scale (dev branch)
* Workspace on a second display no longer kills the one already running; changes to desktop picture, Dock position and style made elsewhere apply at once (dev branch)
* Programs you launch can again be stopped by the system when memory runs out, and icon caches no longer pile up thousands of hidden windows (dev branch)
* Fixed crashes when opening a document package no application handles and when a metadata label was asked for at launch; folder windows open faster on folders full of source checkouts (dev branch)

## Window Manager

* **Title bar buttons** act when released, borders scale with the monitor and the **grow box** stays on the corner when applications resize themselves (dev branch)
* Window frame **corners** are drawn correctly at the bottom, and a window that an application sized to the whole work area keeps its size and place (dev branch)
* The window manager follows **theme changes** while running (dev branch)
* Utility panels know their real title bar height before they appear; tooltips and popup menus of a palette show in front of the palette; clicking the menu bar no longer makes the frontmost application hide its palettes (dev branch)
* Windows that raise themselves come to the front, fixed-size windows can resize themselves and be centered, and snapping is no longer offered for windows that cannot be resized (dev branch)
* When no compositor runs, windows get a thin outline and the snap preview is an outline instead of a black area (dev branch)
* Minimized windows show live miniatures in the Dock, fading out with it on Alt-Tab (dev branch)
* **Idle load on the X server is much lower** because fewer windows are repainted, and window content no longer jitters during live resize (dev branch)
* Starting a window manager on another display leaves the running one alone; double-clicking WindowManager asks before replacing a running one (dev branch)
* A flipped window keeps its terminal when the application in front quits (dev branch)
* Fixed a crash of the **Alt-Tab** switcher, a shadow glitch for unknown window sizes, and the window manager stopping after a damaged X packet (dev branch)

## Look and Feel (Eau Theme)

* Toolbars continue the window title bar and use the window background color; buttons brighten slightly under the pointer; alert buttons all use the regular font (dev branch)
* Disabled segments look disabled, alternating table rows are visible and table selections turn gray when the window is not active (dev branch)
* Fixed crashes when editing a table cell in place, when drawing a button cell in tools, when resizing a view outside any window and on Shift-Tab in a text field, which now moves on to the next control; menu actions of applications that fill their submenus lazily are no longer dropped (dev branch)

## New Themes (not in Gershwin yet; WIP)

* **George** finishes the Platinum look of its controls, draws a ring around the default button, squares up focus and frames, and scales title bars with a pressed state for their widgets and a grow box (dev branch)
* **Kaleidoscope** keeps the Dock clear of its desktop (dev branch)

## Menu Bar

* **Force Quit** can now end runaway processes that have no window or are not applications the menu bar knows, and lists the names centered (dev branch)
* Global menus: applications without any window now show their menu and keys, VS Code menu items work at the first click, the Emacs menu stays in step with its buffer, and Qt and GTK applications no longer show a blank window while their menu loads (dev branch)
* Menu clears the menu of a window that is really gone and keeps running on its own display when another one starts elsewhere (dev branch)

## System Preferences

* **Display** is rebuilt around monitors, see Multiple Monitors and HiDPI (dev branch)
* New **Desktop Background** pane sets wallpaper and color, and a new **Dock** pane chooses where the Dock lives (dev branch)
* **Network** dialogs follow the interface guidelines; **Sound** keeps working after a USB speaker is power-cycled and can share a device with programs that expect a JACK server (dev branch)
* **Sharing** shows FreeBSD services as running even when rc.conf does not enable them, adds X11 forwarding over SSH and starts Gershwin sessions for Remote Desktop logins (dev branch)
* **Users** refuses to create a user that already exists, directory users can use printers and webcams, and VirtualBox runs without root (dev branch)
* Startup Disk is hidden on systems that did not start via UEFI (dev branch)

## Applications

* **DiskUtility** keeps your choices when disks refresh, offers FAT32 and FAT16 when erasing, mounts and ejects on Linux, wakes ejected disks and shows the partition scheme in Info (dev branch)
* **Software Update** installs what updated components need, builds with a plain gmake again, copes with GitHub's rate limit and, on NextBSD, also updates the system's own packages without failing on an unreachable mirror (dev branch)
* **NetworkBrowser** shows UDP services too and the details of services with empty text records, and shows every address of a service (dev branch)
* **Console** reads syslog lines whose day has a single digit (dev branch)
* New network **MIDI**: a daemon shares MIDI ports over the network and joins other network MIDI systems, a pane sets up sessions named after your computer and says why network MIDI is unavailable (dev branch)
* **Player** has one playback state for files, radio and podcasts, shows why a file cannot be played, and no longer loses a Pause or seek made while an item is still opening (dev branch)
* **Screenshot** can record short screen sequences; **Whisper** no longer starts and stops recording on its own (dev branch)
* **Books**: copying a paragraph out of a book works, and the bookshelf stays still while resizing (dev branch)
* **Terminal** shows the full window size in its preferences and closes the terminal on the back of a flipped window like a normal window (dev branch)
* New **Xephyr** launcher starts a nested X display from a window; **Build.app** offers Colloquy; wrapped applications whose window class differs from their name are found (dev branch)
* **InstallationAssistant** installs NextBSD and lists its disks; **LoginWindow** detects Chinese, Japanese and Korean keyboards, downloads the matching font and takes over the boot splash without a flash (dev branch)

## Session and System

* The desktop is **kept alive when memory runs out**: only the desktop core escapes the OOM killer (dev branch)
* **Programs run from removable and automounted disks** (dev branch)
* A Gershwin session can run on the display it was started on; GTK 3 windows with header bars get the Gershwin title bar; VS Code, VSCodium and Code - OSS use the global menu bar (dev branch)
* GTK and Qt integration is no longer imposed on the whole session, and the network MIDI daemon is started with every session (dev branch)

## GNUstep Fixes

* Each screen gets its own **scale factor** when screens differ, windows stop switching factors in a loop and the pointer is tested against the right frame (dev branch)
* A theme can draw a **default button ring** outside the button (dev branch)
* Toolbars: an icon-only item with a view gets its size from the view, and the customization palette offers the default set to drag back (dev branch)
* Tables: single-line text is centered vertically in rows and the alternating row colors continue below the last row; text fields honor truncating line breaks (dev branch)
* Fonts refresh live when fontconfig changes; the whole tooltip text shows at scale factors above 1 (dev branch)
* One application that stops reading its notifications no longer makes every other application of the session wait, and a change to defaults can no longer deadlock (dev branch)
* Applications no longer abort when the avahi daemon cannot be reached; resolved addresses of network services show on Linux and NextBSD (dev branch)
* Copying a link no longer changes where it points (dev branch)

## Installation

* The Linux and FreeBSD Live ISOs are now also published from dev runs; the FreeBSD ISO stays below the 2 GiB upload limit, and builds fail instead of silently dropping a base package
* Debian and Devuan images ship bsdtar so LoginWindow can unpack the CJK font; sudo keeps working after renaming the host on the Live ISOs
* **NextBSD** gets a gray boot splash, its own package tools and ABI, a quiet boot and the ALSA sequencer, which FreeBSD gets too

## Under the Hood

* Live images no longer carry ImageMagick or librsvg: SVG icons are rendered by the new bundled svgconvert tool (dev branch)
* The network MIDI daemon and its backend live in their own library with unit and interoperability tests; the multi-monitor code is tested in CI on a dummy display and the unit suites of Workspace run in CI (dev branch)
* Build checks only look at what the makefiles list; Windows builds move to MSYS2 UCRT64; the Live images use shallow clones and skip the unused squashfs (dev branch)
* The shared X atoms and Menu connection names move to the io.github.gershwin-desktop namespace (dev branch)
* The README, AGENTS notes and interoperability plans are brought up to date (dev branch)
