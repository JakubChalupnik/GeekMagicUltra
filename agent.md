# Agent Implementation Guide — GeekMagic SmallTV Ultra (ESPHome)

Technical handoff notes so any coding agent can continue editing this firmware cleanly and safely.

## Hard Rules
1. **Never read, print, modify, or commit `secrets.yaml`.** It is gitignored (`/.esphome/` and `/secrets.yaml`).
2. Keep firmware changes in `config.yaml` unless asked to update docs.
3. Always verify with `esphome compile config.yaml` before OTA or committing.
4. For non-blocking OTA uploads (no infinite log tail), use:
   ```bash
   esphome upload --device <IP> config.yaml
   # or: esphome run --no-logs --device <IP> config.yaml
   ```
   *(mDNS `geek-magic-ultra.local` can occasionally resolve to a stale IP; passing `--device 192.168.2.165` or the device's current IP is more reliable.)*

## Hardware & Display Constraints
- **MCU:** ESP8266 (`esp12e`), tight RAM/Flash budget. Current build footprint: **RAM ~41.6%** (~34 KB / 82 KB), **Flash ~47.5%** (~496 KB / 1.04 MB). Avoid adding extra fonts unless necessary.
- **Display:** 240×240 ST7789V (`mipi_spi`, `buffer_size: 12.5%`, `update_interval: 1s`).
- **Safe Area:** Enclosure clips the bottom edge below `y = 228`.
  - Outer frame: `it.rectangle(3, 3, 234, 228, id(color_dim))` (spans `x: 3..236`, `y: 3..230`).
  - Corner brackets: 8 amber lines (red during `qbt_alert`) at `(3,3)`, `(237,3)`, `(3,230)`, `(237,230)`, length `17 px`.
  - Header bar: `y = 10..28` (4×14 accent rect at `x = 10`, title at `x = 18, y = 11`, `node_id` right-aligned at `x = 228, y = 11`, divider at `y = 28`).
  - Content zone: `y = 32..206`.
  - Footer: divider at `y = 210`, centered `font_small` text at `y = 214` (visible pixels `215..226`).
- **Backlight Boot Behavior:** `light` (`backlight`) uses `restore_mode: ALWAYS_OFF` paired with an `esphome.on_boot` action (`priority: 250`) calling `light.turn_on` with `brightness: 40%` and `transition_length: 0s`. This prevents a brief 100% flash on power-up while keeping Home Assistant brightness control intact.

## Font Metrics & Custom Letter-Spacing Helper
ESPHome's `font:` YAML does not provide a letter-spacing/tracking option. **No ESPHome source code, libraries, or TTF font files are modified or patched** — the entire mechanism is self-contained C++ inside `config.yaml`'s `display:` lambda, so it reproduces identically on any machine or after ESPHome upgrades.

> **Important:** Always use `draw_txt(...)` / `draw_fmt(...)` instead of `it.printf(...)` / `it.print(...)` on all screens so letter spacing stays consistent. To tune tracking globally, edit the three values in `get_spacing()`.

The `display:` lambda implements glyph-by-glyph rendering using ESPHome's public `Font::find_glyph()` and `Font::print()` APIs:

- **`next_cp(const char *&p, char out[5])`**: Inline UTF-8 decoder (handles multi-byte glyphs like `°C` without depending on internal ESPHome headers).
- **`get_spacing(font::Font *f)`**:
  - `font_small` (`Share Tech Mono` 12): **`+1 px`**
  - `font_medium` (`Orbitron@500` 24): **`+2 px`**
  - `font_clock` (`Orbitron@600` 56): **`+3 px`**
- **`measure_txt(f, text, &min_x)`**: Returns exact pixel width including extra spacing (used for alignment and for fitting long IPv4 strings on the POST screen).
- **`draw_txt(x, y, f, col, align, text, bg = Color::BLACK)`**: Supports `TextAlign::TOP_LEFT`, `TextAlign::TOP_CENTER`, and `TextAlign::TOP_RIGHT`. Pass `bg` explicitly when drawing over non-black backgrounds (e.g., `id(color_red)` on the inverted blinking alert banner) so anti-aliased pixels blend cleanly.
- **`draw_fmt(x, y, f, col, align, fmt, args...)`**: `snprintf` wrapper around `draw_txt`. Use `draw_txt` for plain strings without format specifiers to avoid `-Wformat` warnings.

### Measured Vertical Glyph Bounds (from cached TTFs in `.esphome/font/`)
Knowing exact top/bottom offsets prevents clipping and keeps status pips / dividers visually centered:
- **`font_small` (Share Tech Mono 12):** ascent `11`, descent `3`.
  - Uppercase letters sit at `y + 3` to `y + 11` (8 px tall). Brackets `[ ]` and `/` span `y + 1` to `y + 12` (11 px tall).
  - Status pips on POST (`filled_rectangle(12, y + 3, 3, 8, ...)`) align flush with uppercase letters.
- **`font_medium` (Orbitron@500 24):** ascent `25`, descent `6`.
  - Visible uppercase/digit pixels sit at **`y + 8` to `y + 25`** (17 px tall, with 8 px of empty top padding!). Account for this when computing gaps below labels and above dividers.

## Screen State Machine & Dynamic Header
- **Globals:**
  - `startup_screen` (`bool`, initial `true`): Set to `false` 5 s after WiFi connects (`wifi.on_connect`: stage 4 → 1 s → stage 5 → 4 s → `false`).
  - `post_stage` (`int`, `0..5`): Incremented by `esphome.on_boot` (`1 → 2 → 3`) and `wifi.on_connect` (`4 → 5`).
  - `active_screen` (`int`, `0..2`): `0 = Atmos`, `1 = qBittorrent`, `2 = OMV`.
- **Screen Control:**
  - `select` (`display_screen_mode`, options: `Auto`, `Atmos`, `qBittorrent`, `OMV`, `restore_value: true`).
  - `interval` (`10s`): Advances `active_screen = (active_screen + 1) % 3` when `!startup_screen && display_screen_mode.current_option() == "Auto"`.
  - **Alert Override:** `qbt_alert` is true when `!startup_screen` and `qbt_connection_status` (uppercased) is `FIREWALLED` or `DISCONNECTED`. When active, the display renders the `HIVE // QBIT` branch regardless of `active_screen`, turns corner brackets/header red, flashes an inverted red banner every second (`(millis() / 1000) % 2`), and reverts automatically once `CONNECTED`.
- **Dynamic Node ID:** `node_id` extracts the last IPv4 octet from `wifi_ip` and formats `"NODE-%02d"` (e.g., `NODE-165`, `NODE-05`), falling back to `"NODE---"` while disconnected.

## Home Assistant Integration Quirks (This Instance)
1. **`NaN` Guard Mandatory:** In ESPHome, `homeassistant` numeric sensors publish `NAN` when HA sends `unavailable`/`unknown`, and `has_state()` can still return `true`. Always check `s->has_state() && !std::isnan(s->state)`.
2. **`select` API (ESPHome 2026.x):** Use `id(display_screen_mode).current_option()` (not `.state`).
3. **`TextAlign` Enum:** `TextAlign::HORIZONTAL_ALIGNMENT` does not exist in ESPHome 2026.12; compare directly against `TextAlign::TOP_LEFT`, `TextAlign::TOP_CENTER`, `TextAlign::TOP_RIGHT`.
4. **qBittorrent Entities:**
   - `sensor.predsin_qbittorrent_download_speed` and `upload_speed` report in **`MB/s`** (not `kB/s`). Formatter scales `< 1.0 MB/s` to `KB/s` (`mb * 1000`), `1..99.9` to `%.1f MB/s`, `>= 100` to `%.0f MB/s`.
   - Global ratio entity is **`sensor.qbittorrent_global_ratio`** (no `predsin_` prefix because it was enabled later in HA).
   - `CONNECTED` uses amber (`color_amber`); red (`color_red`) is reserved for `FIREWALLED` / `OFFLINE` alerts.
5. **OMV Glances Entities:**
   - Disk usage entity: `sensor.predsin_omv_home_vault_glances_conf_disk_usage` (`%`).
   - NIC RX/TX entities (`enx00e04c68023c`): report in **`Mbit/s`**; formatter scales `< 1.0 Mbit/s` to `Kb/s` and `>= 1.0` to `Mb/s`.
   - HDD temperature is not exposed by Glances on this host.
6. **Legacy Unused Sensors:** `forecast_tomorrow`, `forecast_day2`, `forecast_day3` remain defined under `sensor:` in `config.yaml` from an earlier layout iteration and are currently unused by the display lambda.

## Checklist for Adding Another Screen
1. Confirm exact HA entity IDs and `unit_of_measurement` from HA Developer Tools → States before coding.
2. Add internal `homeassistant` sensors under `sensor:` / `text_sensor:` in `config.yaml`.
3. Add the new option to `display_screen_mode` (`options:` and `on_value:` mapping to `active_screen = N`).
4. Update the modulo in `interval:` (`(id(active_screen) + 1) % (N + 1)`).
5. Add an `else if (id(active_screen) == N)` branch in the `display:` lambda reusing the shared header (`HIVE // <NAME>`, `node_id`), `draw_txt`/`draw_fmt`, `!std::isnan(...)` checks, and `y = 210` / `y = 214` footer.
6. Validate with `esphome compile config.yaml` and check RAM/Flash usage and compiler warnings.
