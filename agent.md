# Agent Implementation Guide — CYD ESP32-2432S028R (ESPHome)

Technical handoff notes so any coding agent can continue editing this firmware cleanly and safely on the `cyd-320x240` branch.

## Hard Rules
1. **Never read, print, modify, or commit `secrets.yaml`.** It is gitignored (`/.esphome/` and `/secrets.yaml`).
2. Keep firmware changes in `config.yaml` unless asked to update docs.
3. Always verify with `esphome compile config.yaml` before flashing or committing.
4. For non-blocking uploads (no infinite log tail), use:
   ```bash
   # First USB flash:
   esphome upload --device /dev/ttyUSB0 config.yaml
   # Subsequent OTA:
   esphome upload --device <IP> config.yaml
   ```

## Hardware & Display Constraints
- **MCU:** ESP32 (`esp32dev`, `esp-idf` framework). Current build footprint: **RAM ~27.6%** (~50 KB / 181 KB), **Flash ~51.6%** (~947 KB / 1.84 MB).
- **Display:** 2.8" 240×320 ST7789 (`mipi_spi`, model `ESP32-2432S028-7789`, `buffer_size: 25%`, portrait `rotation: 180°`, `update_interval: 1s`).
  - Logical canvas is **240×320** (`x: 0..239`, `y: 0..319`).
  - Display SPI (`spi_display`): `GPIO14` CLK, `GPIO13` MOSI, `GPIO12` MISO (`ignore_strapping_warning: true`). CS (`GPIO15`) and DC (`GPIO02`) are provided by the `ESP32-2432S028-7789` model preset.
  - **Panel batch tweaks:** If colors appear inverted or red/blue swapped on a given CYD-2USB batch, toggle `invert_colors` (`false` ↔ `true`) or `color_order` (`BGR` ↔ `RGB`). Flip `rotation: 180°` to `0°` to invert portrait vertically.
- **Touchscreen:** XPT2046 on a **separate** SPI bus (`spi_touch`: `GPIO25` CLK, `GPIO32` MOSI, `GPIO39` MISO; `cs_pin: GPIO33`, `interrupt_pin: GPIO36`, `threshold: 400`).
- **Safe Area & Layout Grid (240×320 portrait, full screen visible):**
  - Outer frame: `it.rectangle(4, 4, 232, 312, id(color_dim))` (spans `x: 4..235`, `y: 4..315`).
  - Corner brackets: 8 amber lines (red during `qbt_alert`) at `(4,4)`, `(235,4)`, `(4,315)`, `(235,315)`, length `18 px`.
  - Header bar: `y = 11..30` (4×15 accent rect at `x = 11`, title at `x = 20, y = 12`, `node_id` right-aligned at `x = 228, y = 12`, divider at `y = 30`).
  - Content zone: `x = 11..228` (`218 px` wide), `y = 34..276` (`242 px` tall).
  - Footer: centered 3-pip page indicator (`4×4`) at `x = 110, 118, 126`, `y = 282`; divider at `y = 292`; centered `font_small` text at `(120, 297)`.
- **Backlight & LDR Auto-Brightness:** `GPIO21` (`ledc`, active high — **not** inverted on CYD). `light` (`backlight`) uses `gamma_correct: 1.8` and `restore_mode: ALWAYS_OFF` paired with `esphome.on_boot` (`priority: 250`) turning on `backlight` at `85%` (`transition_length: 0s`). Front LDR on `GPIO34` (`adc`, `attenuation: auto`, 5-sample moving average) maps `0.08 V` (bright) → `100%` to `0.50 V` (dark) → `25%` on a logarithmic curve with `1s` transitions and `3%` hysteresis whenever `auto_backlight` is ON and `backlight` is ON.
- **Onboard RGB LED:** Rear active-low RGB LED pins (`GPIO4`, `GPIO16`, `GPIO17`) are configured as inverted `gpio` outputs so `GPIOBinaryOutput::setup()` drives all three channels HIGH (off) at `setup_priority::HARDWARE`.

## Font Metrics & Custom Letter-Spacing Helper
ESPHome's `font:` YAML does not provide a letter-spacing/tracking option. **No ESPHome source code, libraries, or TTF font files are modified or patched** — the entire mechanism is self-contained C++ inside `config.yaml`'s `display:` lambda.

> **Important:** Always use `draw_txt(...)` / `draw_fmt(...)` instead of `it.printf(...)` / `it.print(...)` on all screens so letter spacing stays consistent. To tune tracking globally, edit the three values in `get_spacing()`.

- **`next_cp(const char *&p, char out[5])`**: Inline UTF-8 decoder (handles multi-byte glyphs like `°C`).
- **`get_spacing(font::Font *f)`**:
  - `font_small` (`Share Tech Mono` 13, `bpp: 4`): **`+1 px`**
  - `font_medium` (`Orbitron@500` 24, `bpp: 4`): **`+2 px`**
  - `font_clock` (`Orbitron@600` 56, `bpp: 4`, clock glyphs only): **`+3 px`**
