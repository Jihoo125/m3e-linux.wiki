# Roadmap and Status

**As of 2026-11-21** (docs/ROADMAP.md and docs/TODO.md). The project targets Debian 13 (trixie), x86_64, Wayland, systemd, GRUB, APT, and Material 3. The small verified alpha base is deliberately separated from the complete distribution vision.

## Released milestones

### Alpha 0.1 - runnable desktop base (complete 2026-11-19)

The ISO boots to the QML desktop in both UEFI and BIOS QEMU, the shell is visibly exposed, and screenshots were inspected. Verified areas: CAM16/HCT engine, token compiler (13 tests), QML theme/components, wlroots compositor (headless + real Qt client), session theme service, shell (panel/launcher/notifications/quick settings), core apps, installer engine, live ISO.

ISO SHA-256: `8986f897d2918ebbaa018ed595ebaa03c43c44b9eaf8565ce08898846727ccfe`

### Alpha 0.2.0 - Expressive + applications (released 2026-11-21, superseded)

M3 Expressive motion physics, shape morph and emphasized type; Expressive color variant end-to-end (Settings to `matsessiond` `SetVariant`); terminal with real PTY + VT emulator; image viewer; screenshot tool (wlr-screencopy); calendar with persistent events; Firefox ESR with generated Material chrome; XDG autostart + launch hotkeys.

ISO SHA-256: `c7956d6895a15d6449f14e6e73b22b0c7549f31e54400458ad087b518b10a574`

### Alpha 0.2.1 - input & cursor correctness (released 2026-11-21, superseded)

Fixes for the VMware Workstation Pro 25H2 report (no cursor, dead keyboard, unwanted auto-opened apps):

- libinput backend is now actually created (`WLR_BACKENDS=drm,libinput`), with per-device serial logging.
- Newly mapped windows take keyboard focus.
- Software cursors locked per output, so the pointer is visible on every virtual GPU.
- The 0.2.0 demo autostart (terminal + Firefox) removed; apps open only on user action.
- Acceptance types a real command into the terminal and gates on its serial output, in both UEFI and BIOS QEMU; VMware boot + input verified via vmrun + VNC.

