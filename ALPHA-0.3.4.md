# Alpha 0.3.4 release checklist

**Released:** 2026-12-26 · supersedes Alpha 0.3.3 (`ALPHA-0.3.3.md`).

Alpha 0.3.4 is a correctness release fixing the **VMware and QEMU black desktop
screen** where `matshell` segfaulted on boot, layer-shell surfaces were never
attached to the wlroots scene graph, and live shell redraws / pointer events
failed after initial startup.

## Root causes diagnosed and fixed

1. **Dangling stack-local Wayland listeners (`shell/matshell/layer_shell.cpp`).**
   Every Wayland listener struct was a stack local passed to `wl_*_add_listener()`.
   libwayland stored the pointer and invoked it after the registering function
   returned, jumping to a stale stack address inside libffi (`SIGSEGV`, exit 139,
   reproduced deterministically with `build/repro-shell-live.sh --gdb`).
2. **Layer surfaces never added to `wlr_scene` (`compositor/matcomp/src/window.cpp`).**
   `LayerSurface::LayerSurface()` initialized `tree` to the parent layer container
   (`background_tree_`, etc.) instead of `nullptr`. Consequently, `if (!layer.tree)`
   in `Server::arrange_layer()` was always false and `wlr_scene_surface_create()`
   never ran—leaving BACKGROUND, TOP, and OVERLAY surfaces completely invisible
   (black backdrop + cursor only) even after `matshell` stopped crashing.
3. **Swallowed `QEvent::UpdateRequest` (`shell/matshell/layer_shell.cpp`).**
   `LayerShell::eventFilter()` returned `true` for `QEvent::UpdateRequest`,
   preventing Qt Quick's software render loop from processing `grabToImage()`
   after the initial expose/resize. This stalled both `MAT_SCREENSHOT_PATH`
   (smoke test hang) and all subsequent live desktop redraws.
4. **Missing `wl_pointer` v5 listener opcodes (`shell/matshell/layer_shell.cpp`).**
   `wl_seat` was bound at version 5, but `wl_pointer_listener` left `.frame`
   (opcode 5) and `.axis_source`/`.axis_stop`/`.axis_discrete` NULL, causing
   libwayland-client to abort `matshell` on the first pointer event.
5. **Overlay QML context, `hasOverlay()`, visibility, and input regions.**
   `LayerShell::hasOverlay()` lacked `Q_INVOKABLE` (throwing `TypeError` in
   `Main.qml`); `Overlay.qml` lacked `devices`/`power` context properties;
   `m_overlayView` was never shown (0×0 invalid dimensions on grab); and the
   transparent overlay/panel surfaces now use empty click-through input regions
   except while the desktop menu is open.

## Fixes

- [x] **Static listener storage.** All 12 Wayland listener structs in
      `layer_shell.cpp` are now `static const`; `wl_pointer_listener` populates
      all v5 opcodes (`frame`, `axis_source`, `axis_stop`, `axis_discrete`).
- [x] **Compositor scene attachment & layer layout.** `LayerSurface::tree` starts
      as `nullptr` so `Server::arrange_layer()` creates the `wlr_scene_surface`
      under the right layer tree (with `backdrop_` lowered to bottom), destroys it
      in `~LayerSurface()`, schedules DRM frames on map/commit, sizes BACKGROUND
      and OVERLAY to the full output (only TOP/BOTTOM to usable box), fixes
      `Server::hit_test()` layer ownership, and places new app windows below the
      top panel exclusive zone.
- [x] **Overlay QML context, visibility & click-through input.** `Overlay.qml`
      receives `devices` and `power`; `hasOverlay()` is `Q_INVOKABLE`;
      `m_overlayView` is sized and shown cleanly; empty input regions keep the
      overlay and panel spacer click-through except when the desktop menu is open.
- [x] **Panel configure ordering.** Initial `matshell-panel` commit requests a
      configure with no buffer; the 1×1 transparent spacer buffer is attached in
      `panelConfigure` and freed in `~LayerShell()`.
- [x] **Non-blocking `UpdateRequest` & offscreen screenshot path.**
      `LayerShell::eventFilter()` lets `UpdateRequest` reach `QQuickWindow` while
      suppressing self-triggered grab loops; `MAT_SCREENSHOT_PATH` completes
      cleanly via `grabToImage()`, and `build/test-shell-desktop.sh` enforces a
      30 s timeout and verifies a non-empty PNG.
- [x] **Honest acceptance marker & harness reliability.** `Materialized session
      started` is emitted only once `LayerShell::isMapped()` is true;
      `tests/vm/run-qemu.sh` gates on `Shell layer surface mapped`, stores
      temporary PPM screendumps and OVMF `pflash` files in `$RUNTIME_DIR`, and
      guarantees bounded QEMU/socat cleanup.

## Acceptance (2026-12-26, verified on the released ISO)

- [x] `build/repro-shell-live.sh` → `REPRO: layer surface mapped OK` (both
      background and overlay surfaces mapped; pre-fix: SIGSEGV / exit 139).
- [x] Local unit and smoke suites green:
      - `build/matcomp/matcomp --headless --self-test` → exit 0 (`workspaces + control socket`)
      - `ctest --test-dir build/matshell` → 2/2 (`workspace_client_test`, `desktop_smoke_test`)
      - Core apps rebuilt and ctests green (`matcalc` 1/1, `mattext` 1/1,
        `matterminal` 1/1, `matcal` 1/1, `matinstall` 3/3)
- [x] Live Wayland shell smoke (`bash build/test-shell-desktop.sh`) → passed
      (`matshell mapped, exposed and captured under headless matcomp.`); fresh
      `build/screenshots/shell-desktop-wayland.png` visually confirmed with full
      panel, dawn wallpaper, and dock.
- [x] UEFI + BIOS QEMU acceptance (`tests/vm/run-qemu.sh`) on
      `materialized-0.3.4-amd64.iso` → both modes passed all gates (session
      markers + `Shell layer surface mapped`, typed `input-ok`, Super+2
      workspace switch `ok current=1`, installer wizard, desktop menu `menu-ok`,
      Firefox ESR, zero segfaults). Captures (`boot-*.png`, `input-*.png`,
      `ws2-*.png`, `installer-*.png`, `apps-*.png`) visually confirmed showing
      the real live desktop in both UEFI and BIOS.
- [x] VMware Workstation Pro cold-boot on `materialized-0.3.4-amd64.iso`:
      serial log confirmed `Materialized session started`,
      `Shell visible=1 exposed=1`, `Shell layer surface mapped` (`1280x800`),
      zero segfaults; VNC capture `build/vm/vmware-034.png` (1280×800, 100.0%
      non-black) visually confirmed showing the live desktop panel, wallpaper,
      and dock.
- [x] ISO SHA-256: `52d8a5d80657749a97b72796074f77899aea57d6f2d0085a27660201d90873fb`
      (`docs/releases/materialized-0.3.4-amd64.iso.sha256`).

## Not part of Alpha 0.3.4

Music player, PackageKit software center, full Settings coverage, lock
screen/PAM, XWayland, gamma-control, overview mode, accessibility, real-hardware
sign-off.

## Release process

Committed, tagged `v0.3.4`, pushed to https://github.com/Jihoo125/m3e-linux.git as
`Qwen4-Max wooo <jihoo.lee@jihoo125.it.kr>` via `bash build/release.sh 0.3.4`.
`build/release.sh` copies `build/iso/materialized-0.3.4-amd64.iso.{sha256,packages}`
into `docs/releases/`.
