# GeekMagic SmallTV Ultra — ESPHome (HIVE // ATMOS)

Custom ESPHome firmware for the **GeekMagic SmallTV Ultra** (ESP8266 / ESP-12F with a 240×240 ST7789V IPS TFT display), styled after the *Deus Ex: Human Revolution* HUD and **The Hive** club aesthetic.

## Hardware Overview
- **Device:** GeekMagic SmallTV Ultra
- **MCU:** ESP-12F (ESP8266, `esp12e` board in ESPHome)
- **Display:** 1.54" 240×240 ST7789V SPI (`GPIO14` CLK, `GPIO13` MOSI, `GPIO00` DC, `GPIO02` RST, `GPIO05` PWM backlight)
- **Enclosure Note:** The bottom few pixels of the display are clipped by the case bezel—keep UI elements within `y = 3` to `y = 228` (footer divider around `y = 210`, footer text around `y = 214`).

## Visual Aesthetic Guidelines
- **Theme:** *Deus Ex: Human Revolution* / Sarif Industries / The Hive club.
- **Color Palette:**
  - Background: Pure black (`color_black`, `0, 0, 0`)
  - Primary accent: Amber (`color_amber`, `255, 170, 35`)
  - Secondary / labels / dividers: Dim amber (`color_dim`, `110, 70, 20`)
  - Boot status OK: Green (`color_green`, `80, 220, 100`)
- **Typography:**
  - `font_clock`: `gfonts://Orbitron@600` (size `56`)
  - `font_medium`: `gfonts://Orbitron@500` (size `24`)
  - `font_small`: `gfonts://Share Tech Mono` (size `12`)
- **UI Conventions:**
  - Chamfered/bracketed corner lines in amber.
  - Uppercase technical labels (e.g., `HIVE // ATMOS`, `NODE-01`, `[ EXT.TEMP ]`, `SARIF // LOCAL TELEMETRY`).
  - **Clock:** Time only (no date). Hours are right-aligned left of center, minutes are left-aligned right of center, and the colon blinks at center so digits never shift.
  - **Weather:** Whole-degree rounded temperature (`%.0f°C`) and uppercase condition text (`RAINY`, `CLOUDY`, etc.).

## Home Assistant Entities
- Time: `homeassistant` time platform (`ha_time`)
- Outdoor Temperature: `sensor.40_b7_fc_0a_dd_cf_ddcf_temperature`
- Weather Condition: `weather.forecast_home`

## Development & CLI Agent Workflow
When editing this project with **Gemini CLI** (or another coding agent):
1. Edit **only** `config.yaml` (primarily the `display:` lambda and `font:` sections unless instructed otherwise).
2. **Never** read, print, modify, or commit `secrets.yaml`.
3. Validate changes with:
   ```bash
   esphome compile config.yaml
   ```
4. Upload over-the-air (OTA) when ready:
   ```bash
   esphome run config.yaml
   ```