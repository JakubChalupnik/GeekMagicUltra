# CYD (ESP32-2432S028R) — ESPHome (HIVE HUD)

Custom ESPHome firmware for the **Cheap Yellow Display (CYD / ESP32-2432S028R 2-USB)** (ESP32 with a 2.8" 320×240 ST7789 TFT display and XPT2046 resistive touchscreen), styled after the *Deus Ex: Human Revolution* HUD and **The Hive** club aesthetic.

## Hardware Overview
- **Device:** ESP32-2432S028R (2-USB: USB-C + Micro-USB, ST7789 variant)
- **MCU:** ESP-WROOM-32 (`esp32dev`, ESP-IDF framework)
- **Display:** 2.8" 240×320 ST7789 SPI (`mipi_spi`, model `ESP32-2432S028-7789`, portrait `rotation: 180°`)
  - Display SPI (`spi_display`): `GPIO14` CLK, `GPIO13` MOSI, `GPIO12` MISO, `GPIO15` CS, `GPIO02` DC
- **Touchscreen:** XPT2046 resistive touch on dedicated SPI bus (`spi_touch`)
  - `GPIO25` CLK, `GPIO32` MOSI, `GPIO39` MISO, `GPIO33` CS, `GPIO36` IRQ
- **Backlight & Ambient Light:** `GPIO21` (`ledc` PWM, active high, `gamma_correct: 1.8`) paired with the front-facing LDR optoresistor on `GPIO34` (`adc`, `attenuation: auto`). Boots directly to **85%** brightness (`transition_length: 0s`), then smoothly adapts between **25%** (dark) and **100%** (bright) while the Home Assistant **Auto Backlight** switch is ON (and leaves the backlight off if turned off manually).
- **Onboard RGB LED:** Disabled at hardware boot priority (`GPIO4` R, `GPIO16` G, `GPIO17` B driven HIGH / active-low OFF).

## Screens & Navigation
After the boot POST sequence completes, the display cycles every **10 seconds** (in `Auto` mode), can be cycled immediately by **tapping the touchscreen**, and can also be pinned to a specific screen via the Home Assistant **Display Screen** `select` entity (`Auto`, `Atmos`, `qBittorrent`, `OMV`):

- **Touchscreen tap behavior:** Debounced (`400 ms`). In `Auto` mode, tapping advances to the next screen and resets the 10-second auto-cycle timer. When pinned to a specific screen, tapping cycles to the next screen and updates the Home Assistant `Display Screen` select entity to match.

1. **`HIVE // POST`** *(startup screen)*
   - `SYS.BOOT` header with live percentage and progress bar across 5 boot stages (`POWER ON`, `ESP32 CORE`, `ST7789 DISPLAY`, `WIFI UPLINK`, `SYSTEM READY`).
   - Displays the device's IPv4 address (`[ NET.IP ]`) and firmware version (`SARIF // FW`).
2. **`HIVE // ATMOS`** *(clock & weather)*
   - Fixed-position time only (no date): hours right-aligned left of center, minutes left-aligned right of center, blinking colon at center so digits never shift (shows `--:--` in dim amber until time syncs).
   - Whole-degree outdoor temperature (`[ EXT.TEMP ]`, `%.0f°C`) above a full-width `[ CONDITION ]` row underneath for long uppercase weather statuses (`PARTLYCLOUDY`, `LIGHTNING-RAINY`, etc.).
3. **`HIVE // QBIT`** *(qBittorrent monitor)*
   - Connection status (`CONNECTED` in amber) and transfer status (`IDLE`, `SEEDING`, `DOWNLOADING`, `UP / DOWN`).
   - **Alert override:** When `connection_status` is `firewalled` or `disconnected`, the display automatically force-switches to `HIVE // QBIT` with red corner brackets and a blinking inverted red `FIREWALLED` / `OFFLINE` banner until connectivity recovers.
   - `[ DOWN ]` / `[ UP ]` transfer speeds (auto-scaled `KB/s` ↔ `MB/s`), `[ ACTIVE ]` + `/ total` torrent count, and `[ RATIO ]`.
4. **`HIVE // OMV`** *(OpenMediaVault Glances monitor)*
   - `[ SYS.LOAD ]` horizontal progress bars and percentages for `CPU`, `MEM`, and `DISK`.
   - `[ NET.I/O ]` throughput for `[ RX ]` and `[ TX ]` (auto-scaled `Kb/s` ↔ `Mb/s`).

## Visual Aesthetic Guidelines
- **Theme:** *Deus Ex: Human Revolution* / Sarif Industries / The Hive club.
- **Color Palette:**
  - Background: Pure black (`color_black`, `0, 0, 0`)
  - Primary accent: Amber (`color_amber`, `255, 170, 35`)
  - Secondary / labels / dividers: Dim amber (`color_dim`, `110, 70, 20`)
  - Boot status OK: Green (`color_green`, `70, 225, 35`)
  - Alert / error (`FIREWALLED` / `OFFLINE`): Red (`color_red`, `255, 55, 45`)
- **Typography & Letter Spacing:**
  - `font_clock`: `gfonts://Orbitron@600` (size `56`, `bpp: 4`, `+3 px` letter spacing)
  - `font_medium`: `gfonts://Orbitron@500` (size `24`, `bpp: 4`, `+2 px` letter spacing)
  - `font_small`: `gfonts://Share Tech Mono` (size `13`, `bpp: 4`, `+1 px` letter spacing)
- **UI Conventions:**
  - Shared outer dim frame (`232×312` with 4 px margin on all sides) with amber Sarif corner brackets (red during active qBittorrent alerts).
  - Consistent header bar (`HIVE // <SCREEN>` on the left, dynamic `NODE-<last IPv4 octet>` on the right), centered 3-pip page indicator above the footer divider, and centered `SARIF // ...` footer.
  - Uppercase technical bracketed labels (`[ BOOT.SEQ ]`, `[ EXT.TEMP ]`, `[ CONDITION ]`, `[ XFER.RATE ]`, `[ SYS.LOAD ]`, `[ NET.I/O ]`).

## Home Assistant Entities
### Subscribed (from Home Assistant)
- **Time & Weather (`HIVE // ATMOS`):**
  - `ha_time` (`homeassistant` time platform)
  - `sensor.40_b7_fc_0a_dd_cf_ddcf_temperature`
  - `weather.forecast_home`
- **qBittorrent (`HIVE // QBIT`):**
  - `sensor.predsin_qbittorrent_connection_status`
  - `sensor.predsin_qbittorrent_status`
  - `sensor.predsin_qbittorrent_download_speed` (`MB/s`)
  - `sensor.predsin_qbittorrent_upload_speed` (`MB/s`)
  - `sensor.predsin_qbittorrent_active_torrents`
  - `sensor.predsin_qbittorrent_all_torrents`
  - `sensor.qbittorrent_global_ratio`
- **OMV Glances (`HIVE // OMV`):**
  - `sensor.predsin_omv_home_vault_cpu_usage` (`%`)
  - `sensor.predsin_omv_home_vault_memory_usage` (`%`)
  - `sensor.predsin_omv_home_vault_glances_conf_disk_usage` (`%`)
  - `sensor.predsin_omv_home_vault_enx00e04c68023c_rx` (`Mbit/s`)
  - `sensor.predsin_omv_home_vault_enx00e04c68023c_tx` (`Mbit/s`)

### Exposed (to Home Assistant)
- `light`: **Backlight** (`backlight`)
- `switch`: **Auto Backlight** (`auto_backlight`, default `ON`)
- `sensor`: **Ambient Light Voltage** (`ldr_voltage`, `GPIO34`)
- `select`: **Display Screen** (`display_screen_mode`: `Auto`, `Atmos`, `qBittorrent`, `OMV`)

## Development & CLI Agent Workflow
For detailed implementation notes, glyph metrics, and ESPHome quirks, see [agent.md](agent.md).

1. Edit **only** `config.yaml` unless instructed otherwise.
2. **Never** read, print, modify, or commit `secrets.yaml`.
3. Validate changes with:
   ```bash
   esphome compile config.yaml
   ```
4. Initial USB flash (first time on CYD):
   ```bash
   esphome upload --device /dev/ttyUSB0 config.yaml
   ```
5. Subsequent over-the-air (OTA) uploads:
   ```bash
   esphome upload --device <DEVICE_IP> config.yaml
   # or compile + upload + stream logs:
   esphome run config.yaml
   ```
