# Changelog 2026-12

Covering the month leading up to the GNUstep Official Meeting on 2026-12-12

## Workspace (File Management)

* **Get Info** opens an Info window per item with sections that open and close, a summary preview pane replaces the old Inspector, folder sizes are calculated without asking, a disk is called a Volume and shows its format and the same icon as on the desktop, the icon can be copied, pasted, cut and dropped onto, and German text fits (dev branch)
* **Item Flow**: folder windows can show their items as a flow with icons standing on their reflection (dev branch)
* **File operations** share one progress window that also shows compressing, expanding and disk image writing and erasing; Stop ends the whole operation, Skip All skips the remaining errors, a failed item is explained in a sentence, and copying, moving and Move to Trash no longer ask first; alerts say Trash and Delete Immediately and name the item in the way (dev branch)
* **Search** lives in the folder window: Find and the search field search inside the shown folder, a search can be saved as a **smart folder** that appears in the sidebar and has a lavender folder icon with a gear, the first letter typed is kept and the search window is called Search (dev branch)
* **Keyboard**: typing in a folder window selects items without clicking first, handles names with spaces and follows the order the window shows; arrow keys reach hand-placed icons and start at the top-left icon; list and column view go back and forward with Command-Left and Command-Right; column view takes typing, Tab, paging and Option-Right to open every level below, and lists file2 before file10 (dev branch)
* **Menus**: Cut, Copy and Paste work from the menu bar, Paste into the folder a file came from makes duplicates named "name copy" and "name copy 2", File menu commands act on the front window, Sort by name, kind, date or size is in the View menu, Cycle Through Windows works, a further window can be opened onto a folder, and menu items that did nothing are gone (dev branch)
* Disks can be **renamed** like files and show their own names, a new label shows at once on the desktop and the path bar starts at the disk (dev branch)
* The **Dock** comes up right after the desktop, and its stacks list names in the order folder windows use (dev branch)
* Workspace starts faster: the desktop appears sooner at login, before the menu is built, and the Preferences and View Options windows are built when first shown (dev branch)
* View fixes: all default list columns fit, the Type column is wide enough, a document saved as a package is listed by its kind, large icons are sharper, the desktop keeps covering the screen in themes with menus in windows, folders with many items open at the top, the scroll arrows stay clear of the resize corner, column view shows only the sideways scroller, and a custom icon shows here and on other systems whichever wrote it (dev branch)
* Spatial windows reopen as spatial windows, very large folders keep every entry in their view settings, no more alert about hidden desktop-system files when moving files, and the low disk space message is translated into German
* Fixed crashes when closing a window after opening a folder in it and when searching file contents (dev branch)

## Window Manager

* Typing works again in **Chromium and Electron** applications, and the active window reported to other programs is always a real application window or none (dev branch)
* A newly started window manager of the same user is **taken over from** cleanly, with or without a replace request, and the screen is given back only once when quitting (dev branch)
* Closing a window from its sheet leaves the application's next window focused, and popovers move and wobble with their window
* Windows without a frame get their rounded outline
* A window moved while it opens is painted where it is (dev branch)

## Look and Feel (Eau Theme)