ISO SHA-256: `c5d2b42c33d477f3a6480614822d8b98aadb05869f5f062afad469ebc1d73886` - checklist: [docs/ALPHA-0.2.1.md](https://github.com/Jihoo125/m3e-linux/blob/main/docs/ALPHA-0.2.1.md).

### Alpha 0.3.4 - VMware/QEMU black-screen & live layer-shell fixes (released 2026-12-26, current)

Fixes the VMware and QEMU black desktop screen: all 12 Wayland listener structs
in `matshell` made `static const` (fixing the live-session SIGSEGV), proper
`wlr_scene_surface` creation for layer surfaces in `matcomp`, non-blocking
`QEvent::UpdateRequest` handling for live redraws and offscreen screenshots,
complete `wl_pointer` v5 opcodes, `Q_INVOKABLE` `hasOverlay()`, click-through
overlay/panel input regions, panel-respecting window placement, and an honest
`Shell layer surface mapped` acceptance gate. Verified on UEFI+BIOS QEMU and
VMware Workstation Pro (1280×800 live desktop VNC capture, zero segfaults).
ISO SHA-256: `52d8a5d80657749a97b72796074f77899aea57d6f2d0085a27660201d90873fb`.
Checklist: [ALPHA-0.3.4](ALPHA-0.3.4).

### Alpha 0.3.3 - P1 features (released 2026-12-03, superseded)

Alt+Tab / Alt+Shift+Tab window focus cycling (`Server::cycle_focus()`), real
volume/brightness OSD on the overlay surface (driven by DeviceBackend property
changes from PipeWire / kernel backlight), and a panel TOP-layer exclusive zone
(56px) so application windows are placed below the panel. ISO SHA-256:
`eb7b1cc8a4b4796948c813d4a2bb6ac4a0ed98ee88d500ad1b19054adf72f154`.

### Alpha 0.3.2 - P0 layer routing fix + overlay menu/OSD (released 2026-12-03, superseded)

Fixes the P0 live-desktop pointer routing bug: `arrange_layer()` now parents each
layer surface into the scene tree matching its requested layer
(BACKGROUND/BOTTOM/TOP/OVERLAY). Previously ALL layers were parented into
`top_tree_`, so the shell's BACKGROUND surface rendered above app windows and stole
their input. Adds a true OVERLAY layer surface for the desktop context menu and
workspace OSD. Non-interactive layers no longer steal keyboard focus.

### Alpha 0.3.1 - hardening (released 2026-12-03, superseded)

Clean production code (debug traces removed), reliable acceptance harness
(complete-PPM capture gating, deterministic pointer injection), normalized script
line endings. The 0.3.0 feature set stands. ISO SHA-256:
`6d7b8ec34d88f44369e9cdadf7c4097d2ad82564bc090444fe4989f88abc9b30`.

### Alpha 0.3.0 - installer, desktop interaction & workspaces (released 2026-11-30, superseded)

- **Graphical installer wizard (`matinstall`)** wrapping the safe installer core: Welcome → Disk (real lsblk enumeration, live media excluded) → Options (ext4 default / Btrfs, hostname/username/password) → Summary (dry-run plan, password-redacted) → Confirm (erase checkbox gates Install) → Progress (live subprocess stream) → Done (Reboot on click only). Openable from the live desktop menu or `Ctrl+Alt+I`. No simulated installs, no fake progress.
- **Interactive desktop background**: right-click opens a Material 3 context menu with real launch entries (Terminal, Browser, Files, Settings, Screenshot, Calendar, separator, Install Materialized Linux, Change wallpaper…); double-click opens the launcher; single click dismisses. The shell presents itself as a wlr-layer-shell background surface receiving real pointer events.
- **Workspaces fully working**: Super+1..4 switch, Super+Shift+symbol move, Super+Tab / Super+Shift+Tab cycle; control socket `$XDG_RUNTIME_DIR/matcomp-control.sock` with a line protocol; `matcompctl` CLI; panel workspace chips with active emphasis and a change OSD.

Checklist: [docs/ALPHA-0.3.md](https://github.com/Jihoo125/m3e-linux/blob/main/docs/ALPHA-0.3.md).

## Current scope vs the full vision

| Area | Alpha (current) | Full roadmap |
|---|---|---|
| Wayland compositor | Working core, headless client test, screencopy, hotkeys | Lock, gamma/Night Light, XWayland, decorations |
| Dynamic theming | Wallpaper to scheme to live QML theme; Expressive variant + spring motion | Full contrast/density matrix and GTK compatibility polish |
| Desktop shell | Panel, launcher, notifications, quick settings, XDG autostart | Overview, workspaces UI, tray, OSD, gestures, lock screen |
| Applications | 9 apps + Firefox ESR | Software center, music player |
| Settings | Appearance, basic network info, hostname, timezone, keyboard, storage/about | Complete NetworkManager/BlueZ/UPower/UDisks2/PackageKit coverage |
| Installation | Safe installer core + live ISO build | Full graphical wizard, unattended install VM matrix, real-hardware validation |
| Platforms | x86_64, Debian 13, Wayland, systemd, GRUB hybrid UEFI/BIOS | UEFI/BIOS boot matrix and performance/accessibility sign-off |

## Next milestones

### System integration

- Layer-shell placement for panel/overlays and full wallpaper service.
- Complete quick settings for NetworkManager, BlueZ, audio and display.
- Lock screen with PAM and `ext-session-lock`.
- Workspace overview, gamma-control/Night Light, XWayland, M3 window decorations.
- (Done: screencopy support and the screenshot application.)

### Applications

- Software Center backed by PackageKit/AppStream.
- Music player.
- Full Settings coverage for network, Bluetooth, power, storage, users and updates.
- (Done: terminal, image viewer, screenshot tool, calendar, Firefox ESR packaging.)

### Installation

- QML installer wizard with real `matinstall-core` progress and error handling.
- Manual and automatic partitioning UI.
- Unattended install validation in UEFI and BIOS VMs.
- Dual-boot preservation and Btrfs snapshot integration.
- Signed, reproducible release image with package manifest and VM test matrix.

### Release quality

- Accessibility audit, keyboard navigation, screen-reader support and on-screen keyboard.
- Performance budgets on reference Intel/AMD integrated graphics.
- Real GPU/UEFI/BIOS hardware validation.
- User, administrator, contributor and theming guides.

## Short-term TODO (remaining work)

- [ ] Music player and PackageKit/AppStream software center.
- [ ] Complete NetworkManager, BlueZ, audio and display settings pages.
- [ ] Lock screen/PAM and proper layer-shell panel placement.
- [ ] Graphical installer UI and unattended VM installation matrix.
- [ ] XWayland, gamma-control and workspace overview.
- [ ] Accessibility, performance budgets and real GPU hardware validation.
- [ ] Optional KVM acceleration for development (TCG fallback supported but slower).

Sources: [docs/ROADMAP.md](https://github.com/Jihoo125/m3e-linux/blob/main/docs/ROADMAP.md), [docs/TODO.md](https://github.com/Jihoo125/m3e-linux/blob/main/docs/TODO.md). Architecture rationale: [Design Decisions](Design-Decisions).