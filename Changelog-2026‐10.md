# Changelog 2026-10

Covering the month leading up to the GNUstep Official Meeting on 2026-10-10

## For discussion

PRs wanted for these [libs-gui TODOs](https://gist.github.com/probonopd/7e998b0e597c497663934d2a8544093f)? Could the PR volume even be handled by the maintainers?

## Menu Bar

* New **Force Quit** dialog in the Command menu
* **Action Search** is now a single dropdown hanging off the search box; it stays above it, typing stays fast, Escape closes it, and the first letters you type are no longer lost (dev branch)
* Menus of **GTK, Qt and Electron** applications now show up in the global menu, and GTK keyboard shortcuts work; menus of newly launched and relaunched applications keep working reliably
* Menus of **GTK 4** and every **Qt 6** version now show up in the global menu, on the BSDs too, and Qt programs keep their own theme (dev branch)
* **Action Search** lists results that start with what you typed before those that merely contain it; Menu warns at launch about a wrong menu style setting that would hide the results (dev branch)
* After a scale factor change, the search box, dropdown menus and menu extras now sit and size correctly instead of being cut off or shifted (dev branch)
* New **Media** extra steers music and video players right from the menu bar (dev branch)
* **Battery** menu can stop charging at a level you pick, keep the computer awake through the next lid close, switch the CPU power mode, and shows power draw and capacity (dev branch)
* **Clock** menu gains a Global submenu with the time in the world's zones (dev branch)
* The **WLAN** menu shows signal strength and a lock for each network, and keeps its network list once you are connected (dev branch)
* Menu extras appear in their intended order with the clock rightmost, slide to their new places when one comes or goes, and every application menu title stays visible when the bar gets crowded (dev branch)
* Menu extra icons are sharp at scale factors 1 and 2, match the weight of the menu bar text, turn to the highlight color while their menu is open, and no longer flicker
* The volume, brightness, microphone mute and radio keys now work, including switching WLAN on the BSDs (dev branch)
* Menu uses much less memory and idles quietly instead of polling the screen; the build monitor stays within GitHub's rate limit without blocking the bar (dev branch)
* Fixed crashes at startup, when installing a new Menu while it runs, and from the Clock extra; window scans work again and the captive portal check no longer leaks memory; the menu bar no longer gets stuck on a window whose application stopped answering (dev branch)

## Look and Feel (Eau Theme)

* Every menu shortcut is shown, not just the ones using Command; separators have equal thickness and the gaps between items at fractional scale factors are gone
* Submenus stay open while the pointer heads toward them, and Escape closes a menu instead of launching the highlighted item (dev branch)
* The menu bar stays visible when clicked at scale factors other than 1.0, and the About panel fits its content at every scale factor
* Copy works right after Select All from the global menu; long alert text stays sharp while scrolling
* Dialogs that belong to a window now slide out of its titlebar as **sheets**, and **drawers** hang on their window in the classic look (dev branch)
* Disabled checkboxes, radio buttons and sliders look disabled; window titles are centered and cut short before they reach the buttons (dev branch)
* Text fields made in code and in nibs keep their bezel; a disabled checkbox no longer tints the surface around it; the sheen of an animated progress bar stays inside the bar; windows with a small minimum size can really be small (dev branch)
* Return reaches the right button in every window, and default buttons pulse without draining resources in background windows
* Switch to another theme and back without logging out; running applications follow at once (dev branch)
* Fixed crashes when a window gets a default button, when pressing a key on a button, and when an alert sheet is shown twice; panels opened from a menu item are no longer closed by accident (dev branch)

## New Themes (not in Gershwin yet; WIP)

* **George** is a new Aaron/Platinum inspired theme
* **Kaleidoscope** draws the desktop using the schemes people made for the Kaleidoscope application for Classic Mac OS, and shows download progress as it happens (dev branch)

## Workspace (File Management)

* Desktop icons drag, drop and rename just like icons in a folder window; drags and marquee selection keep up with the pointer and drops land where they are aimed
* The Desktop keeps its icon layout; browsing windows reopen at the place and size they had; viewers stay put after **Clean Up**, which no longer overlaps labels at fractional scale factors
* The desktop background stays after a restart; icon badges and labels appear together with their icons; the item an application asks to show is scrolled into view
* Opening a folder from the Desktop no longer makes the icon selection vanish; an already open window is raised when something is revealed in it (dev branch)
* **Network** browsing: Windows (SMB) hosts are discovered and open after asking for a user name and password (empty means guest); Cmd-Shift-K shows the discovered services (dev branch)
* A right click on empty space acts like a left click there first; the low-disk warning no longer appears on Live systems
* Files **fly to the Trash** once the move is confirmed, Cmd+Delete moves to the Trash instead of emptying it, and other applications can send items to the Trash through Workspace (dev branch)
* **Space** previews a file or desktop icon in a Quick Look window sized to 80 percent of the screen at any scale factor (dev branch)
* The Dock shows only the applications of the current session, and the Trash icon no longer shows up as a folder
* A launching application gets only one Dock icon (dev branch)
* Dock icons are no longer dragged out by accident (dev branch)
* Dock context menus and tooltips appear in front of the Dock
* **Spring-loaded folders** open while dragging over them in the Dock, the sidebar and the path bar; clicking a folder in the Dock shows its contents (dev branch)
* The Dock magnifies the icons under the pointer (dev branch)
* The Dock no longer shrinks its icons far too early on wide screens (dev branch)
* Opening a DMG or ISO, or a stuck network mount, no longer freezes the desktop; folders with thousands of files open without a gigabyte of memory (dev branch)
* Workspace and the Dock use far less memory and CPU while idle, and new and removed files show up on the BSDs too (dev branch)
* Links like `claude://` open with their registered application, and Cancel really stops compressing and extracting (dev branch)
* After a live screen resize at a scale factor above 1 the desktop no longer collapses to a quarter of the screen; Workspace no longer crashes shortly after start on NextBSD and Windows (dev branch)
* Dozens of crash and leak fixes: closing folder windows, About Workspace, damaged `.DS_Store` files, paused copies, Live Search folders, empty Info selections, odd window names, and applications quitting (dev branch)

## Window Manager

* **Alt-Tab** shows the real windows as a flow, each at its own aspect ratio, and has the right size on HiDPI screens with a shadow following its rounded corners
* Palettes and floating notes such as Stickies stay out of F9 overview and Alt-Tab and above their documents; modal dialogs stay above their application's panels (dev branch)
* New **Show Desktop** pushes windows to the screen edges; a window can be turned over to a plain back from the titlebar menu (dev branch)
* **Alt-Tab** has a second, deck style; the window flip plays every frame and shows the application's source for hacking, and Terminal can open on the back of a window (dev branch)
* Clicking a floating palette keeps the document window active; small windows such as slim tool strips are no longer enlarged (dev branch)
* Sheets and drawers follow their window through moves, resizes, minimizing and window manager restarts (dev branch)
* Window titles with accented and non-Latin characters are shown correctly; decorations stay out of the menu bar and other reserved screen areas
* Maximized windows return to their previous size after rolling up and no longer stay on top
* Windows snap reliably at the screen edges and unsnap when dragged away; themes can draw their own titlebar buttons and borders (dev branch)
* Smoother scrolling, half the memory (wallpaper and shadow data take far less) and a truly quiet idle desktop; animations no longer lose frames; no more hang on quit or crash when a window vanishes, and shadows no longer stick to the wrong window (dev branch)

## System Preferences

* **Mouse** has a section per pointing device class, each with its own acceleration curve, including a trackpad curve editor (dev branch)
* Settings made in the panes are put back at every login, so mouse, keyboard, color and energy choices survive a restart (dev branch)
* Changing the theme affects running applications at once (dev branch)
* The search field no longer crashes on Escape; pane icon names are readable again (dev branch)
* **Sound** keeps the chosen default devices when a USB MIDI keyboard or another sound card is plugged in (dev branch)
* **Startup Disk** finds sudo on Linux and the BSDs; the **Energy** pane no longer leaves sleep inhibitors running

## Applications

* **AppGarden** browses and installs applications from the AppImage catalog into ~/Applications; removed applications go to the Trash (dev branch)
* **Software Update** keeps a source-built system in sync with the Gershwin repositories, tells a failed check from being up to date, and lets Control-click force a blocked row (dev branch)
* **Software Update** works on every system that is not Windows, copes with GitHub's rate limit, no longer blocks on one flaky build, is safe to quit during an update, and has a narrower window (dev branch)
* **AppGarden** warns before downloading from a risky category, shows GitHub stars, links an app to its repository and fills in missing licenses (dev branch)
* **DiskUtility**: Erase and Partition really change the disk on Linux and the BSDs, also with mounted volumes, and leave a usable disk; Stop stops, "Overwrite with zeros" can be chosen, Partition edits stay, and plugged disks appear at once (dev branch)
* **Player** can search, subscribe to and stream podcasts (dev branch)
* **AppCenter** leaves it to Workspace to ask before making a downloaded AppImage executable (dev branch)
* **LoginWindow** and the session supervisor use far less memory, the Log In button pulses smoothly, and no root servers linger after login (dev branch)
* New **Keychain** keeps passwords for any application that speaks the Secret Service protocol, **CrashReporter** collects crashes for the whole session, and **SetupAssistant** detects keyboard layout and language for the first steps (dev branch)
* **Profiler** shows where a program spends time and memory with a flame graph and a terminal mode; **Processes** says which processes look broken and offers what to do (dev branch)
* **System Profiler** no longer crashes when quitting (dev branch)
* **Player** gives the picture the whole screen with floating controls, and **Whisper** has one record button that also stops (dev branch)
* **Terminal**: the title stays steady while a program animates a spinner; selection survives cursor blinks and new output; box-drawing, CJK, emoji and combining characters draw correctly (dev branch)
* **Stickies**: notes stay reachable below the menu bar, roll up to the top, remember their scroll position and come to the front when clicked (dev branch)
* New **Todo** app backed by a gist (dev branch)
* **Screenshot**: delayed captures now catch open menus and tooltips as intended
* **Build.app** catalog gains NXVNCServer, a VIC-20 emulator, MarkdownViewer and the gcasa GNUstep apps PacMan, NetCheck, CpuCheck and MemWatch
* **InstallationAssistant** no longer crashes when talking to the Dock
* **TextEdit** installs its source information, so its source can be found from the installed application (dev branch)

## GNUstep Fixes

* Tooltips scale correctly, the open panel accepts a typed path, fonts refresh live, and table columns keep the width they were given (dev branch)
* Views no longer redraw over themselves when the desktop is scaled; apps with autohiding scrollers no longer crash at fractional scales (dev branch)
* The I-beam cursor stays while typing, and dialogs stay scrollable when opened while an application is busy (dev branch)
* Applications no longer hang on quit and relaunch or freeze while a link they opened is on screen; a click outside a menu no longer chooses an item (dev branch)
* The pasteboard server keeps running while applications use it, and a JPEG save no longer crashes (dev branch)

## Installation

* The README points installation at gershwin-developer, consolidates the Live ISO links, and now covers NextBSD
* The Devuan Live ISO ships the NVIDIA driver with KMS enabled; the Arch Linux Live ISO no longer includes the broadcom-wl package
* Network configuration in Preferences works thanks to the added net-tools package (dev branch)
* **NextBSD** is recognized, including its user and group directory (dev branch)
* A **Windows** build of Gershwin and Workspace is taking shape (dev branch)

## Testing

* UI tests can drag windows, click titlebar buttons, check window geometry, drop one item onto another, send real key chords and read multi-line text (dev branch)
* Several isolated UI test sessions run side by side; failing tests show crash backtraces and desktop logs, and tests of disabled components are skipped (dev branch)

## Under the Hood

* Opal is patched and pinned so it builds on Arch Linux and OpenBSD; libs-corebase is removed for now because it breaks on arm64 (dev branch)
* Preference pane code is shared with the login step, and theme-independent behavior lives in its own bundle (dev branch)
* Installing Menu keeps the LOCAL domain clean
* Windows builds start only on request; DiskUtility is built by CI on all platforms; the GTK 4 and Qt menu modules load in isolated test sessions (dev branch)
* Applications no longer ship `.desktop` files; stray core dumps are ignored by git; the pasteboard server launcher no longer stays resident, saving 16 MB per user (dev branch)
