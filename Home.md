# Materialized Linux

> **Canonical documentation now lives in the Zensical docs site:**
> <https://docs.m3e.jihoo125.it.kr/> (source:
> [Jihoo125/m3e-linux-docs](https://github.com/Jihoo125/m3e-linux-docs)).
> This wiki is kept as a mirror; edit the docs repo, not the wiki.

A **Material 3 desktop distribution** for x86_64 Intel and AMD computers, built on Debian 13 (trixie) with a real wlroots Wayland compositor, a Qt 6 / QML shell, and a from-spec CAM16/HCT dynamic color engine.

> **Alpha software. Do not install it on a production machine.** Test the live ISO in a VM or on a dedicated spare machine. The complete distribution described in the roadmap is not finished.

## Current status (as of 2026-12-03)

**Alpha 0.3.2** is the current release — fixes the P0 live-desktop pointer routing
bug (layer surfaces were all parented into `top_tree_`, so the background shell
rendered above app windows and stole their input) and adds a true OVERLAY layer
surface for the desktop context menu and workspace OSD. The 0.3.x feature set stands:
graphical installer wizard, interactive desktop background, and fully working workspaces.

- Real keyboard/pointer input everywhere (before 0.2.1 the libinput backend was never created).
- Keyboard focus for newly mapped windows.
- A visible software cursor on every virtual GPU.
- Correct layer-shell routing: BACKGROUND/BOTTOM/TOP/OVERLAY surfaces go to their proper scene trees.
- Desktop menu and workspace OSD render above application windows via a dedicated overlay surface.

The Debian 13 live ISO boots to the visible QML desktop in both UEFI and BIOS QEMU with end-to-end typed-input proof, and boots on VMware Workstation Pro 25H2.

| | |
|---|---|
| Current ISO | `materialized-0.3.2-amd64.iso` |
| SHA-256 | `0461c545393e16e8fe1728b50cb398d88f10ef7580e9b6ec184fdd1505705f33` |
| Tag | `v0.3.2` |
| Download | [v0.3.2 release](https://github.com/Jihoo125/m3e-linux/releases/tag/v0.3.2) (ISO + SHA-256 + package manifest) |
| Release checklist | [ALPHA-0.3.2](ALPHA-0.3.2) |

## What is implemented

- **Compositor (`matcomp`)** - a real Wayland server with headless and hardware backends, xdg-shell windows, layer-shell surfaces, workspaces, focus, snapping, maximizing, fullscreen, XKB keyboard input, pointer input, wlr-screencopy screen capture, and app-launch hotkeys.
- **Material 3 engine (`libm3`)** - CAM16/HCT color conversion, tonal palettes, dynamic schemes (including the Expressive variant), wallpaper quantization, seed selection, and contrast-aware color roles. No web UI or simulated values.
- **Material 3 Expressive** - spring-physics motion tokens, press shape morphing, emphasized variable-weight typography, and the Expressive color variant selectable in Settings.
- **Live theme service (`matsessiond`)** - decodes a wallpaper, extracts a seed, generates light and dark schemes, writes artifacts atomically (including a Firefox `userChrome.css`), and exposes theme controls over D-Bus.
- **Shell (`matshell`)** - top panel, application launcher and search, notification service, quick settings, real volume/brightness backends, XDG autostart, and a wallpaper-driven desktop.
- **Applications** - 9 apps plus Firefox ESR, all with real backends. See [Applications](Applications).
- **Installer core (`matinstall-core`)** - safe dry-run GPT planning, UEFI and BIOS layouts, ext4/Btrfs command generation, validation, subprocess handling, and cleanup.
- **Image pipeline** - Debian live rootfs, squashfs, GRUB hybrid UEFI/BIOS ISO, and a QEMU smoke-test harness.

Still in progress: music player, software center, full Settings coverage, and lock screen. See [Roadmap and Status](Roadmap-and-Status).

## Wiki guide

| Page | What it covers |
|---|---|
| [Running the Live ISO](Running-the-Live-ISO) | VM requirements and per-hypervisor setup (QEMU, VirtualBox, VMware, Hyper-V, Boxes, UTM) |
| [Building from Source](Building-from-Source) | Toolchain setup, CMake presets, component builds, ISO build |
| [Architecture](Architecture) | Components, design-system data flow, IPC contracts, session lifecycle |
| [Applications](Applications) | The app suite, hotkeys, and what is real vs planned |
| [Theming and Material 3](Theming-and-Material-3) | Color engine, tokens, Expressive motion, theme propagation |
| [Testing](Testing) | Unit tests, integration scripts, and VM acceptance harness |
| [Roadmap and Status](Roadmap-and-Status) | Released milestones, current scope, and remaining work |
| [Design Decisions](Design-Decisions) | The accepted architecture and platform decisions |
| [Troubleshooting](Troubleshooting) | VM boot/input problems and WSL build problems, with fixes |
| [Contributing](Contributing) | Ground rules, dev setup, checks by area, PR workflow |
| [License](License) | MIT license and third-party notices |
| [Security](Security) | Supported versions and private vulnerability reporting |

## Source documentation

This wiki summarizes the repository's own docs. When in doubt, those are authoritative:

- [README.md](https://github.com/Jihoo125/m3e-linux/blob/main/README.md)
- [docs/ARCHITECTURE.md](https://github.com/Jihoo125/m3e-linux/blob/main/docs/ARCHITECTURE.md)
- [docs/BUILDING.md](https://github.com/Jihoo125/m3e-linux/blob/main/docs/BUILDING.md)
- [docs/RUNNING-ON-VMS.md](https://github.com/Jihoo125/m3e-linux/blob/main/docs/RUNNING-ON-VMS.md)
- [docs/ROADMAP.md](https://github.com/Jihoo125/m3e-linux/blob/main/docs/ROADMAP.md) and [docs/TODO.md](https://github.com/Jihoo125/m3e-linux/blob/main/docs/TODO.md)
- [docs/DECISIONS.md](https://github.com/Jihoo125/m3e-linux/blob/main/docs/DECISIONS.md)
- Release checklists: [Alpha 0.1](https://github.com/Jihoo125/m3e-linux/blob/main/docs/ALPHA-0.1.md), [Alpha 0.2](https://github.com/Jihoo125/m3e-linux/blob/main/docs/ALPHA-0.2.md), [Alpha 0.2.1](https://github.com/Jihoo125/m3e-linux/blob/main/docs/ALPHA-0.3.1.md)
- Community: [CONTRIBUTING.md](https://github.com/Jihoo125/m3e-linux/blob/main/CONTRIBUTING.md), [LICENSE.md](https://github.com/Jihoo125/m3e-linux/blob/main/LICENSE.md), [SECURITY.md](https://github.com/Jihoo125/m3e-linux/blob/main/SECURITY.md)