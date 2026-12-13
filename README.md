# omamobile-vayu

Native Alpine / postmarketOS (Nura `systemd-edge`) adaptation of [Omamobile](https://github.com/derekross/omamobile) + [Omarchy](https://github.com/basecamp/omarchy) (`quattro`) for **Xiaomi POCO X3 Pro (`xiaomi-vayu`, SM8150, Tianma `1080x2400 @ 120Hz`)**.

Runs alongside **Phosh** (`greetd.service`) and **Cheip OS** (`cheip-shell.service`) as safe fallback sessions without modifying the kernel, firmware, custom `libcamera`, or PulseAudio/UCM audio setup.

## Stack
- **Compositor**: `hyprland` (`0.54.3`, patched from upstream Omamobile Hyprland 0.56+ Lua syntax)
- **Shell**: `quickshell` (`0.3.2`, built natively for `aarch64` via `pmbootstrap` — see `apkbuild/quickshell/APKBUILD`)
- **UI**: `omarchy` (`quattro`) + `omamobile-shell` plugins (`Dock`, `Launcher`, `QuickSettings`, `Switcher`)
- **OSK**: `squeekboard`
- **GNU CLI deps (required for Omarchy scripts)**: `bash`, `coreutils`, `perl`, `socat`, `sed`, `findutils`, `grep`, `gawk`, `imagemagick`, `jq`
- **Android**: Waydroid (VANILLA) with `waydroid-sensors` (`libssc` / SLPI)

## Key `xiaomi-vayu` Fixes Included
- **Display & Touch**: `DSI-1, 1080x2400@120, 0x0, 2.5` with touch mapped to `DSI-1` and VT7 (`chvt 7`) DRM activation in `systemd/omamobile.service`.
- **Power & Idle**: `XF86PowerOff` -> `vayu-power-toggle` (`omarchy-system-lock` + `dpms off/on`) and `hypridle` (dim 45s, lock + DPMS off 60s, suspend 180s if no SSH).
- **Navigation & Controls**: 3-button bottom bar (`Switcher` / `Home` / `Close`) in `Launcher.qml`, pinned `Omarchy Menu` in `Dock.qml`, Torch LED mapped to `white:flash` in `QuickSettings.qml`.
- **Omarchy Menu, Themes, Backgrounds & Setup TUIs**:
  - `patches/Menu.qml`: sets `acceptedButtons: Qt.NoButton` on `MouseArea` and adds `TapHandler` (`gesturePolicy: TapHandler.WithinBounds`) so 120Hz touch taps aren't stolen by `ListView`.
  - `~/.profile` exports `OMARCHY_PATH` and `/opt/omamobile/bin:$OMARCHY_PATH/bin` (required because `Util.qml` launches actions via `bash -lc`, which resets `$PATH` via `/etc/profile`).
  - `bin/local/xdg-terminal-exec`: translates `--dir=`, `--app-id=`, `--title=`, and `-e` flags for `foot`.
  - GNU `sed`, `findutils`, `grep`, `gawk`, and `imagemagick` fix `omarchy-theme-list`, `omarchy-theme-set-icons` (`papercraft`), and `omarchy-theme-bg-generate`.
- **GNOME Settings**: `org.gnome.Settings.desktop` override (`XDG_CURRENT_DESKTOP=GNOME GDK_DISABLE=vulkan`, `DBusActivatable` removed).
- **Waydroid + SLPI Sensors + Internet**:
  - Requires `hexagonrpcd`, `hexagonrpcd-systemd`, `hexagonrpcd-udev` (`hexagonrpcd-sdsp.service` enabled) so SLPI doesn't crash-loop every 40s.
  - `systemd/waydroid-container.service.d/10-no-host-rotation.conf` sets `WAYDROID_SSC_NO_HOST_ROTATION=1` to prevent `waydroid-sensord` from hanging on Hyprland's `wlr-output-management`.
  - `nftables/52_waydroid.nft` allows `waydroid0` DHCP/DNS (ports 53/67) and forwarding in postmarketOS's `table inet filter`.

## Repository Layout
- `apkbuild/quickshell/` — `APKBUILD` for `quickshell` (`aarch64`, Alpine Edge)
- `systemd/` — `omamobile.service` and `waydroid-container.service` drop-in
- `nftables/` — Permanent firewall rule for Waydroid internet (`52_waydroid.nft`)
- `bin/local/` — `/usr/local/bin/{omamobile-session,uwsm-app,hyprland-dialog,xdg-terminal-exec}`
- `bin/omamobile/` — Patched `/opt/omamobile/bin/*` helpers (Hyprland 0.54.3 compatible)
- `patches/` — Patched `Menu.qml` (120Hz touch `TapHandler`)
- `config/` — Hyprland, Hypridle, Omarchy plugins, Fontconfig (JetBrainsMono Nerd Font), Qt6ct (Papirus-Dark)
- `applications/` — `.desktop` overrides for Omarchy Settings & GNOME Settings

## Notes
- Built for **PulseAudio** (do not install `pipewire-pulse`; PipeWire/WirePlumber is kept for cameras).
- Always unplug USB when rebooting `xiaomi-vayu` so the bootloader does not pass `androidboot.mode=charger` to `/proc/cmdline` (which blocks Waydroid).
