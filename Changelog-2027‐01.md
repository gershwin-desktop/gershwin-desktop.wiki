# Changelog 2027-01

Covering the month leading up to the GNUstep Official Meeting on 2027-01-09

## Workspace

* **Dragging icons** feels natural: the icon is carried by the pointer, which shows a badge when Option or Command copy or link, dragged icons have smooth edges, and dragging an icon no longer brings its window to the front (dev branch)
* Dropping a file on a folder of another disk copies it, Option and Command work when dropping on the desktop, and icons can be placed freely in Browsing windows too (dev branch)
* Option-dragging icons inside their window duplicates them where they are dropped; icons dropped near a window's edge no longer scroll it, a folder sprung open during a drag opens clear of other windows, and dragged icons leave no name, shadow or white square behind, also on their way to the Trash (dev branch)
* Browser windows shrink into their disk's icon when closed; folder windows open inside the free screen area, keep the keyboard focus when one replaces another, and switch between Browsing and Spatial without animating (dev branch)
* **Search** in indexed folders is answered by the index, ignores case, reads files of any size, checks names before contents and handles tens of thousands of results quickly; MDFinder no longer quits when a search cannot be made (dev branch)
* **Disks**: Format Disk is offered only for writable disks, disks and disc images mounted before Workspace starts show the right icon and no longer cover desktop files, ejecting keeps the windows' saved settings, and unmounting works on systems without sudo (dev branch)
* On **NextBSD**, plugged disks appear on the desktop at once, USB sticks show as disks rather than discs and eject without a password; an eject that fails names the volume that is busy (dev branch)
* **Rewind** brings back earlier versions of files from ZFS snapshots (dev branch)
* The **Dock** clears the progress bar of an application that quit, and Dock magnification and new desktop icons keep working while an alert is open (dev branch)
* Files created or deleted together in an open folder appear at once, also after the system dropped change events, and a folder moved away is reported as gone (dev branch)
* **Big folders** are fast: icon and list views keep up with thousands of files, keep their scroll position and sort order when files come and go, and resizing a window in icon view takes a fraction of the work; large icons and thumbnails are sharp (dev branch)
* Sort By works in spatial windows again, Close Window closes the frontmost folder window, and programs started from Run, Open With or a link keep running on their own (dev branch)
* Fixed crashes when closing a browser window and when deleting a folder shown in a window; a damaged folder settings file or a deeply nested saved search can no longer hang or crash Workspace; Workspace quits properly when asked to (dev branch)

## Window Manager

* **Title bar** corners are smooth circles, and the zoom button asks applications that zoom their own windows to do so (dev branch)
* Dialogs of other programs stay above the window they belong to, a window its application resized can be resized from its new edges, and a click into a window that arranges itself is left to the application (dev branch)
* The window manager follows a change of the scale factor without a restart, a closed window hands the focus to its application's front window, and title bars shine along their top edge like their buttons (dev branch)
* Books can now open cbz and cbr comics
<img width="365" height="283" alt="image" src="https://github.com/user-attachments/assets/b2248d07-9c79-4665-9bff-68fb9e72423a" />

## Look and Feel (Eau Theme)

* **Open and save panels** complete paths as they are typed, show files matching patterns such as *.txt, take a path typed into the Name field, and Command-Shift-G asks for a folder inside the panel when it is a sheet (dev branch)
* A menu chosen from the menu bar reaches the window that was active before the click, and a window behind comes forward when the click ends but stays behind when a drag starts from it (dev branch)
* **Page Setup and Print** are classic dialogs with custom paper sizes, resolution and paper source (dev branch)

## Menu Bar

* Programs can add their own items to the system menu through the Menu Items folder, menu extras folded away come back when the screen gets wider, and menus open from the screen's top edge and corners (dev branch)
* GNUstep programs such as Workspace no longer get an extra Quit menu, and the bar lays itself out again when the screen changed while starting (dev branch)
* **About This Computer** moves to the Command menu and shows a larger picture of the computer, the startup disk, the serial number and, on a Raspberry Pi, the real board (dev branch)
* The menu bar shows the batteries of Bluetooth devices, offers Sleep only where the computer can sleep, turns the screen off when told to on NextBSD, and the blink of a chosen menu item can be switched off in Menu preferences (dev branch)

