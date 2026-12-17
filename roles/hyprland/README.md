---
namespace: odem
collection: desktop
role: hyprland
---

# `odem.desktop.hyprland`

Install Hyprland Wayland compositor + per-user starter config

- **Debian** — hyprland ships only via trixie-backports (0.55.x); the role
  ensures the backports apt pocket itself and installs `hyprland_packages`
  from it (the `hyprland_default_release` pin never drifts into trixie main).
- **Fedora** — the compositor left the official repos; the role enables the
  active `nikromen/hyprland` COPR (the wiki-recommended solopasha COPR no
  longer builds fedora-45) and installs `hyprland_packages_fedora` via the
  dnf CLI.

Session extras (`hyprland_packages_bar`: waybar, grim, slurp, sysstat,
iftop, jq) install on both families. Per user opted into
`user_roles.desktop_hyprland`: the Lua starter config
(`~/.config/hypr/hyprland.lua` — qtile-parity keybinds, window rules,
scratchpad dropdowns, monitor row), the waybar session bar
(`~/.config/waybar` — workspace glyphs with tooltips, launcher icon row,
collapsible hardware block, display-mode picker, updates widget,
transparent mps theme), per-workspace wallpapers (swww built from source
per user + socket2 event listener), and the USB input-rescue helper for
dock late-settling devices (root helper + sudoers drop-in + autostart
trigger).

## Default variables