- **`measure_txt(f, text, &min_x)`**: Returns exact pixel width including extra spacing (used for alignment and overflow fallback on IPv4 / long weather condition strings).
- **`draw_txt(x, y, f, col, align, text, bg = Color::BLACK)`**: Supports `TextAlign::TOP_LEFT`, `TextAlign::TOP_CENTER`, and `TextAlign::TOP_RIGHT`. Pass `bg` explicitly over non-black backgrounds (e.g., `id(color_red)` on the inverted blinking alert banner).
- **`draw_fmt(x, y, f, col, align, fmt, args...)`**: `snprintf` wrapper around `draw_txt`. Use `draw_txt` for plain strings without format specifiers to avoid `-Wformat` warnings.

### Measured Vertical Glyph Bounds
- **`font_small` (Share Tech Mono 13, `bpp: 4`):** ascent `12`, descent `4`. Uppercase letters sit at `y + 2..y + 12` (`10 px` tall).
- **`font_medium` (Orbitron@500 24, `bpp: 4`):** ascent `25`, descent `6`. Visible uppercase/digit pixels sit at **`y + 8..y + 25`** (`17 px` tall, 8 px top padding).

## Screen State Machine & Touch Control
- **Globals:**
  - `startup_screen` (`bool`, initial `true`): Set to `false` 5 s after WiFi connects (`wifi.on_connect`: stage 4 → 1 s → stage 5 → 4 s → `false`, also initializing `last_screen_switch_ms`).
  - `post_stage` (`int`, `0..5`): Incremented by `esphome.on_boot` (`1 → 2 → 3`) and `wifi.on_connect` (`4 → 5`).
  - `active_screen` (`int`, `0..2`): `0 = Atmos`, `1 = qBittorrent`, `2 = OMV`.
  - `last_screen_switch_ms` (`uint32_t`): Tracks last screen switch time for the 10-second `Auto` cycle (reset on touch tap and HA select change).
  - `last_touch_ms` (`uint32_t`): `400 ms` touch debounce guard against resistive bounce.
- **Screen Control:**
  - `select` (`display_screen_mode`, options: `Auto`, `Atmos`, `qBittorrent`, `OMV`, `restore_value: true`).
  - `interval` (`1s`): In `Auto` mode when `!startup_screen`, advances `active_screen = (active_screen + 1) % 3` once `millis() - last_screen_switch_ms >= 10000`.
  - **Touchscreen (`xpt2046` `on_touch`):** Advances to `next_screen = (active_screen + 1) % 3` (updating `active_screen` in `Auto` mode, or calling `display_screen_mode.make_call().set_option(...).perform()` when pinned) and triggers `component.update: disp` for immediate visual feedback.
  - **Alert Override:** `qbt_alert` forces `HIVE // QBIT` with red corner brackets and a blinking inverted red banner whenever `qbt_connection_status` is `FIREWALLED` or `DISCONNECTED`.
- **Dynamic Node ID:** `node_id` extracts the last IPv4 octet from `wifi_ip` and formats `"NODE-%02d"`, falling back to `"NODE---"`.

## Home Assistant Integration Quirks (This Instance)
1. **`NaN` Guard Mandatory:** Always check `s->has_state() && !std::isnan(s->state)` for numeric HA sensors.
2. **`select` API (ESPHome 2026.x):** Use `id(display_screen_mode).current_option()` (not `.state`).
3. **`TextAlign` Enum:** Compare directly against `TextAlign::TOP_LEFT`, `TextAlign::TOP_CENTER`, `TextAlign::TOP_RIGHT`.
4. **qBittorrent Entities:**
   - Download/upload speed report in **`MB/s`** (auto-scaled `< 1.0 MB/s` to `KB/s`).
   - Global ratio entity is **`sensor.qbittorrent_global_ratio`** (no `predsin_` prefix).
5. **OMV Glances Entities:**
   - Disk usage: `sensor.predsin_omv_home_vault_glances_conf_disk_usage` (`%`).
   - NIC RX/TX (`enx00e04c68023c`): report in **`Mbit/s`** (auto-scaled `< 1.0 Mbit/s` to `Kb/s`).
6. **Legacy Unused Sensors:** `forecast_tomorrow`, `forecast_day2`, `forecast_day3` remain defined under `sensor:` for parity with `main`.

## Checklist for Adding Another Screen
1. Confirm exact HA entity IDs and `unit_of_measurement` from HA Developer Tools → States.
2. Add internal `homeassistant` sensors under `sensor:` / `text_sensor:` in `config.yaml`.
3. Add the new option to `display_screen_mode` (`options:` and `on_value:` mapping to `active_screen = N`).
4. Update the modulo in `interval:` and `touchscreen.on_touch` (`(id(active_screen) + 1) % (N + 1)`), plus the `opts[]` array in `on_touch` and `draw_page_pips` count.
5. Add an `else if (id(active_screen) == N)` branch in the `display:` lambda reusing the shared 240×320 frame, header, `draw_txt`/`draw_fmt`, `!std::isnan(...)` checks, centered pips (`y = 282`), and `y = 292` / `y = 297` footer.
6. Validate with `esphome compile config.yaml` and check RAM/Flash usage and compiler warnings.
