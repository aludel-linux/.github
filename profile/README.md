<div align="center">

<img src="https://raw.githubusercontent.com/aludel-linux/.github/HEAD/profile/pelican.png" width="264" alt="A pelican feeding its young with its own blood, as pixel art after an old woodcut">

# Aludel

**A Linux described by one file.**

Gentoo's packages without Portage, a package manager in C++, and a boot menu that finds your systems by itself.

[Read the manual](https://github.com/aludel-linux/alembique/blob/main/docs/manual.pdf) &nbsp;·&nbsp; [The distribution](https://github.com/aludel-linux/aludel) &nbsp;·&nbsp; [What is planned](https://github.com/aludel-linux/alembique/blob/main/ROADMAP.md)

</div>

## Expectations

Aludel is an experiment. It is not a product, and it does not try to be easy.

Read [the manual](https://github.com/aludel-linux/alembique/blob/main/docs/manual.pdf) before you install anything. Then experiment, and try to break it. That is what it is for at this stage.
What happens to your computer and your data is your own responsibility.

If you do not know what to do next, read the manual again.

## One file

```ini
[system]
profile default/linux/amd64/23.0/desktop/plasma
ACCEPT_KEYWORDS="~amd64"

[use]
wayland -gnome

[packages]
firefox dev-vcs/git
ffmpeg +x264

[services]
default dbus NetworkManager

[users]
anna wheel video audio
```

`alm system diff` shows what would change, `alm system apply` makes the computer fit, and `alm system rollback` goes back.
What you install by hand is written into the file at once.

## The parts

| | What it is | Works without Aludel |
|:--|:--|:--|
| **[aludel](https://github.com/aludel-linux/aludel)** | The distribution: glibc, OpenRC, s6 as process 1. Its description, eight desktops to choose from, the installer and its disc | |
| **[alembique](https://github.com/aludel-linux/alembique)** | The package manager, `alm` for short. Gentoo's ebuilds, Exherbo's exheres, recipes of the AUR and plain git repositories. Also here: the manual | yes, on Gentoo |
| **[dybbuk](https://github.com/aludel-linux/dybbuk)** | The boot menu. It finds the systems and snapshots on btrfs and starts each with its own kernel. No list of entries to keep | yes, on btrfs |
| **[overlay](https://github.com/aludel-linux/overlay)** | The ebuilds for all of the above | yes, on Gentoo |
| **[musl-patches](https://github.com/aludel-linux/musl-patches)** | An experiment: musl with another allocator, and NVIDIA's unmodified driver on it | yes |

<div align="center">
<img src="https://raw.githubusercontent.com/aludel-linux/dybbuk/HEAD/menu.png" width="720" alt="DYBBUK's menu: two systems, the kernel and the keys, all in text">
</div>

## Status

In use on one laptop since 26 December 2026, with a desktop of 1211 packages. Everything else has been tested in containers and
virtual machines only. It does not belong on a computer you depend on.

GPL 2.0. The patches for musl are under MIT and BSD licences.

## The name

An aludel is a pot without a bottom. Alchemists stacked several of them, so that what rose from the fire could settle in the
upper ones. The pelican of the old books feeds its young with its own blood, as one system here builds the next.
