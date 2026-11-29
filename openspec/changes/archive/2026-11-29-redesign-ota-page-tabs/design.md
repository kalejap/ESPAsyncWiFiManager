## Context

The current `ota.html` page renders two workflows sequentially: local file upload at the top, remote server update below a `<hr>`. Both are served from one URL with two separate `<script type='module'>` imports (`ota.js` and `ota-remote.js`). `ota_remote.html` is a duplicate/legacy standalone page serving the same remote-update content.

The page is served from an ESP8266 running ESPAsyncWebServer. HTML, CSS, and JS files are compiled into C `PROGMEM` string constants in `WiFiManagerLangResources.h` by `tools/file_generator.py`. Flash budget and runtime RAM are constrained — the tab implementation must add minimal byte overhead. See proposal.md for motivation.

## Goals / Non-Goals

**Goals:**
- Two-tab layout in a single `ota.html` with no page reload on tab switch.
- Back button always visible outside the tab widget.
- Zero change to server-side HTTP routes or JSON APIs.
- Both `ota.js` and `ota-remote.js` continue to function as separate ES modules; only their DOM queries are updated for the new element layout.
- Remove `ota_remote.html` and its compiled resource.

**Non-Goals:**
- Animated tab transitions.
- Persisting the last-active tab across page loads.
- Combining `ota.js` and `ota-remote.js` into a single file.
- Changing the remote-update flow logic.

## Decisions

### Decision 1: CSS-class tab toggle via JavaScript — not radio-button CSS trick

**Chosen**: A thin JS tab controller (~10 lines) adds/removes an `active` class on the selected tab button and shows/hides the corresponding panel using the existing `hidden` class.

**Rationale**: The page already loads `ota.js` and `ota-remote.js` as ES modules. Adding a `tabs.js` module (or inlining the toggle into `ota.html` as a `<script>` block) is simpler than a pure-CSS radio trick, which requires wrapping the entire tab content inside `<label>` elements — problematic because both panels already contain `<form>` elements and `<button>` elements that must not be nested inside `<label>`.

**Alternative considered — CSS-only radio trick**: Would keep JS out of the tab switching, but `<label>` nesting around form controls is non-conformant HTML and breaks screen readers. Rejected.

**Alternative considered — `<details>`/`<summary>` accordion**: Would not give a tab-strip look; rejected for UX reasons.

---

### Decision 2: Tab strip above content, Back button below both panels

**Chosen**: Layout from top to bottom:
1. `<h1>` heading
2. Tab strip (`<div class='tab-strip'>` with two `<button>` elements)
3. Local panel (`<div id='tab-local' class='tab-panel'>`)
4. Remote panel (`<div id='tab-remote' class='tab-panel hidden'>`)
5. Back button row (`<div class='row-center'>`)

**Rationale**: The Back button must navigate away from the page; placing it below both panels means it stays reachable regardless of panel height. The tab strip at the top follows the conventional tab pattern users expect.

---

### Decision 3: Inline the tab-controller script in `ota.html` rather than a new JS file

**Chosen**: A small `<script>` block at the bottom of `ota.html` wires up tab-button click handlers. This avoids adding a new compiled resource entry in `file_generator.py`.

**Alternative considered — `tabs.js` module**: Adds another file to compile and serve; unnecessary for ~10 lines.

---

### Decision 4: Reuse existing `hidden` CSS utility class for panel visibility

The existing CSS already defines `.hidden { display: none; }`. Tab panels use this class. No new CSS is needed for hide/show logic — only the tab strip styling (border, active-tab highlight) is added to `style.css`.

---

### Decision 5: Spinner for file-read phase reuses existing `.spinner` CSS class

**Chosen**: A `<div id='fileSpinner' class='spinner hidden'>` is added inside the Local tab panel. In `ota.js`, the `z()` function shows the spinner immediately when a file is selected (before `await N(files[0])`) and hides it once `N` returns, regardless of outcome.

**Rationale**: `style.css` already defines `.spinner { … animation: spin 0.8s linear infinite; }` used elsewhere in the UI. Reusing it costs zero extra CSS bytes. The file-read phase can take several hundred milliseconds on large firmware binaries; a spinner gives clear feedback that the browser is working.

**Alternative considered — retain a progress bar**: A `<progress>` element indeterminate state (`value` omitted) also signals activity, but the FileReader API does not provide per-chunk progress for `readAsArrayBuffer`, so the bar would always be indeterminate — visually identical to a spinner but heavier in markup. Rejected.

---

### Decision 6: Remove `ota_remote.html` from compiled resources

`ota_remote.html` is currently compiled by `file_generator.py` into the resource header. Removing it shrinks flash usage and eliminates the stale duplicate. The route that served it (if any) in `ESPAsync_WiFiManager-Impl.h` is also removed.

## Risks / Trade-offs

- **JS module load race** — `ota-remote.js` queries `#checkRemoteBtn` on `DOMContentLoaded`. Since both scripts load as modules, they execute after DOM is ready; no race expected. The element now lives inside `#tab-remote` instead of the top level, but `document.getElementById` still finds it. No change needed to query logic.
- **Screen-reader accessibility** — Tab panels toggled with `hidden` class are properly hidden from AT. Tab buttons should carry `aria-selected` and `role='tab'`; added in the HTML template.
- **Flash size** — Adding ~30 lines of HTML + ~20 lines of CSS + ~10 lines of inline JS while removing `ota_remote.html` (~80 lines) is net-neutral or slightly smaller.

## Migration Plan

1. Update `ota.html` with the two-tab structure.
2. Update `ota.js` — add `fileSpinner` show/hide around the `await N()` call in `z()`; verify all other `gebi()` IDs still resolve.
3. Update `ota-remote.js` — no logic changes; `remoteStatus`, `remoteUrl`, `checkRemoteBtn` IDs are preserved inside the Remote panel.
4. Add tab-strip CSS rules to `style.css`.
5. Delete `ota_remote.html`.
6. Remove any server route for `ota_remote.html` from `ESPAsync_WiFiManager-Impl.h`.
7. Run `file_generator.py` to regenerate `WiFiManagerLangResources.h` and `WiFiManagerLangResources.src.h`.
8. Build `IoTApplicationDemo` and verify zero errors.

Rollback: revert the five changed files; the route and compiled resource are restored.