## System Preferences

* **Network** can create a WLAN network to share the connection, sets static addresses and DNS servers, shows the built-in Ethernet of ARM boards and refreshes without asking for a password (dev branch)
* **Sound** offers only HDMI ports that have a display connected, picks real outputs and inputs on NextBSD and says what went wrong when a device is refused (dev branch)
* **Sharing** renames the computer for good and offers Remote Login on NextBSD, and its Computer Name field takes clicks again; **Bluetooth** shows battery levels; **Energy** shows battery and sleep timers on NextBSD (dev branch)
* **Boot Environments** marks NextBSD's versions, says which one is Running and which Starts next, can start one just once and sets how many to keep; **Software Update** offers a restart into a new NextBSD version (dev branch)

## Applications

* **TextEdit** gets classic menus and Preferences, documents titled Untitled, Untitled 2, sheets when closing or quitting with unsaved changes, a working Open Recent, Undo and Redo that say what they reverse, and safer saving that keeps other editors' backups (dev branch)
* TextEdit speaks German, French, Spanish and Italian, opens large plain text files fast, saves plain text as UTF-8 by default, no longer opens a file in the wrong encoding and prints page numbers right (dev branch)
* TextEdit can show a document's properties and prevent editing, and opens old files in the code page of their language (dev branch)
* **Player** decodes video on all processor cores and on the graphics card where it can (dev branch)
* Player shows every frame of Matroska videos together with their sound (dev branch)
* **Disk Utility** unmounts and ejects without a password and notices plugged disks at once on NextBSD; **Console** shows the system and daemon logs and **System Profiler** lists kernel extensions and the power state there (dev branch)
* **Install Devuan Runtime** sets up Linux programs on NextBSD and shows its installation log (dev branch)
* **Build** offers Ink, a small rich text word processor, seven more example applications and more applications from other projects, and fetches the libraries they need first (dev branch)
* Build also offers Browser, and its failure dialog says why a build failed (dev branch)

## Session and System

* **LoginWindow** registers logins as real local sessions with their own session setup, so system services know who sits at the computer (dev branch)
* The Command key of keyboards that have one works as printed, and the Directory Services helper restarts when it is killed (dev branch)
* On **NextBSD** the desktop applications run as launch agents of the user, settings can be changed from them, the Raspberry Pi keyboard layout is detected and the network MIDI service no longer floods the log (dev branch)
* Text shows in Inter instead of a Fraktur face, and the downloaded CJK font becomes the desktop's font (dev branch)

## GNUstep Fixes

* Windows zoom when the window manager's zoom button asks, the toolbar keeps its full height at scale 1.5, and dragged pictures show whole and with smooth edges at any scale (dev branch)
* The **Find panel** speaks German, French and Italian, the **Fonts panel** applies a typed size when Set is pressed, and pages print right side up inside the margins (dev branch)
* Applications show their names and descriptions in your language (dev branch)
* **Printing**: Pages per Sheet, copies, collation, resolution and paper source reach the printer (dev branch)
* **Spell checking** works on every platform, East Asian text breaks lines by the kinsoku rules, and RTF documents keep their document info (dev branch)
* Tool tips stay up while the pointer rests on their item, plain text uses the monospace font, a second zoom gives a window its earlier frame back, the pointer resizes in running applications when the scale changes, and dragged images no longer bring a shadowed rectangle along (dev branch)

## Installation

* The NextBSD Live ISO finds its boot media by its label only

## Under the Hood

* Every part of Workspace links the libraries built with it, and Workspace builds on the BSDs and Windows again (dev branch)
* Build checks find the headers an application really needs, and the core libraries each have their own build target (dev branch)
* The documentation explains how to get git and the build tools on NextBSD (dev branch)
