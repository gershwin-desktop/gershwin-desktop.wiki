# Changelog 2026-09

Covering the month leading up to the GNUstep Official Meeting on 2026-09-12

## For discussion

* https://mediawiki.gnustep.org/index.php/Terminal.app - remove all "nongnu" links, they are leading nowhere

## Hobbies (outside of Gershwin Desktop)

Build.app contains third-party applications such as these:

<img width="420" height="260" alt="image" src="https://github.com/user-attachments/assets/e0f35bc8-84c4-42e0-82cf-36de5aea4d33" />

### The Lounge 

Native client for The Lounge IRC server (bouncer)

<img width="960" height="475" alt="image" src="https://github.com/user-attachments/assets/e40700a8-9d6c-4e6f-94f4-16981c4bb80a" />

### Build.app

* Fixed a hang that could occur when Build.app tried to verify installed headers
* Installed package headers are now detected correctly after installing new packages

## Processes.app

* New search box to filter the process list by name
* New **Close** menu item (Alt+W) to quit a selected process

## Sharing

* New **Cloud Sync** toggle in the Sharing preference pane, using an rclone RC daemon

## Workspace (File Management)

* New **View > Arrange Logically** command arranges icons in a meaningful order instead of randomly
* Window birth animation now works on the BSDs as well
* Viewer windows no longer drift or crash while opening and closing during the zoom animation
* AppImage icons load on a background thread, and Dock icon updates no longer crash the file manager
* A new metadata indexing framework powers file search and the menu bar's **Action Search** box
* **Git badges** now appear on folders, updating automatically as files change using efficient kqueue watchers
* A generic **extension system** lets plugins add context-menu items and badge overlays to Workspace
* Opening folders with many files is faster: directory contents load lazily as rows become visible
* Opening a folder containing a git repository no longer freezes Workspace

## Menu Bar

* New **Action Search** (Alt+Space) opens a search box in the menu bar: type to search applications, run commands, and jump to locations, with the first result highlighted so Return launches immediately; the panel closes automatically when you switch apps
* The application menu now shows icons for running applications and preference panes, and gains a **System Preferences** submenu that lists every preference pane
* Menu items and shortcuts stay registered after a menu-server restart, so app menus keep working
* The search field's X button now clears the text, and pressing Escape also clears it

## Look and Feel (Eau Theme)

* Cut/Copy/Paste/Select All shortcuts now work in every text view across all apps
* Dialog text uses the correct system font weights, and the default alert button uses the regular font instead of the bold headline font
* Menu item icons are rendered at a fixed size with correctly spaced titles
* Only one dropdown menu can be open at a time, fixing a crash when a stale panel was re-opened
* Dialog buttons are spaced a consistent 12px apart, matching the standard, across all apps and the theme
* Long-running progress bars now play the **Glass** chime at alert volume when they complete, and the ripple animation runs until the job truly finishes
* Very long alerts stay closable and never grow taller than roughly a third of the screen
* **Glass** no longer appears in the alert sounds list; it is reserved for progress bar completions
* Focus rings now appear only after pressing Tab, not when a window or dialog opens
* Focus rings sit outside widgets as an overlay so clicking a dialog edge closes it
* Adjacent toolbar buttons are drawn as a single unified bar with one divider
* Tab view items can now be individually disabled (dev branch)
* Sound volume is now applied correctly as gain on audio samples so volume controls work in all apps
* **D-Bus** integration now works with GIMP and Viking, so their menus and objects are accessible

## Window Manager

* The window manager no longer steals focus from the active window, and publishes which window is active for other applications to use
* Window birth and close animations are faster
* Hovering over a shaded window shows a translucent preview without triggering the activity spinner
* Windows positioned by an app in the bottom-left corner are ignored so the Window Manager can place them properly
* The compositor no longer freezes when a window is shaded (dev branch)
* Maximized windows no longer get incorrectly raised above other windows when a client requests focus

## CreateLiveMediaAssistant

* **Live Medium creation** streams image data out of a .zip on the fly instead of unpacking the whole archive first, and skips non-image entries for a much faster start
* Progress reporting is accurate for large images, and the assistant can download directly from a URL even when the size is unknown (it queries the server first), with progress mirrored to the Dock

## Terminal.app

* Terminal resizing is more reliable and no longer corrupts the display
* New Command-+/- shortcuts zoom the terminal text
* The activity spinner now reliably reflects terminal output activity

## Documentation

* A new **Help** application joins Applications > Utilities: it renders Markdown documents, man pages, and gsdoc framework documentation natively, and a filter field in the sidebar narrows topics as you type (dev branch)
* Man pages are grouped by what they document instead of by section number (dev branch)
* Framework documentation found on the system is indexed automatically, so references appear in Help out of the box (dev branch)
* Help installs on distributions that lack bzip2/lzma development files, and on OpenBSD (dev branch)

## Disk Utility

* Early work on **Disk Utility**: disk management with privilege prompting and live tool progress, restoring disks from image files with checksum-verified writes, and whole-disk verify; not yet enabled in builds (dev branch)

## Books

* **Books** is a new EPUB reader with click-to-flip pages, annotations, page numbers, search, and history
* Books supports Readium LCP DRM with passphrase prompt, CSS layouts, and OPDS catalog browsing (dev branch)

## Testing

* UI tests can also run in an isolated, nested desktop session you can watch live
* UI tests can inspect tab views and switch tabs headlessly (dev branch)

## Performance Profiler

* A new **Performance Profiler** app measures per-process CPU usage and helps identify runaway threads (dev branch)

## Under the Hood

* All component projects now install to the SYSTEM domain by default, keeping the LOCAL domain clean
* The integration of the main run loop with Apple libdispatch (swift-corelibs-libdispatch) is fixed on FreeBSD/NextBSD: a missing declaration previously truncated a 64-bit pipe handle, so main-queue blocks never ran and apps stalled
* A build script for dingusppc was added to the system project
* The last remaining uses of the libdispatch/GCD background threads were removed from the Workspace
* OpenBSD builds gained bzip2 and xz build dependencies (dev branch)
* Fixed a build failure on musl-based Linux distributions where the library config directory was not created before writing to it
* Corrected the Chromium binary path in the package manager
