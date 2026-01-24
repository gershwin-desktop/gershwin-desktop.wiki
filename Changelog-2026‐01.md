Covering the month leading up to the GNUstep Official Meeeting on 2026-01-10

## Preface

- First fully self-standing AppImage of a GNUstep application. But we will let the application author make the announcement, who did the bunch of the work.
- Bundles *everything* including ld-linux.so and glibc, so runs on _practically all_ Linux systems.
- Changes will be upstreamed - could be integrated into GNUstep build system to give an easy way to distribute GNUstep applications to users who don't run a GNUstep desktop.

## Browser
- Initial port of Ladybird to GNUstep

## System Preferences
- Sound (ALSA backend, additional ones planned)
- Network (NetworkManager backend; handles wired and wireless)
- Printers (CUPS)
- Keyboard (Language, Layout variants, Apple keyboard)
- Global Shortcuts
- New UI with search

## ZeroConf (mdns-sd) support
- NetworkBrowser.

## RemoteDesktop
- Network services discovered with Zeroconf (mnds-sd).
- VNC (works, tested with Mac as server).
- RDP (untested, **don't know a way to discover RDP servers on network**).

## Utilities
- Screenshot

## Handle disks, network shares, archives (Workspace)
- Trash becomes Eject icon when dragging a disk there
- Mount disk images (.iso, .dmg)
- Mount archives (.zip, .tar.gz,...)
- Mount SFTP
- Mount WebDAV (untested)

## Browser interoperability (Workspace)

- Show file in folder (if optional DBus integration is enabled). Useful for downloads.

## Workspace
- Context menus.
- Menu structure and global shortcuts more familiar to Switchers.
- Spatial Mode uses `.DS_Store` files to know icon size and position (full parser written based on third-party documentation), still needs to be hooked up all the way in Filer
- Dock handles non-GNUstep X11 applications.
- Dock jumps on application launch.
- Network services discovered with Zeroconf (mnds-sd).
- ELF handling: Ask user to set chmod +x, show dialog if executable exits quickly with error code

## Theme with metrics compatible with Aqua HIG (Eau theme)
- Spacing and visual metrics chosen for familiarity and interoperability with existing source code

## Window manager using GNUstep decorations + compositor (WindowManager)
- Draw window decorations using GNUstep theme
- Compositor, allowing for transparency, drop shadows, rounded corners
- Alt-Tab
- Faster, smoother window movement and better resource use.
  - Commits: [Performance optimizations and compositor work](https://github.com/gershwin-desktop/gershwin-windowmanager/commit/7a998e6c5460f1e0f572833fa78205f379bc08a9), [Refine damage handling and repair scheduling](https://github.com/gershwin-desktop/gershwin-windowmanager/commit/eae23c9aefaa73fa25071f6a88ef77a303dd4caf)

- Improved interoperability with standards and overlays — smarter positioning and workarea management.
  - Commits: [Add ICCCM/EWMH Strut and Workarea Management](https://github.com/gershwin-desktop/gershwin-windowmanager/commit/9ba60c5cbe063afa60d77568344ff960e718c2a5), [Alt-Tab MVP with visual overlay](https://github.com/gershwin-desktop/gershwin-windowmanager/commit/4327ac19c15919e1b533f24856042cbebc5a648a)

## Global Menu with Canonical AppMenu and GTK protocol support (DBusKit to forward GNUstep menus in the same way)

DBusKit may be replaced with GNUstep native IPC in the future.

- Chrome, GIMP,... menus work
- Action Search: Search in menus (**UX still WIP - can't find a way to embed search box into dropdown menu**)
- Improved Menu stability — faster app access and less flicker.
  - Commits: [Action Search improvements and visual polish](https://github.com/gershwin-desktop/gershwin-components/commit/5e00ef0265ae72a18ed7c263e8f28296daa8f095), [Menu anti-flicker & stability fixes](https://github.com/gershwin-desktop/gershwin-components/commit/794e5679b6ef8d2a7fb31640eb19c32fd1ea8476)
- DBusKit: Safer IPC and lower crash surface — refactors and thread-safety improvements that reduce risk in production.
  - Commits: [DKMenuProxy refactor and crash fixes](https://github.com/gershwin-desktop/gershwin-dbuskit/commit/9f20bbe88d1d1361c579456a3df142c2e3d91084), [Memory and thread-safety fixes (bot-assisted)](https://github.com/gershwin-desktop/gershwin-dbuskit/commit/9d6b8bb3e04fc637824b35d81c855c7e34d0d085)

## Smarter launch behavior (LaunchServices)

Started work, not integrated yet.

- Users and integrators can override file handlers per-file using extended attributes — greater control and compatibility.
  - Commits: [Per-file handler overrides via xattr](https://github.com/probonopd/LaunchServices/commit/ffe4d302a69d46b67cf023fdaedf3b9770f3563e), [Initial per-file override work](https://github.com/probonopd/LaunchServices/commit/df21b7d10a70403044d29662202d5c1900a919b6)

## Fonts
- Better font defaults
- Only fonts in /System are used
- Inter as system font (contains the needed special and international characters)
- URW 35 basic PostScript fonts
  - Commits: [Add fonts.conf and font path integration](https://github.com/gershwin-desktop/gershwin-system/commit/16ace48d182f22778db1012c561b2597dab658b3)

## Tools, build & developer ergonomics
- Traceable builds (dates & hashes injected), plus quality-of-life tools for wrapper apps.
  - Commits: [plistupdate tool and GNUmakefile](https://github.com/gershwin-desktop/gershwin-components/commit/f1e87c5d43794fef0ec33f2e793c93e2e9f551fb), [appwrap/stub binaries and appwrap improvements](https://github.com/gershwin-desktop/gershwin-components/commit/bc1a87c7b167a7f8d8541898fdbad8169695b91a)
- Rudimentary GUI testing framework currently built into Workspace - **does a proper one exist?** (like Selenium for GNUstep)

## Live ISOs + Raspberry Pi

Main target is FreeBSD, but we are testing on Linux too

- gershwin-on-debian (Intel and ARM)
- gershwin-on-arch (Intel and ARM) **doesn't currently build**
- Devuan on Raspberry Pi 5 and 500+ makes for a great development system

## Key concepts

- Everything in /System
- Avoid changes in GNUstep libraries like libs-core, libs-gui, etc. - if changes are needed, bring upstream
- Avoid using FreeDesktop.org (XDG) standards, they hold back the user experience
- Avoid hard dependencies on things outside of /System (e.g., gracefully fall back if something is not available, tell user to install when needed
