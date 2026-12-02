# Install

## The unpacked extension (what is in this ZIP)

1. Unzip `recsuite-v1.0.0.zip` anywhere you keep tools.
2. Open `chrome://extensions`.
3. Turn on **Developer mode** (top right).
4. Press **Load unpacked** and select the `extension` folder from the ZIP.
5. Pin RecSuite to the toolbar (puzzle-piece icon → pin).

Requirements: Chrome 116 or newer, or any Chromium browser based on it (Edge, Brave, Arc, Opera, Vivaldi).
Firefox and Safari are not supported: they do not implement the same extension APIs.

## Updating

Replace the folder with the new one and press **Reload** on `chrome://extensions`. Recorded steps live in the
browser session and are not part of the update; licence activation is kept.

## Uninstalling

`chrome://extensions` → **Remove**. Everything RecSuite stored (settings, licence, recorded steps) is deleted
with the extension.

## If the extension does not appear

- Check the folder: it must be the one containing `manifest.json` (i.e. `extension/`, not the ZIP root).
- Errors at load time are shown as a red **Errors** button on the extension card — open it and read the message.
- `chrome://extensions` refuses folders with a manifest that has syntax errors; the console shows the line.