| Variable | Default | Description |
|---|---|---|
| `hyprland_enable_backports` | `true` | Ensure the trixie-backports apt pocket on Debian and install hyprland_packages from it (container scenarios set false) |
| `hyprland_enable_copr` | `true` | Enable the hyprland COPR on RedHat and install hyprland_packages_fedora via the dnf CLI (container scenarios set false) |
| `hyprland_enable_config` | `true` | Deploy the per-user starter config (~/.config/hypr) |
| `hyprland_default_release` | `trixie-backports` | apt pocket to install hyprland_packages from on Debian |
| `hyprland_backports_uri` | `http://deb.debian.org/debian` | URI of the Debian mirror backing the trixie-backports pocket |
| `hyprland_packages` | `- hyprland` | Debian package list (trixie-backports) |
| `hyprland_copr` | `nikromen/hyprland` | COPR repo to enable on RedHat (the official wiki's solopasha/hyprland no longer builds fedora-45; nikromen/hyprland is an active ecosystem-only COPR) |
| `hyprland_packages_fedora` | `[2 items]` | Fedora package list (from the COPR) |
| `hyprland_packages_bar` | `[6 items]` | Session extras installed on both families (Debian main repo / Fedora dnf) — waybar bar, grim+slurp screenshot bind, sysstat (iostat) and iftop for the monitor dropdowns and bar overlays, jq for the display-menu script's hyprctl -j parsing |
| `hyprland_kb_layout` | `de` | XKB keyboard layout for the Wayland session (Hyprland does not inherit the system X11 keyboard; defaults mirror the fleet's localectl) |
| `hyprland_kb_variant` | `nodeadkeys` | XKB keyboard variant |
| `hyprland_kb_options` | `compose:menu` | XKB keyboard options |
| `hyprland_kb_repeat_rate` | `50` | Keyboard auto-repeat rate (keys per second — the Wayland replacement for `xset r rate`; 50/250 is the established X11 value on this setup) |
| `hyprland_kb_repeat_delay` | `250` | Keyboard auto-repeat delay in ms before repeating starts (paired with hyprland_kb_repeat_rate) |
| `hyprland_config_dst` | `.config/hypr` | Home-relative destination for the starter config (hyprland.lua) |
| `hyprland_enable_bar_config` | `true` | Deploy the per-user waybar session-bar config + mps theme (~/.config/waybar), replacing the distro default /etc/xdg/waybar |
| `hyprland_bar_dst` | `.config/waybar` | Home-relative destination for the waybar config (config.jsonc + style.css) |
| `hyprland_bar_position` | `bottom` | Screen edge the bar sits on (the accent border, when enabled, flips to the screen-facing side) |
| `hyprland_bar_enable_border` | `false` | Accent border on the bar's screen-facing side — off by default since the transparent bar looks cleaner without it (the border was a holdover from the opaque white design) |
| `hyprland_bar_height` | `34` | Bar height in px |
| `hyprland_bar_icon_size` | `24` | Launcher icon render size in px (waybar image# size) |
| `hyprland_bar_clock_format` | `{:%Y-%m-%d %a %H:%M:%S}` | Clock format (qtile parity); the hover tooltip shows the waybar calendar |
| `hyprland_bar_workspaces` | `[10 items]` | Workspaces always shown as clickable buttons (waybar persistent-workspaces) — always list explicit ids; the count shorthand auto-names from the next free Hyprland workspace id |
| `hyprland_bar_workspace_icons` | `[10 items]` | Nerd Font glyphs shown instead of numbers on the workspace buttons (keyed by workspace id, default fallback; empty dict reverts to numbers) — terminal/files/browser/vms/sysmon/lmstudio/comms/games/spotify, derived from the app-to-workspace window rules |
| `hyprland_bar_workspaces_tooltips` | `[11 items]` | Workspace button hover tooltips — each workspace's purpose (the default tooltip dumps raw window titles; the purpose labels come from the config's app-to-workspace rules; the default key falls back to the workspace number) |
| `hyprland_enable_bar_hardware` | `true` | Collapsible hardware-stats block on the bar right side — custom modules fed by per-user scripts (tachometer CPU, bars RAM, drive DISK, thermometer temp, live-rate net); the HW chevron widget folds the whole block, widget clicks open floating monitor overlays (htop/iostat/iftop) |
| `hyprland_bar_disk_paths` | `- /` | Mount points the disk widget watches (the first entry feeds the disk script) |
| `hyprland_bar_enable_audio` | `true` | Volume widget on the bar (PipeWire/pulse; Nerd Font volume glyph, scroll changes volume, click mutes) |
| `hyprland_bar_enable_battery` | `false` | Battery widget on the bar — OFF by default (desktop hosts); enable on laptops via host_vars |
| `hyprland_bar_enable_failed_units` | `true` | Failed-systemd-units widget — always on; renders nothing while all units are healthy, appears only when a unit fails |
| `hyprland_bar_enable_updates` | `true` | Pending-updates widget — counts available package updates hourly, hidden while the system is up to date; click opens a terminal running the update (sudo prompt in-terminal — no polkit auth agent in the session) |
| `hyprland_bar_updates_command` | `c=$(dnf -q check-update 2>/dev/null \| awk 'NF>=3' \| wc -l); [ "$c" -gt 0 ] && printf '%s updates' "$c"` | Update-count command (Fedora/dnf default — Debian hosts override with an apt equivalent in host_vars) |
| `hyprland_bar_updates_click_command` | `kitty --class mps-updates sh -c 'sudo dnf update; echo --- DONE ---; read -p "press enter to close"'` | Terminal command spawned on updates-widget click (Fedora/dnf default — Debian hosts override with an apt equivalent in host_vars) |
| `hyprland_bar_enable_display` | `true` | Display-mode picker widget (TV glyph before the volume widget) — click opens the rofi two-step monitor/mode menu; modes apply via socket-dispatched hl.monitor() (runtime-only; needs rofi + jq) |
| `hyprland_bar_network_interface` | `enp6s0` | Network interface the bar's network script watches (HOST-SPECIFIC — override per host in host_vars) |
| `hyprland_bar_temperature_hwmon` | `/sys/class/hwmon/hwmon3/temp1_input` | hwmon temp file the bar's temperature script reads (HOST-SPECIFIC — hive's AMD k10temp sits at hwmon3 and the host has no /sys/class/thermal zones; override per host in host_vars) |
| `hyprland_bar_overlay_size` | `"2380 1000"` | Floating overlay window size for the hardware-widget click targets (htop/iostat/iftop) — sized so iostat's extended table fits one row; shrink per host_vars on smaller monitors |
| `hyprland_bar_pavu_size` | `"1800 1200"` | pavucontrol dropdown window size (SUPER+F1 scratchpad) |
| `hyprland_enable_wallpapers` | `true` | Per-workspace wallpapers — swww daemon + socket2 event listener applying the active workspace's image on every switch (qtile parity; container scenarios set false — the swww build needs cargo + wayland headers) |
| `hyprland_wallpapers_dir` | `/usr/share/images/desktop/wallpaper` | Directory holding the wallpaper images (deployed by the essentials role, not by this role) |
| `hyprland_wallpapers` | `[10 items]` | Workspace id -> wallpaper filename inside hyprland_wallpapers_dir (dark curated set, live-tuned on hive; images ship with the essentials role — this role maps filenames only) |
| `hyprland_wallpaper_default` | `wormhole.jpg` | Fallback wallpaper filename for workspaces not in the map (filename inside hyprland_wallpapers_dir) |
| `hyprland_wallpaper_transition_type` | `fade` | swww transition type on workspace switch (fade = bezier-eased crossfade; none = instant) |
| `hyprland_wallpaper_transition_duration` | `"0.75"` | swww transition duration in seconds (applies to the fade type) |
| `hyprland_wallpapers_repo` | `https://github.com/LGFae/swww` | git source for the per-user swww build (Fedora 45 packages no swww and upstream ships no binaries) |
| `hyprland_wallpapers_build_deps_fedora` | `[4 items]` | Build dependencies installed via the dnf CLI for the per-user swww build (RedHat) |
| `hyprland_wallpapers_build_deps_debian` | `[4 items]` | Build dependencies installed via apt for the per-user swww build (Debian) |
| `hyprland_bar_launchers` | `[8 items]` | Launcher icon row (qtile widget.Image parity) — real app icons rendered by waybar image# modules; icon paths verified on Fedora 45, Debian hosts override per launcher (firefox-esr.png, gedit accessories-text-editor.png); a leading ~/ in command expands to the user's home at deploy time |
| `hyprland_bar_color_bg` | `"transparent"` | Bar background — transparent by default (plain text, no glow); set an opaque rgba for a solid bar |
| `hyprland_bar_color_fg` | `"#5A6BC4"` | Default text color |
| `hyprland_bar_color_accent` | `"#7B8FDD"` | Accent color (workspace glyphs, hardware readouts, clock text) — light periwinkle, live-tuned for legibility over dark wallpapers |
| `hyprland_bar_color_urgent` | `"#934a1c"` | Urgent workspace background |
| `hyprland_bar_color_workspace_active` | `"#A8C2FF"` | Active/hover workspace GLYPH color (text, no background) — pale blue, a visible step above the idle periwinkle |
| `hyprland_bar_color_launcher_hover` | `"rgba(100, 160, 255, 0.25)"` | Launcher icon hover pill — translucent light blue (the user's final pick, visible on the transparent bar without a loud flash) |
| `hyprland_enable_input_rescan` | `true` | USB input rescue — deploy the hyprland-usb-rescan helper plus its sudoers drop-in and trigger it from the starter config autostart (inert unless hyprland_input_rescan_usb_ids is set) |
| `hyprland_input_rescan_usb_ids` | `[]` | USB devices (vendor:product) the helper unbinds/rebinds ~5s into every Hyprland session — the automated dock-cable replug |

## Dependencies

- `odem.os.user` (resolved lazily via the identity guard — see the
  collection conventions)

## Example usage

```yaml
- hosts: all
  roles:
    - odem.desktop.hyprland
```

## Role metadata

- **Min Ansible version**: `2.16.0`
- **License**: GPL-3.0-or-later
- **Platforms**: Debian (trixie), Fedora (45)

## Related files

- [`meta/main.yml`](meta/main.yml) — galaxy_info + role dependencies
- [`meta/argument_specs.yml`](meta/argument_specs.yml) — variable spec (the source of the variable table above)
- [`defaults/main.yml`](defaults/main.yml) — variable defaults (the source of the default values above)
