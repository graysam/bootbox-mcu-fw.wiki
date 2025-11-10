# DSP Control Roadmap

## Current State
- Bundles live under LittleFS `/dsp/<bundle>/` with `program.bin` (SigmaStudio self-boot image) and `interface.xml`.
- The interface XML describes every control (id, min/max/step, units, ADAU address/format, etc.). Firmware parses the file and exposes the schema via `/api/dsp/schema`; the web UI renders matching sliders/toggles dynamically.
- `/api/dsp/bundles` + `/api/dsp/action` allow selecting, renaming, deleting, pushing bundles, and saving/loading presets.
- `push_bundle` writes `program.bin` into the ADAU1701 EEPROM over I²C (`ADAU_EEPROM_I2C_ADDR` in `config.h`) and pulses reset so the codec selfboots the selected image.
- Live control changes stream over the WebSocket (`set_dsp`) and immediately update the mapped ADAU parameter addresses (5.23 fixed-point by default).

## Interface XML
```xml
<interface>
  <control id="master" label="Master Volume" type="slider" unit="dB"
           min="-60" max="12" step="0.5" default="-12" address="0x1180" bytes="4" format="fixed5.23" />
  <control id="mute" label="Mute" type="toggle" min="0" max="1" address="0x1190" bytes="1" format="u8" />
</interface>
```

- Supported `type`: `slider` (default) or `toggle`.
- `format`: `fixed5.23` (default), `u8`, `u16`, `u24`, `u32`, or `raw`. The firmware converts the UI float into the specified encoding before publishing it over I²C.
- `bytes` defaults to 4; set it explicitly for smaller registers (e.g., 1-byte toggles).

## Next Steps
- Extend the schema to describe grouped controls, enumerations, meters, and dependent logic.
- Add upload validation + checksum for SigmaStudio binaries to avoid corrupt bundles.
- Investigate auto-generating the interface XML directly from SigmaStudio exports in the helper tooling.
