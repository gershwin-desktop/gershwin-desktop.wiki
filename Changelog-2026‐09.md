# Changelog 2026-09

Covering the month leading up to the GNUstep Official Meeting on 2026-09-12

## For discussion

* https://mediawiki.gnustep.org/index.php/Terminal.app - remove all "nongnu" links, they are leading nowhere
* https://github.com/gnustep/libs-gui/issues/914 apply gain when playing sounds (we use this in Player.app)

## TODO

Check nsdocktile badgeLabel gnustep

## Hobbies (outside of Gershwin Desktop)

Build.app contains third-party applications such as these:

<img width="420" height="260" alt="image" src="https://github.com/user-attachments/assets/e0f35bc8-84c4-42e0-82cf-36de5aea4d33" />

### The Lounge 

Native client for The Lounge IRC server (bouncer)

<img width="960" height="475" alt="image" src="https://github.com/user-attachments/assets/e40700a8-9d6c-4e6f-94f4-16981c4bb80a" />

## Workspace (File Management)

* New **View > Arrange Logically** command arranges icons in a meaningful order instead of randomly
* Window birth animation now works on the BSDs as well
* Viewer windows no longer drift or crash while opening and closing during the zoom animation
* AppImage icons load on a background thread, and Dock icon updates no longer crash the file manager
* A new metadata indexing framework powers file search and the menu bar's **Action Search** box

## Menu Bar

* New **Action Search** (Alt+Space) opens a search box in the menu bar: type to search applications, run commands, and jump to locations, with the first result highlighted so Return launches immediately; the panel closes automatically when you switch apps
* The application menu now shows icons for running applications and preference panes, and gains a **System Preferences** submenu that lists every preference pane
* Menu items and shortcuts stay registered after a menu-server restart, so app menus keep working

## Look and Feel (Eau Theme)

* Cut/Copy/Paste/Select All shortcuts now work in every text view across all apps
* Dialog text uses the correct system font weights, and the default alert button uses the regular font instead of the bold headline font
* Menu item icons are rendered at a fixed size with correctly spaced titles
* Only one dropdown menu can be open at a time, fixing a crash when a stale panel was re-opened
* Dialog buttons are spaced a consistent 12px apart, matching the standard, across all apps and the theme
* Long-running progress bars now play the **Glass** chime at alert volume when they complete, and the ripple animation runs until the job truly finishes
* Very long alerts stay closable and never grow taller than roughly a third of the screen
* **Glass** no longer appears in the alert sounds list; it is reserved for progress bar completions

## Window Manager

* The window manager no longer steals focus from the active window, and publishes which window is active for other applications to use

## CreateLiveMediaAssistant

* **Live Medium creation** streams image data out of a .zip on the fly instead of unpacking the whole archive first, and skips non-image entries for a much faster start
* Progress reporting is accurate for large images, and the assistant can download directly from a URL even when the size is unknown (it queries the server first), with progress mirrored to the Dock

## Documentation

* A new **Help** application joins Applications > Utilities: it renders Markdown documents, man pages, and gsdoc framework documentation natively, and a filter field in the sidebar narrows topics as you type (dev branch)
* Man pages are grouped by what they document instead of by section number (dev branch)
* Framework documentation found on the system is indexed automatically, so references appear in Help out of the box (dev branch)
* Help installs on distributions that lack bzip2/lzma development files, and on OpenBSD (dev branch)

## Disk Utility

* Early work on a revived **Disk Utility**: disk management with privilege prompting and live tool progress, restoring disks from image files with checksum-verified writes, and whole-disk verify including FreeBSD/NextBSD; not yet enabled in builds (dev branch)

## Testing

* UI tests can also run in an isolated, nested desktop session you can watch live
* UI tests can inspect tab views and switch tabs headlessly (dev branch)

## Under the Hood

* All component projects now install to the SYSTEM domain by default, keeping the LOCAL domain clean
* The integration of the main run loop with Apple libdispatch (swift-corelibs-libdispatch) is fixed on FreeBSD/NextBSD: a missing declaration previously truncated a 64-bit pipe handle, so main-queue blocks never ran and apps stalled
* A build script for dingusppc was added to the system project
* The last remaining uses of the libdispatch/GCD background threads were removed from the Workspace
* OpenBSD builds gained bzip2 and xz build dependencies (dev branch)
