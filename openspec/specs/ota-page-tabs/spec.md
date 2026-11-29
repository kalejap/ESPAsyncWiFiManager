# ota-page-tabs Specification

## Purpose
Provides a unified OTA firmware-update page with two clearly separated tabs — Local (file upload) and Remote (web-server download) — plus a Back button that is always visible outside the tab strip.
## Requirements
### Requirement: OTA page has two tabs
The OTA page SHALL present exactly two tabs labelled "Local" and "Remote". Only one tab panel SHALL be visible at a time. Activating a tab SHALL show its panel and hide the other without a page reload.

#### Scenario: Local tab active by default
- **WHEN** the user navigates to the OTA page
- **THEN** the Local tab is active and its content is visible

#### Scenario: Switching to Remote tab
- **WHEN** the user clicks the "Remote" tab
- **THEN** the Remote tab panel becomes visible and the Local tab panel is hidden

#### Scenario: Switching back to Local tab
- **WHEN** the user clicks the "Local" tab while Remote is active
- **THEN** the Local tab panel becomes visible and the Remote tab panel is hidden

### Requirement: Back button is outside the tab widget
The Back button SHALL be rendered outside the tab strip and both tab panels so it is always visible regardless of which tab is active.

#### Scenario: Back button visible on Local tab
- **WHEN** the Local tab is active
- **THEN** the Back button is visible and functional

#### Scenario: Back button visible on Remote tab
- **WHEN** the Remote tab is active
- **THEN** the Back button is visible and functional

### Requirement: Local tab contains the file-upload workflow
The Local tab panel SHALL contain: file selection button, selected file name, firmware metadata (size, version, hardware ID, language), upload progress bar, error/success indicators, and the "Upload & Update" action button.

#### Scenario: File selected on Local tab
- **WHEN** the user selects a valid firmware file on the Local tab
- **THEN** firmware metadata is displayed within the Local tab panel

#### Scenario: Upload initiated on Local tab
- **WHEN** the user presses "Upload & Update" on the Local tab
- **THEN** the progress bar within the Local tab panel reflects upload progress

### Requirement: Remote tab contains the remote-update workflow
The Remote tab panel SHALL contain: an update-server URL input field pre-filled with the compiled-in default URL, a "Check for Update" button, and a status/result area.

#### Scenario: Check for update on Remote tab
- **WHEN** the user enters a URL and presses "Check for Update" on the Remote tab
- **THEN** the status area within the Remote tab panel shows the check result

### Requirement: Spinner shown during local file processing
When the user selects a firmware file on the Local tab, the page SHALL display a spinning-wheel indicator immediately while the file is read and processed (MD5 computation, metadata extraction). The spinner SHALL be hidden and replaced by the result (metadata panel, or error row) as soon as processing completes. No progress bar SHALL be shown during the file-read phase.

#### Scenario: Spinner appears on file selection
- **WHEN** the user selects a file via the file-picker
- **THEN** a spinning-wheel indicator becomes visible immediately

#### Scenario: Spinner hidden after successful processing
- **WHEN** file processing completes successfully
- **THEN** the spinner is hidden and firmware metadata is displayed

#### Scenario: Spinner hidden after failed processing
- **WHEN** file processing fails (invalid file, HW ID mismatch)
- **THEN** the spinner is hidden and the error row is displayed

### Requirement: ota_remote.html page is removed
The standalone `ota_remote.html` page SHALL be removed. Its functionality is fully covered by the Remote tab in `ota.html`.

#### Scenario: ota_remote.html no longer served
- **WHEN** a client requests the route that previously served `ota_remote.html`
- **THEN** the route either no longer exists or redirects to the unified OTA page

