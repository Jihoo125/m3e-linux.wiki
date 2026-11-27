# Applications

The alpha ships **9 applications plus Firefox ESR**, all with real system backends - no mock data (decision D-022). Unit tests exist wherever there is logic to test.

## The suite

| App | Binary | What it does | Tests / notes |
|---|---|---|---|
| Calculator | `matcalc` | Safe arithmetic parser | Unit tests |
| Text editor | `mattext` | Atomic text document writer | Unit tests |
| System monitor | `matsysmon` | `/proc` process statistics | |
| File manager | `matfiles` | Qt file model over the real filesystem | |
| Settings | `matsettings` | Appearance (incl. Expressive color style), basic network info, hostname, timezone, keyboard, storage/about | Full NetworkManager/BlueZ/UPower/UDisks2/PackageKit coverage is on the roadmap |
| Terminal | `matterminal` | Real PTY backend + VT emulator | Unit tests (`ctest` matterminal); hotkey `Ctrl+Alt+T` |
| Image viewer | `matview` | Views images as a real Wayland client | Wayland client smoke test |
| Screenshot tool | `matshot` | Screen capture via `wlr_screencopy_manager_v1` in `matcomp` | |
| Calendar | `matcal` | Persistent local events (JSON storage) | Unit tests (`ctest` matcal) |
| Installer *(Alpha 0.3.0, in development)* | `matinstall` | Graphical wizard over `matinstall-core`: real disk enumeration, ext4/Btrfs, dry-run plan, explicit erase confirmation, live progress | Safe-refusal unit tests; desktop menu entry and hotkey `Ctrl+Alt+I` |
| Browser | Firefox ESR via `/usr/bin/matbrowser` | Native Wayland, dedicated profile under `~/.local/share/materialized/firefox-profile`, Material 3 `userChrome.css` generated from the live wallpaper scheme | Hotkey `Ctrl+Alt+B`; packaged, not forked (D-020) |

The `apps/` tree also contains `matgallery`, which is not part of the documented nine-app suite above.

## Launching apps

- From the shell's **application launcher** (with search), which discovers real `.desktop` entries.
- Compositor hotkeys: **`Ctrl+Alt+T`** terminal, **`Ctrl+Alt+B`** browser, **`Ctrl+Alt+I`** installer wizard *(0.3.0)*.
- *(0.3.0)* Right-click on the **desktop wallpaper** opens a Material 3 context menu with all apps including the installer; double-click opens the launcher.
- XDG autostart is supported as a mechanism, but the 0.2.0 demo autostart entries were removed in 0.2.1: **apps open only on user action**.

## Building and testing the apps

```bash
bash build/build-core-apps.sh   # builds all nine apps; runs calculator, editor, terminal, calendar unit tests
bash build/test-new-apps.sh     # runs every app as a real Wayland client under the headless compositor
```

`test-new-apps.sh` exercises terminal, image viewer, calendar, screenshot, calculator, editor, monitor, files and Settings under the headless compositor - not mocked windows.

## Still planned

- **Music player**.
- **Software Center** backed by PackageKit/AppStream (decision D-023).
- Full Settings coverage for network, Bluetooth, power, storage, users and updates.

See [Roadmap and Status](Roadmap-and-Status) for the milestone tracking, and [Theming and Material 3](Theming-and-Material-3) for how every app gets its colors.