# Changelog 2026-10

Covering the month leading up to the GNUstep Official Meeting on 2026-10-10

## For discussion

PRs wanted for these [libs-gui TODOs](https://gist.github.com/probonopd/7e998b0e597c497663934d2a8544093f)? Could the PR volume even be handled by the maintainers?

## Menu Bar

* New **Force Quit** dialog in the Command menu
* **Action Search** results now hang off the search box as a single dropdown and stay above it without slowing down typing; Escape closes the box
* The first letters typed into Action Search are no longer lost, and typing only goes there once the box is open (dev branch)
* Keyboard shortcuts of GTK applications now work in the global menu
* Menus of newly launched and relaunched applications keep working reliably
* The **WLAN** menu shows signal strength and a lock for each network
* Menu extra icons are sharp at scale factors 1 and 2, match the weight of the menu bar text, and turn to the highlight color while their menu is open
* Open menu extra menus no longer rebuild themselves and flicker
* The volume, brightness, microphone mute and radio keys now work, including switching WLAN on the BSDs (dev branch)
* Menu extras appear in their intended order with the clock rightmost (dev branch)
* The build monitor keeps its status current without hitting GitHub's rate limit and no longer blocks the menu bar while checking (dev branch)
* Fixed crashes when installing a new Menu while it is running and at startup (dev branch)

## Look and Feel (Eau Theme)

* Every menu shortcut is now shown, not just the ones using Command
* Menu separators all have the same thickness, and gaps between menu items at fractional scale factors are gone
* Menu bar icons are sharp and centered with the text next to them
* The menu bar stays visible when clicked at scale factors other than 1.0
* Return reaches the right button in every window, and default buttons pulse without draining resources in background windows
* Fixed a crash when a window gets a default button
* Copy works right after Select All from the global menu
* Long alert text stays sharp while scrolling
* Applications stay responsive while their menus are sent to the menu bar
* The About panel fits its content at every scale factor (dev branch)
* Fixed a crash when pressing a key on a button, and panels opened from a menu item are no longer closed by accident (dev branch)

## New Themes (not in Gershwin yet; WIP)

* **George** is a new Aaron/Platinum inspired theme
* **Kaleidoscope** draws the desktop using the schemes people made for the Kaleidoscope application for Classic Mac OS

## Workspace (File Management)

* Desktop icons now drag, drop and rename just like icons in a folder window
* Icon drags and marquee selection keep up with the pointer, and drops land exactly where they are aimed
* A right click on empty space now acts like a left click there first
* Viewer windows stay where they were after a **Clean Up**
* When an application asks Workspace to show a file, the item is scrolled into view
* The desktop background stays after a Workspace restart, and the screen keeps updating while a menu is open
* Fixed crashes after closing a folder window and when opening About Workspace again
* The low-disk warning no longer appears on Live systems
* Icon badges and labels appear together with their icons instead of popping in later
* **Spring-loaded folders**: folders in the Dock, the sidebar and the path bar spring open while dragging over them (dev branch)
* Clicking a folder kept in the Dock shows its contents (dev branch)
* The Desktop keeps its icon layout, and dragged icons look the same all the way to the drop (dev branch)
* Browsing windows reopen at exactly the place and size they had (dev branch)
* New and removed files show up on the Desktop and in viewers on the BSDs too (dev branch)
* Fixed a crash when an application quits (dev branch)

## Dock

* The Dock shows only the applications of the current session
* The Trash icon no longer shows up as a folder
* A launching application gets only one Dock icon (dev branch)

## Window Manager

* Window titles with accented and non-Latin characters are shown correctly, without stray trailing characters
* The Alt-Tab switcher has the right size on HiDPI screens and a drop shadow following its rounded corners
* Window decorations stay out of the menu bar and other reserved screen areas
* Maximized windows are restored to their previous size after rolling them up, and no longer stay on top of other windows
* Dock context menus and tooltips appear in front of the Dock
* Windows snap reliably at the screen edges and unsnap when dragged away, with a complete snap outline at any scale factor (dev branch)
* Themes can draw their own titlebar buttons and window borders (dev branch)
* The Dock stays above windows, and window shadows stay steady while the desktop starts (dev branch)

## System Preferences

* The search field no longer crashes when pressing Escape
* The names under the pane icons are readable again (dev branch)
* **Startup Disk** finds sudo on Linux and the BSDs
* The **Energy** pane no longer leaves sleep inhibitors running

## Applications

* **Terminal**: the window title stays steady while a program animates a spinner in it
* **Screenshot**: delayed captures now catch open menus and tooltips as intended
* **System Profiler** no longer crashes when quitting (dev branch)
* **Stickies**: notes stay reachable below the menu bar and roll up to the top (dev branch)
* **Build.app** catalog gains NXVNCServer, a VIC-20 emulator, and the gcasa GNUstep apps PacMan, NetCheck, CpuCheck and MemWatch
* **InstallationAssistant** no longer crashes when talking to the Dock

## GNUstep Fixes

* Views no longer redraw over themselves when the desktop is scaled (dev branch)
* The I-beam cursor stays while typing in text views (dev branch)
* Dialogs stay scrollable when opened while an application is busy (dev branch)
* Applications no longer hang forever on quit and relaunch (dev branch)
* The pasteboard server keeps running while applications still use it (dev branch)

## Installation

* The README points installation at gershwin-developer, consolidates the Live ISO links, and now covers NextBSD
* The Devuan Live ISO ships the NVIDIA driver with KMS enabled
* The Arch Linux Live ISO no longer includes the broadcom-wl package
* Network configuration in Preferences works thanks to the added net-tools package (dev branch)

## Testing

* UI tests can drag windows by their titlebar, click the close, minimize and zoom buttons, and check window geometry (dev branch)
* UI tests can drop one item onto another, rest a drag on its target, send real key chords, and read the complete text of multi-line widgets (dev branch)
* Several isolated UI test sessions can run side by side (dev branch)
* Failing UI tests now show crash backtraces and the complete desktop logs; tests of disabled components are skipped (dev branch)

## Under the Hood

* Opal is patched and pinned so it builds on Arch Linux and OpenBSD (dev branch)
* libs-corebase is removed for now because it breaks on arm64 (dev branch)
* Installing Menu keeps the LOCAL domain clean
