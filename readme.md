# GeekMagic SmallTV Ultra — ESPHome (HIVE HUD)

Custom ESPHome firmware for the **GeekMagic SmallTV Ultra** (ESP8266 / ESP-12F with a 240×240 ST7789V IPS TFT display), styled after the *Deus Ex: Human Revolution* HUD and **The Hive** club aesthetic.

## Hardware Overview
- **Device:** GeekMagic SmallTV Ultra
- **MCU:** ESP-12F (ESP8266, `esp12e` board in ESPHome)
- **Display:** 1.54" 240×240 ST7789V SPI (`GPIO14` CLK, `GPIO13` MOSI, `GPIO00` DC, `GPIO02` RST, `GPIO05` PWM backlight)
- **Backlight:** Boots directly to **40%** brightness (`transition_length: 0s`) and remains controllable via the Home Assistant `Backlight` light entity.
- **Enclosure Note:** The bottom few pixels of the display are clipped by the case bezel—keep UI elements within `y = 3` to `y = 228` (footer divider at `y = 210`, footer text at `y = 214`).

## Screens & Navigation
After the boot POST sequence completes, the display cycles every **10 seconds** (in `Auto` mode) and can also be pinned to a specific screen via the Home Assistant **Display Screen** `select` entity (`Auto`, `Atmos`, `qBittorrent`, `OMV`):

1. **`HIVE // POST`** *(startup screen)*
   - `SYS.BOOT` header with live percentage and progress bar across 5 boot stages (`POWER ON`, `ESP8266 CORE`, `ST7789V DISPLAY`, `WIFI UPLINK`, `SYSTEM READY`).
   - Displays the device's IPv4 address (`[ NET.IP ]`) and firmware version (`SARIF // FW`).
2. **`HIVE // ATMOS`** *(clock & weather)*
   - Fixed-position time only (no date): hours right-aligned left of center, minutes left-aligned right of center, blinking colon at center so digits never shift.
   - Whole-degree outdoor temperature (`%.0f°C`) and uppercase weather condition (`RAINY`, `CLOUDY`, etc.).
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
  - Boot status OK: Green (`color_green`, `80, 220, 100`)
  - Alert / error (`FIREWALLED` / `OFFLINE`): Red (`color_red`, `255, 55, 45`)
- **Typography & Letter Spacing:**
  - `font_clock`: `gfonts://Orbitron@600` (size `56`, `+3 px` letter spacing)
  - `font_medium`: `gfonts://Orbitron@500` (size `24`, `+2 px` letter spacing)
  - `font_small`: `gfonts://Share Tech Mono` (size `12`, `+1 px` letter spacing)
- **UI Conventions:**
  - Shared outer dim frame with amber Sarif corner brackets (red during active qBittorrent alerts).
  - Consistent header bar (`HIVE // <SCREEN>` on the left, dynamic `NODE-<last IPv4 octet>` on the right) and centered `SARIF // ...` footer.
  - Uppercase technical bracketed labels (`[ BOOT.SEQ ]`, `[ EXT.TEMP ]`, `[ XFER.RATE ]`, `[ SYS.LOAD ]`, `[ NET.I/O ]`).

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
- `select`: **Display Screen** (`display_screen_mode`: `Auto`, `Atmos`, `qBittorrent`, `OMV`)

## Development & CLI Agent Workflow
For detailed implementation notes, glyph metrics, and ESPHome quirks, see [agent.md](agent.md).

1. Edit **only** `config.yaml` unless instructed otherwise.
2. **Never** read, print, modify, or commit `secrets.yaml`.
3. Validate changes with:
   ```bash
   esphome compile config.yaml
   ```
4. Upload over-the-air (OTA) when ready:
   ```bash
   esphome upload --device <DEVICE_IP> config.yaml
   # or compile + upload + stream logs:
   esphome run config.yaml
   ```