* New **glass look** for controls: push buttons, steppers, color wells, checkboxes and radio buttons look like thick glass, buttons cast a soft shadow, the focus ring is a bright blue glow that goes when focus leaves, group boxes are rounded panels, tabs form one outline, and progress bars, table headers and disclosure triangles are redrawn
* **Sliders** draw tick marks and have a slim arrow knob; the mouse wheel operates sliders, pop-ups, steppers, bound value fields and segmented controls; selected segments look pressed in with white text; pull-down arrows point down
* **Open and save dialogs** get a sidebar, list view and shortcuts, sort names without regard to case and numbers by value, close from the title bar like Cancel, and the Save panel expands with a sheet-like slide
* **Keys**: dialogs answer Escape, Command-period, Command-D and Command-Delete; Escape in an alert presses Cancel instead of closing the document unsaved; text views take the Command and Option navigation, delete and find keys; tables select by typing and page in place; Command-` and Option-close work across windows
* **Tables** fit a column on a divider double click, list views show every column, columns reach the edge of their scroll view and sorting by a heading shows the top of the list
* Scroller tracks page on a click as on the classic desktop, and an Option click jumps instead
* **Toolbars** are a gradient lighter at the top over a hairline, and toolbar buttons have the corners of the segmented controls beside them
* **Popovers** point at their control with an arrow, stay inside their window and keep their size at scales above 1, close when the menu bar is pressed; drawers open on screen near the edges and float beside their window when they lack room, and follow and wobble with it
* Large folder and document icons stay sharp at large sizes; new document windows cascade from the frontmost window of their kind
* An alert button whose title nearly fills it takes width from a short one (dev branch)
* The menu bar shows Paste as soon as Copy has been chosen, and an application that started before Menu shows no second menu bar once Menu answers (dev branch)
* Menus open faster, window changes no longer wait for Menu, and the whole alert shows when the window manager frames it late; fixed two buttons shown as default after the default changes and group box backgrounds that darkened over time

## Menu Bar

* New **Keyboard** menu extra switches keyboard layouts from the menu bar and lists the layout in use; the Menu preferences list every installed menu extra
* Notifications from any program are now shown by Menu; presses on the menu bar close an application's transient popovers
* Open menus react to Escape, the arrow keys and Return while the application keeps the focus; menus answer applications while one of them is open, and the clock and menu extras keep updating
* The menu bar keeps its full width on a single monitor; the menus of an application that was killed are cleared; the muted sound icon keeps the whole speaker and its waves, and unlit WLAN arcs and speaker waves are visible in gray (dev branch)
* Sound settings no longer make Menu hang while the JACK server starts

## System Preferences

* **Mouse, Bluetooth, Network, Sharing** and other panes **offer to install** what is missing, and a missing package is offered when a pane is opened; interrupted installs finish by themselves
* **Bluetooth** supports NextBSD, shows a device's battery and whole address, names devices by their kind, pairs reliably on Linux and no longer blocks the pane while it talks to the system (dev branch)
* **Printers** are reworked: CUPS is offered when missing, each printer is listed once, and the pane says why printing is unavailable
* **Mouse** applies a custom acceleration curve as soon as it is edited, labels speed sliders from Slow to Fast and shows None when no device of a kind exists; **Energy** names processor speed settings in plain words and stops reporting a battery on computers that have none (dev branch)
* **Startup Disk** no longer asks for a password when the pane opens, offers to install the boot manager tool and restarts from a chosen disk on Linux (dev branch)
* **Keyboard** names the applied layout and the Command-key keyboard in plain words; **Sound**, **Color**, **Display**, **Sharing** and **Network** get tidier layouts and plain explanations when settings are missing or a list is empty (dev branch)
* **Boot Environments** lists the real boot environments of the system and offers actions only while one is selected; **Global Shortcuts** shows what each shortcut does, with key combinations written as modifier symbols (dev branch)

## Composer (New Music Studio)

* New **Composer** is a music studio: arrange songs on tracks and clips, record and edit MIDI and audio, play VST3 instruments and effects, and use a mixer, automation lanes, session scenes, chord detection and a harmony toolbox (dev branch)
* Composer comes with built-in sounds and adds downloadable SoundFonts, drum machine kits and open-source plug-ins from a plug-in store; a Sounds window lets you browse and hear the sounds of each instrument (dev branch)
* Composer explains music while you work: attach notes to notes and plug-in controls, look up rhythm, harmony, form and mixing in a concepts dictionary, and write chord symbols in jazz and pop vocabulary (dev branch)
* **Mix My Song** fixes and explains the mix track by track, **Master My Song** picks a mastering chain for a chosen style and era, and a Mastering window shows meters, an equalizer and a stereo display (dev branch)
* MIDI controllers can learn any plug-in control, MIDI is shared over the network, and imported MIDI files arrive with sections, keys and repeated clips detected, with progress and a Cancel button (dev branch)
* AI assistants can compose, arrange, automate, mix and master in Composer through a command line tool; a crash no longer loses unsaved songs (dev branch)

## Applications

* New **SoundLibrary** is a jukebox with albums, composers, duplicate finding, lyrics, a ten-band equalizer with presets per song, cross-fading, podcast downloads and song conversion (dev branch)
* New **PictureLibrary** keeps photos in events and albums with a viewer, editing and full screen slideshows that pan and zoom each photo and can play music from SoundLibrary (dev branch)
* New **Preview** shows PDFs and images; PDF pages can be inserted, deleted, cut, copied and pasted between windows, search results are listed in the sidebar and Go to Page jumps by number (dev branch)
* New **Scanner** scans documents and photos with any scanner the system supports, also from the printer's panel, and offers to install what scanning over USB needs, including on OpenBSD
* **CrashReporter** shows a "quit unexpectedly" alert with the application's icon and a plain summary above the technical report, for every GNUstep application
* **Player** queues songs to play next, cross-fades tracks, repeats one song, plays a list from a chosen item, shows file details, can shape the sound with an audio plug-in and reads several podcast feeds at once (dev branch)
* **Books** shows a bookshelf of grained wood lit from above and stays fast and light on memory with large libraries (dev branch)
* **TextEdit** opens text and rich text files by default, its documents have icons that match the desktop, and new documents cascade down and to the right of the front one
* **Todo**, **Keychain**, **AppGarden**, **Help**, **Processes**, **Console**, **Stickies**, **Screenshot**, **RemoteDesktop**, **NetworkBrowser** and **SystemProfiler** get application icons, standard menus, explanations for empty lists, remembered window layouts and plainer wording (dev branch)
* **Profiler** shows programs by their full name, reads memory recordings without a root shell and explains its empty tables; **System Profiler** shows Bluetooth on NextBSD and lists displays and PCI devices as labeled rows (dev branch)
* **Software Update** describes its check in plain words; **Disk Utility** says why a mount or unmount failed, names disks by size and kind and lines up its Erase, Partition and Restore forms; **Screenshot** offers to install the screen recording tool (dev branch)
* **Build** shows its applications as two-line rows in a larger window, describing each by what it does and saying so when a filter matches nothing; **System Emulator** and **Markdown Reader** quit and name themselves properly and show plain error messages (dev branch)
* Fixed crashes in Todo on Quit, in Player with several podcast feeds and in Composer when closing a song or choosing a built-in pad sound (dev branch)

## Session and System

* **Live systems start the desktop without a login**, and logging in no longer ends in a critical error because the login screen keeps its helper servers running
* **Scanners and printers** can be used and managed by local users and by users from Directory Services; exFAT disks are mounted with the faster kernel driver; Arch users get the printer admin group
* The session starts the window manager first and the other applications once it is ready (dev branch)
* Documents of an application show as documents, PDFs open in Preview until you choose another application, and archives are left to an archive tool (dev branch)

## GNUstep Fixes

* **Tables** no longer leave a gap between the last column and the scroller in any application, and columns keep their resizing style even when an application changes a column width afterwards
* The **OK** button reads "OK" in German
* The notification service on **Windows** no longer crashes on start

## Installation

* **Assistants** (installation, setup, network setup, backup, color, live media, system emulator) share one card layout with standard menus, buttons and margins, one error page that marks the failed step and offers Quit or Go Back, and a shared step for creating the first account (dev branch)
* **Setup Assistant** appears in the system language, saves the chosen keyboard layout and language with the new account and lets you correct an account name that is already taken (dev branch)
* **Installation Assistant** names disks the way Disk Utility does and asks for the target disk in plain words; installing on FreeBSD with EFI works without manual preparation; LoginWindow builds on OpenBSD again
* Scanning works out of the box on all supported systems, including the FreeBSD and NextBSD Live images; the Live images no longer start the Directory Services helper unless it is needed

## Under the Hood

* Workspace drops unused help pages, images, shelf code and translations, and builds against an older installed metadata kit (dev branch)
* The Menu preferences and Menu share one settings store; Composer builds without an image converter and carries unit tests and a plain-wording check for user text (dev branch)
* Branches made from dev are tested against the dev libraries, the window manager's compositor tests run again, UI test cleanup no longer touches applications on other displays, and the Live boot check no longer misreads automatic logins
* Windows builds use the current compiler again, and Gershwin can be built in cloud development sessions
