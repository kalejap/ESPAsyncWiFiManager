## Why

The OTA update page mixes two distinct workflows — local file upload and remote server check — in a single scrollable page separated only by a `<hr>`. This makes the interface cluttered and harder to use on small mobile screens. Splitting the two workflows into labelled tabs gives each its own clear context while keeping both accessible from one URL.

## What Changes

- `ota.html` is restructured to include a two-tab UI: **Local** tab (file select, validate, upload) and **Remote** tab (URL input, check, download).
- The **Back** button is moved outside the tab widget so it is always visible regardless of which tab is active.
- `ota_remote.html` is removed — its content is now the Remote tab inside `ota.html`.
- `ota.js` and `ota-remote.js` are updated to target the new element IDs/structure introduced by the tab layout.
- During local file reading and processing (MD5 computation, metadata extraction) a spinning-wheel indicator replaces any existing loading progress bar; the spinner is shown as soon as the file is selected and hidden when processing completes or fails.
- CSS tab styles are added to `style.css` (spinner CSS already exists).
- The compiled resource headers (`WiFiManagerLangResources.h`) are regenerated to reflect the removed `ota_remote.html` and updated `ota.html`.

## Capabilities

### New Capabilities

- `ota-page-tabs`: Two-tab OTA page — Local upload tab, Remote update tab, Back button outside tabs.

### Modified Capabilities

## Impact

- `src/srcHtml/ota.html` — full restructure.
- `src/srcHtml/ota_remote.html` — deleted.
- `src/srcHtml/ota.js` — element ID references updated for tab layout; spinner shown/hidden around file-read phase.
- `src/srcHtml/ota-remote.js` — element ID references updated; `remoteStatus`, `remoteUrl`, `checkRemoteBtn` remain but now live inside the Remote tab.
- `src/srcHtml/style.css` — tab strip and tab-panel CSS added.
- `src/WiFiManagerLangResources.h` / `src/srcHtml/WiFiManagerLangResources.src.h` — regenerated.
- No server-side route changes; `/ota`, `/ota/start`, `/ota/upload`, `/ota/remote-check`, `/ota/remote-start`, `/ota/remote-progress` are unaffected.
