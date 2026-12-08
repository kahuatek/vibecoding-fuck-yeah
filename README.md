# Minimal sheet-driven map

The sheets hold all the data and do all the calculations. This page only reads them and draws them.

## Setup
1. Upload `Viegris_Mini.xlsx` to Google Drive and open it with Google Sheets. Then **Share → Anyone with the link → Viewer**.
2. In Google Cloud Console, create an API key and enable the **Google Sheets API** for it. Restrict the key to `https://<you>.github.io/*`.
3. Put the spreadsheet ID (the long part of the sheet URL) and the key into `config.js`.
4. Push this folder to a repo and turn on **GitHub Pages** for it.

## The tabs
- **Main**: key / value settings. `cities` and `mapmodes` name the tabs to use, `heightmap` is the TIFF the height readout comes from, and `height_unit` is the label shown after heights.
- **Mapmodes**: one row per button, with a name and an image path. PNG, JPG or TIFF all work (a TIFF is shown in greyscale). Paths are relative to this site, or a full URL.
- **Cities**: one row per pin. `X`/`Y` are pixel positions on the map image, and `Window` names the tab to open on click. Add any columns you like, including formulas.
- **City Window**: paint it like a UI. Any `{Column}` in a cell is replaced with that city's value. `{_height}` is the map height at the pin.

Any tab can be a window: point a city's `Window` cell at it.
