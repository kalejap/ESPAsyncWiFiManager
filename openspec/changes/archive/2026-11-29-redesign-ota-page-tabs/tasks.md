## 1. Update ota.html with two-tab structure

- [x] 1.1 Replace the current flat layout with a tab strip (`<div class='tab-strip'>`) containing two `<button role='tab'>` elements: "Local" and "Remote"
- [x] 1.2 Wrap the existing local-upload content (file select, metadata, progress, error/success, Upload button) inside `<div id='tab-local' class='tab-panel'>`
- [x] 1.3 Wrap the existing remote-update content (URL input, Check button, status) inside `<div id='tab-remote' class='tab-panel hidden'>`
- [x] 1.4 Move the Back button (`<a id='back'>`) outside both tab panels, below the panels in `<div class='row-center'>`
- [x] 1.5 Add `aria-selected` and `role='tab'` attributes to tab buttons; add `role='tabpanel'` and `aria-hidden` to panels
- [x] 1.6 Add inline `<script>` block at bottom of `ota.html` to wire tab-button clicks: toggle `active` class on buttons and `hidden` class on panels

## 2. Update style.css with tab strip styles

- [x] 2.1 Add `.tab-strip` rule: flex row, border-bottom, margin-bottom
- [x] 2.2 Add `.tab-strip button` rule: base tab button appearance (padding, background, border, cursor)
- [x] 2.3 Add `.tab-strip button.active` rule: active tab highlight (accent colour underline or background)

## 3. Remove ota_remote.html

- [x] 3.1 Delete `src/srcHtml/ota_remote.html`
- [x] 3.2 Find and remove the route handler in `ESPAsync_WiFiManager-Impl.h` that served `ota_remote.html` (search for `ota_remote` or `ota-remote.html`) — no route existed; removed `%WM_PK_OTA_REMOTE_HTML%` from JSON config and updated `WiFiManagerLangResources.src.h` to use unified `ota.html` unconditionally

## 4. Add file-read spinner to Local tab

- [x] 4.1 Add `<div id='fileSpinner' class='spinner hidden'></div>` inside the Local tab panel in `ota.html`, positioned between the file-name span and the metadata block
- [x] 4.2 In `ota.js` function `z()`: call `v('fileSpinner')` before `await N(files[0])` and `H('fileSpinner')` immediately after (in both success and error paths)

## 5. Verify ota.js and ota-remote.js

- [x] 5.1 Confirm all `gebi()` ID references in `ota.js` still resolve in the new HTML structure (IDs `selFile`, `fileInput`, `fwName`, `fileProps`, `filesize`, `fmver`, `hwid`, `fmlang`, `progRow`, `otaProg`, `otaProgTxt`, `progInfo`, `errRow`, `err`, `successRow`, `updateBtn`, `back`, `fileSpinner` must all exist inside `tab-local` or at page level)
- [x] 5.2 Confirm all `gebi()` ID references in `ota-remote.js` still resolve (`remoteUrl`, `checkRemoteBtn`, `remoteStatus` must exist inside `tab-remote`)
- [x] 5.3 Ensure the `back` button's `disabled` toggle in `ota.js` still works with its new position outside the tab panels

## 6. Regenerate compiled resources and build

- [x] 6.1 Run `tools/file_generator.py` to regenerate `WiFiManagerLangResources.h` and `src/srcHtml/WiFiManagerLangResources.src.h`
- [x] 6.2 Build `IoTApplicationDemo` (`pio run -e esp12e`) and confirm zero errors and zero new warnings
- [x] 6.3 Manually test in a browser: verify Local tab shows by default, switching tabs works, Back button is always visible, spinner appears on file selection and disappears on result, upload flow works on Local tab, remote-check flow works on Remote tab

## 7. Remote tab download progress modal

- [x] 7.1 In `ota-remote.js`: replace `#remoteStatus` text updates during download with a modal dialog (spinner + `#dlPct` percentage, `#dlMsg` message); clear `remoteStatus` on start, show modal once `/ota/remote-start` resolves, update percentage each poll cycle, hide modal and restore `remoteStatus` on error/timeout
- [x] 7.2 Change restart modal countdown for remote update from 60 s to 30 s (both success path and connection-fail-fallback path)
