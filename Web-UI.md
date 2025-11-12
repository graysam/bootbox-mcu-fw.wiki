# Web UI

## Structure
- Single-page dashboard served from LittleFS (`data/index.html` + `app.js`).
- Tabs: Cooling, DSP, System (logs, uploads, calibration tools).

## Behaviors
- Reliable WS messaging with acks + dirty-state guarding UI widgets.
- DSP tab:
  - Bundle manager lists `/dsp/<bundle>/` contents, supports activate/push/rename/delete, and uploads `program.bin`/`interface.xml` pairs.
  - Controls render directly from the uploaded XML schema (slider/toggle). Values stream over the WebSocket via `set_dsp`.
  - Presets display as chips per bundle; actions call `/api/dsp/action` (`save_preset`, `load_preset`, `delete_preset`).
  - Hardware status badge reflects the ADAU transport (ready/offline/error) so pushes/control writes can warn the user if the codec is unreachable.
- Thermistor calibration card orchestrates `/api/therm/calibration` calls, updates the table, and tracks sessions.

## TODO
- review responsive layouts for possible in-car displays driven by the ESP32 (resources allowing), or by a separate device in-dash accessing the same HTML UI and displayed on 4-10" touch displays.
- Add minor accessibility notes (keyboard/ARIA).
- Add visual grouping/headers for complex DSP layouts.
- review integration with Desktop layout generator UI to confirm efficient resource use, effectiveness, consistency of data structures, and error handling on UI import.
- implement visually-appealing but lightweight metering modules such as 'LED' bar graph, VU-meter (moving pin style, but modern design), and other feedback UI components like LCD HUD, Lights (with pre-defined and well-considered behaviours and colours to choose from), etc.
-make modules reorderablel, collapsible and resizeable in the currently loaded UI; 5-step undo history (stored browser-side); auto-save to the UI file to persist changes without manual saving.
- implement preset saving (parameter sets) on a whole-parameter-set level so user can get all the parameters to his liking and save it under some arbitrary name to a file on LittleFS (XML or JSON file stored in a file alongside the UI and DSP binary files it applies to; file contains all saved presets and an identifier to ensure it is only loaded with the correct UI and binary). Presets are accessed via drop-down menu which lists all saved presets; user selects desired preset and click the adjacent 'load' button to apply. an adjacent 'save' button prompts the user (in a modal-type popover) to enter a preset name (defaults to the name of the last-loaded preset) to save the settings to, and the user can then choose to save or cancel. Entering an existing name will require overwrite confirmation from user upon saving. An 'edit' button also adjacent the drop-down menu brings up a modal listing again all presets - clicking a preset name allows the user to rename that preset (validation fails if chosen new name exists), and clicking the 'x' to the right of each preset name prompts for confirmation to delete that preset. dropdown and associated buttons are of a design with minimal margin and padding such that they make up a distinct block group, without consuming excessive real estate in the UI.
- implement A/B comparison (user clicks 'activate A/B'-> current params in block are copied to 'B', user can then toggle between and make changes to two independent versions of the parameters in the block with a single button -> user clicks 'Accept [x]' (x = either A or B; corresponds to which is currently active and on-screen. the 'Activate A/B' button becomes the'Accept <b>A</b>'/Accept<b>B</b>' button when the A/B mode is active. module background or border is highlighted in a contrasting colour to visually identify the mode is active).

- 