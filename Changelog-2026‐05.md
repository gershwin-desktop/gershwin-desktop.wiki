Covering the month leading up to the GNUstep Official Meeeting on 2026-06-13

* Fixed language support for Installation Assistant (screenshot needed)
* Gershwin on Devuan ISO added

Eau
* Clear "stuck" orphan dropdown menus
* Fix submenu vertical position
* Animate the default button (the one which reacts to Enter) by default

Menu
* Improved performance (note: 2 PRs still to be merged)

Workspace: Sidebar
* Improve spacing of headings in sidebar
* Show newly mounted volumes in sidebar of existing windows
* Allow drag-and-drop onto folders and volumes in the sidebar
* Highlight row in sidebar while drag is hovering over it
* Show network shares announced over DNS-SD in sidebar
* Show unmounted and mounted network volumes under "Network" (without or with eject button)

<img width="215" height="359" alt="image" src="https://github.com/user-attachments/assets/7f23a298-9482-4556-b41e-2504b5932a08" />

Workspace: Miscellaneous papercuts
* Improve size and positioning of icons for AppImage files

<img width="112" height="74" alt="image" src="https://github.com/user-attachments/assets/6a5b8cc3-8977-465a-8a0a-5ad214e52cf5" />

* Sort by date shows most recent items first in list view
* Remove duplication of unexpected unmount dialog
* Move up icon grid on desktop by 8px
* Close all windows for unmounted volumes
* Simplify starting drag-and-drop operations with no wait time
* Fix Command-W to close windows (Note: there is still an issue in Menu and/or WindowManager registering Command-W and not releasing it for another application)
* Fix background color in Spatial mode
* Add context menu in browser view
* Provide wrapped mount/eject tools

Network Browser
* Show TXT entries for published services