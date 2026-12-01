# Omarchy customizations

This folder contains personal Omarchy configuration and system settings. The
`home/` tree maps to `~/`, and the `system/` tree maps to `/`.

## Hyprland

- `home/.config/hypr/input.lua` selects the Spanish keyboard layout and restores normal Caps Lock behavior.
- `home/.config/hypr/hyprland.lua` loads Omarchy defaults and adds the personal override directory to `PATH`, allowing the custom screensaver command to take precedence.
- `home/.config/hypr/bindings.lua` adds SUPER+CTRL+ALT+M to blank the monitors with DPMS, since powering them off has frozen the NVIDIA system.
- `home/.config/hypr/bindings.lua` also rebinds SUPER+1 to SUPER+0 so both monitors (DP-2 and DP-3) switch to that workspace together, like one desktop. Focus returns to the monitor you were on, and a monitor that is not connected is skipped.
- `home/.config/hypr/monitors.lua` places the ultrawide (DP-2) on the left and the 4K monitor (DP-3) in portrait on the right.

## Bar

- `home/.config/omarchy/shell.json` holds the bar layout and widget settings. LibrePods and Solaar are hidden from the tray.
- `home/.config/omarchy/plugins/anso.tray` is a clone of Omarchy's tray that shows every icon that is not hidden.
- `home/.config/omarchy/themed/shell.toml.tpl` sets the bar opacity to 0.85.
- The stats widget is in [anso-omarchy-navbar](https://github.com/ansonysgithub/anso-omarchy-navbar), and the login screen is in [anso-omarchy-login](https://github.com/ansonysgithub/anso-omarchy-login).

## Desktop layout

- `home/.local/bin/anso-jobs-desktop` opens the AnsoJobs workspace layout.

## Screensaver

- `home/.local/share/omarchy-overrides/omarchy-screensaver` overrides the Omarchy screensaver with Matrix rain.

## Logitech mouse battery source

- `home/.local/bin/anso-logitech-battery` prints the G703 battery as JSON: `battery_percent`, `status` (`charging`, `discharging`, `full`, `not charging`, `error` or `unknown`), `charging` (true while the battery reports charging), `plugged_in` (true while the mouse is on external power from any source, such as a charger, a monitor's USB port or this computer, even once the battery is full), `voltage_mv` and `source`.
- It reads the kernel's HID++ battery (`/sys/class/power_supply/hidpp_battery_*`) first, which is instant and needs no extra software, and falls back to `solaar show` when the kernel has no reading. A mouse that is switched off reports as unavailable instead of keeping its last value.
- It prints `null` and `unavailable` with a nonzero exit code when there is no usable reading, so a bar widget can hide the indicator instead of displaying stale data. A kernel reading is cheap enough to poll every 15 seconds.

## Ultrawide audio

- `home/.local/bin/ultrawide-audio` keeps audio on the Samsung SE790C. NVIDIA renumbers its HDMI/DP outputs when monitors change, so the script checks every 5 seconds which output carries the SE790C. When it moves, the script switches the default to it, unless the default is a non-NVIDIA device such as a headset.
- The monitor name and the sound card address are set at the top of the script; change them if the hardware changes.

## Devices

- `home/.local/share/omarchy-overrides/ddcutil` blocks DDC scans that preceded a hard freeze. It also disables brightness control on external monitors.
- `home/.config/wireplumber/wireplumber.conf.d/` holds the Yeti Nano microphone fix, the NVIDIA ultrawide rule and the KEF LSX no-suspend fix. The NVIDIA rule uses the profile set in `home/.config/alsa-card-profile/`.
- `home/.config/autostart/librepods.desktop` starts LibrePods hidden at login.

## User service

- `home/.config/systemd/user/voxtype.service` runs the Voxtype push-to-talk voice-to-text daemon during the graphical session.
- `home/.config/systemd/user/solaar.service` starts Solaar in the background during the graphical session so Logitech receiver data is available to the battery command.
- Install Solaar with `omarchy pkg add solaar`, copy the service into `~/.config/systemd/user/`, then run `systemctl --user enable --now solaar.service`.
- `home/.config/systemd/user/ultrawide-audio.service` runs the ultrawide audio script. Copy both files into place, then run `systemctl --user enable --now ultrawide-audio.service`.
- `home/.config/systemd/user/wayvnc.service` starts VNC on HDMI-A-1. Its config, password and key are not included.

## System settings

- `system/etc/sysctl.d/99-freeze-recovery.conf` enables SysRq and configures automatic recovery after a soft lockup or kernel panic.
- `system/etc/systemd/journald.conf.d/sync.conf` makes journald sync its data every 15 seconds.


## Computer Hardware

- Motherboard: Gigabyte H110M-H
- CPU: Intel Core i7-7700 (4 cores / 8 threads, 3.6 GHz)
- GPU: NVIDIA GeForce GTX 1070 8 GB
- RAM: 32 GB
- Storage:
  - 480 GB Gigabyte SATA SSD: system (LUKS + btrfs) and `/boot`
  - 1 TB T-Force SATA SSD: `/mnt/games` (NTFS), including Jellyfin media
- Main monitor: Samsung 34" 21:9 (SE790C), 3440 × 1440 60 Hz, DisplayPort
- Second monitor: Samsung 32" U32J59x, 3840 × 2160 60 Hz, DisplayPort, portrait (9:16) at 1.5× scale
- HDMI: headless dummy plug for wayvnc remote access (reports itself as an AOC 28E850, 1920 × 1080)
- Network: Realtek RTL8111 Gigabit Ethernet
- Bluetooth: Broadcom BCM20702A0 USB adapter
- Keyboard: Ducky One 3 RGB
- Mouse: Logitech G703 LIGHTSPEED (HERO), via the LIGHTSPEED USB receiver
- Mousepad: Apple MagicPad
- Camera: Logitech Brio 500
- Headset: Corsair Virtuoso RGB Wireless SE
- Speakers: KEF LSX
- Microphone: Blue Yeti Nano
- UPS: 1500VA
