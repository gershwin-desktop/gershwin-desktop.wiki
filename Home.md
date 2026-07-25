## Installation

Follow https://github.com/gershwin-desktop/gershwin-build instructions.

## Live ISOs

For testing, there are Live ISOs available at

| Distribution | Architecture | Boots | Installation Works | Image-Based Installation Works | Comments |
|--------------|--------------|-------|-------------------|-------------------------------|----------|
| [Gershwin on FreeBSD](https://github.com/gershwin-desktop/gershwin-on-freebsd/releases) | x86-64 | ? | ? | ? | Usually most up-to-date |
| [Gershwin on Arch](https://github.com/gershwin-desktop/gershwin-on-arch/releases) | x86-64 | X (slow; new?) | FAILS (doesn't find `grub-install`) | ? | TODO: also want Artix |
| [Gershwin on Arch](https://github.com/gershwin-desktop/gershwin-on-arch/releases) | aarch64 | ? | ? | ? | TODO: also want Artix |
| [Gershwin on Devuan](https://github.com/gershwin-desktop/gershwin-on-devuan/releases) | x86-64 | Y | Y✅ | Y | Debian without systemd; preferable |
| [Gershwin on Devuan](https://github.com/gershwin-desktop/gershwin-on-devuan/releases) | aarch64 | ? | ? | ? | Debian without systemd; preferable |
| [Gershwin on Debian](https://github.com/gershwin-desktop/gershwin-on-debian/releases) | x86-64 | Y | (Y) plymouth doesn't stop, wrong resolution | ? | |
| [Gershwin on Debian](https://github.com/gershwin-desktop/gershwin-on-debian/releases) | aarch64 | ? | ? | ? | |
| [Gershwin on NextBSD](https://github.com/pkgdemon/gershwin-on-nextbsd/releases) | x86-64 | x | x | ? | NextBSD itself is very early in development, only Intel graphics supported so far |
| [Gershwin on GhostBSD](https://github.com/gershwin-desktop/gershwin-on-ghostbsd/releases) | x86-64 | ? | ? | ? | Currently unmaintained |

## Raspberry Pi

* https://github.com/gershwin-desktop/gershwin-desktop/wiki/Gershwin-on-Raspberry-Pi

## Incompatible hardware

Apple computers containing a **T2 chip** are not supported by most Linux and BSD operating systems by default. For Linux, a special kernel for machines containing a T2 chip is required. We are currently __not__ shipping this kernel on the Live ISOs, but users might try to install it. For more information, please see https://wiki.t2linux.org/.

## Getting help

* https://github.com/orgs/gershwin-desktop/discussions
* `#gershwin` on libera.chat (be aware that answers might take a few days, so stay around or use the discussions above)