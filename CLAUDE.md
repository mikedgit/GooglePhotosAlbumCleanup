# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Google Photos Album Cleanup is a Python automation tool that bulk-deletes or renames Google Photos albums via browser automation. The core approach:
1. Downloads album metadata from the Google Photos API
2. Marks albums for deletion/rename based on configurable criteria
3. Automates browser interactions using recorded mouse click coordinates to perform deletions/renames

**Key architecture constraint**: Google Photos has no API for deleting/renaming albums, so this tool uses `pyautogui` to drive browser interactions as if a human were clicking.

## Critical Files

- **GooglePhotosAlbumCleanup.py**: Main application with menu-driven interface
- **MouseClickFinderScript.py**: Records mouse click coordinates for browser automation
- **GooglePhotosAlbumCleanupConfig.ini**: All configuration including mouse coordinates, wait times, deletion criteria
- **client_secret.json**: OAuth credentials (not in repo, user must create)
- **Google Photos Album List.xlsx**: Generated album list with deletion/rename flags

## Development Commands

### Setup
```bash
# Install dependencies
pip install -r requirements.txt

# On macOS, grant Python screen recording permission in System Preferences
```

### Running
```bash
# Main application
python3 GooglePhotosAlbumCleanup.py

# Mouse coordinate recorder (standalone)
python3 MouseClickFinderScript.py
```

No test suite exists currently.

## Configuration Architecture

All behavior is controlled via `GooglePhotosAlbumCleanupConfig.ini`:

**Mouse coordinates**: Browser-specific pixel locations for UI elements. Must be recorded per-user via menu option 4 (runs MouseClickFinderScript.py). macOS requires a scale factor (typically 2 for Retina displays).

**Album deletion criteria**: Implemented in `mark_albums_to_delete()` function (GooglePhotosAlbumCleanup.py:225). Current criteria:
- Empty albums (`delete_empty_albums` config)
- Albums containing specific strings (`delete_albums_that_contain` config)
- Hardcoded: iPhoto Events albums with dates matching pattern `Mon DD, YYYY`

**Wait times**: Critical for reliability. `page_load_wait_time`, `mouse_move_wait_time`, `mouse_click_wait_time` control delays between automation steps.

## Data Flow

1. **Download phase** (menu option 1): Google Photos API → DataFrame → XLSX with long column headers
2. **Marking phase** (menu options 2/3): XLSX → DataFrame with short headers → apply criteria → update flags → XLSX with long headers
3. **Action phase** (menu options 5/6): XLSX → DataFrame → iterate flagged albums → open URL → execute mouse clicks → update Actions column → XLSX

Column name translation happens via `LONG_TO_SHORT_HEADERS` and `SHORT_TO_LONG_HEADERS` dictionaries to support human-readable spreadsheet headers while maintaining code simplicity.

## Browser Automation Details

`delete_albums()` function (GooglePhotosAlbumCleanup.py:244):
- Opens album URL in default browser
- Uses recorded mouse coordinates to click: three-dots menu → Delete Album → Confirm
- Applies platform-specific scale factor (macOS vs other)
- Closes browser tab via keyboard shortcut (Cmd+W on macOS, Ctrl+W elsewhere)
- Currently returns after processing ONE album (bug: should continue until `max_albums_to_delete` reached)

**WARNING**: User cannot interact with computer during automation. Script warns before running.

## OAuth Flow

Uses Google Photos Library API with readonly scope. First run triggers browser-based OAuth:
1. Reads `client_secret.json` (user must create in Google Cloud Console)
2. Opens browser for OAuth consent
3. Saves refresh token to `token.json` for subsequent runs

## Platform-Specific Behavior

**macOS**: Requires `macos_scale_factor` (default: 2) for Retina display coordinate scaling. Uses `pyobjc` libraries for screen access.

**Permissions**: macOS requires granting Python screen recording permission in System Preferences → Security & Privacy.

## Adding Custom Deletion Criteria

Edit `mark_albums_to_delete()` in GooglePhotosAlbumCleanup.py:225. Replace the `elif False:` block with your criteria. Example:

```python
elif 'Vacation 2020' in album['Album Title']:
    album_list.at[index, 'Delete Flag'] = True
```

## Rename Functionality

Menu options 2 and 5 exist but `rename_albums()` (GooglePhotosAlbumCleanup.py:294) is not implemented. `mark_albums_to_rename()` has example logic for removing "Copy of " prefix.

## Known Issues

- `delete_albums()` returns after first album instead of continuing loop
- `album_list_length_limit` config exists but pagination logic is commented out (GooglePhotosAlbumCleanup.py:214)
- No error handling for mouse click failures
- Single-use return in delete_albums breaks max_albums_to_delete logic
