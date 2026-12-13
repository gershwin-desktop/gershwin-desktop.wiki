# Changelog 2027-01

Covering the month leading up to the GNUstep Official Meeting on 2027-01-09

## Workspace

* **Dragging icons** feels natural: the icon is carried by the pointer, which shows a badge when Option or Command copy or link, dragged icons have smooth edges, and dragging an icon no longer brings its window to the front (dev branch)
* Dropping a file on a folder of another disk copies it, Option and Command work when dropping on the desktop, and icons can be placed freely in Browsing windows too (dev branch)
* Browser windows shrink into their disk's icon when closed; folder windows open inside the free screen area, keep the keyboard focus when one replaces another, and switch between Browsing and Spatial without animating (dev branch)
* **Search** in indexed folders is answered by the index, ignores case, reads files of any size, checks names before contents and handles tens of thousands of results quickly; MDFinder no longer quits when a search cannot be made (dev branch)
* **Disks**: Format Disk is offered only for writable disks, disks and disc images mounted before Workspace starts show the right icon and no longer cover desktop files, ejecting keeps the windows' saved settings, and unmounting works on systems without sudo (dev branch)
* Files created or deleted together in an open folder appear at once, also after the system dropped change events, and a folder moved away is reported as gone (dev branch)
* **Big folders** are fast: icon and list views keep up with thousands of files, keep their scroll position and sort order when files come and go, and resizing a window in icon view takes a fraction of the work; large icons and thumbnails are sharp (dev branch)
* Sort By works in spatial windows again, Close Window closes the frontmost folder window, and programs started from Run, Open With or a link keep running on their own (dev branch)
* Fixed crashes when closing a browser window and when deleting a folder shown in a window; a damaged folder settings file or a deeply nested saved search can no longer hang or crash Workspace; Workspace quits properly when asked to (dev branch)

## Window Manager

* **Title bar** corners are smooth circles, and the zoom button asks applications that zoom their own windows to do so (dev branch)
* Dialogs of other programs stay above the window they belong to, a window its application resized can be resized from its new edges, and a click into a window that arranges itself is left to the application (dev branch)

## Look and Feel (Eau Theme)

* **Open and save panels** complete paths as they are typed, show files matching patterns such as *.txt, take a path typed into the Name field, and Command-Shift-G asks for a folder inside the panel when it is a sheet (dev branch)
* A menu chosen from the menu bar reaches the window that was active before the click, and a window behind comes forward when the click ends but stays behind when a drag starts from it (dev branch)

## Menu Bar

* Programs can add their own items to the system menu through the Menu Items folder, menu extras folded away come back when the screen gets wider, and menus open from the screen's top edge and corners (dev branch)
* GNUstep programs such as Workspace no longer get an extra Quit menu, and the bar lays itself out again when the screen changed while starting (dev branch)

## Applications

* **TextEdit** gets classic menus and Preferences, documents titled Untitled, Untitled 2, sheets when closing or quitting with unsaved changes, a working Open Recent, Undo and Redo that say what they reverse, and safer saving that keeps other editors' backups (dev branch)
* TextEdit speaks German, French, Spanish and Italian, opens large plain text files fast, saves plain text as UTF-8 by default, no longer opens a file in the wrong encoding and prints page numbers right (dev branch)
* **Player** plays 4K video smoothly, decodes video on all processor cores and on the graphics card where it can (dev branch)
* **Build** offers Ink, a small rich text word processor, seven more example applications and more applications from other projects, and fetches the libraries they need first (dev branch)

## Session and System

* **LoginWindow** registers logins as real local sessions with their own session setup, so system services know who sits at the computer (dev branch)
* The Command key of keyboards that have one works as printed, and the Directory Services helper restarts when it is killed (dev branch)

## GNUstep Fixes

* Windows zoom when the window manager's zoom button asks, the toolbar keeps its full height at scale 1.5, and dragged pictures show whole and with smooth edges at any scale (dev branch)
* The **Find panel** speaks German, French and Italian, the **Fonts panel** applies a typed size when Set is pressed, and pages print right side up inside the margins (dev branch)
* Applications show their names and descriptions in your language (dev branch)

## Installation

* The NextBSD Live ISO finds its boot media by its label only

## Under the Hood

* Every part of Workspace links the libraries built with it, and Workspace builds on the BSDs and Windows again (dev branch)
* Build checks find the headers an application really needs, and the core libraries each have their own build target (dev branch)
