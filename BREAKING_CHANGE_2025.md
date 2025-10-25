# BREAKING CHANGE: Google Photos API Scope Deprecation (April 2025)

## What Happened

**As of March 31 - April 1, 2025**, Google deprecated the broad Photos Library API scopes that this script relied on:

- ❌ `https://www.googleapis.com/auth/photoslibrary` (DEPRECATED)
- ❌ `https://www.googleapis.com/auth/photoslibrary.readonly` (DEPRECATED)
- ❌ `https://www.googleapis.com/auth/photoslibrary.sharing` (DEPRECATED)

These scopes now return **403 PERMISSION_DENIED: "insufficient authentication scopes"** even when the token appears valid.

## Why This Broke Our Script

The Photos Library API now **only allows access to media/albums created by your app**. The original purpose of this script was to:

1. List ALL albums in your Google Photos library (including ones you created manually)
2. Bulk delete albums based on criteria
3. Bulk rename albums

**This is no longer possible via the Photos Library API for third-party apps.**

## What Still Works (Limited Scope)

You can use the new restricted scopes:
- ✓ `https://www.googleapis.com/auth/photoslibrary.readonly.appcreateddata` (read app-created content)
- ✓ `https://www.googleapis.com/auth/photoslibrary.edit.appcreateddata` (edit app-created content)

These will ONLY return albums/media that **this specific app created**. For most users, this will return 0 albums since all your albums were created manually or by other apps (like Google Photos itself, iPhoto migration, etc.).

## Alternatives for Album Cleanup

Since the API no longer supports listing all user albums, here are your options:

### 1. Google Photos Picker API (Client-Side)
- Google's official replacement for browsing/selecting from full library
- Requires UI interaction (not headless)
- User manually selects items/albums via Google's picker interface
- Not suitable for bulk automation

**Documentation**: https://developers.google.com/photos/picker/guides

### 2. Google Takeout (Manual Export)
- Export all your Google Photos data via https://takeout.google.com
- Download the archive
- Process the exported data locally
- Not elegant, but works for one-off bulk operations

### 3. Manual Cleanup via Google Photos Web/App
- Unfortunately, back to clicking through the UI
- The original problem this script was meant to solve

### 4. Verified Partner Apps
- Some commercial apps that completed Google's verification before the change may still have access
- Not available for personal/hobby projects like this one

## Technical Details

The `excludeNonAppCreatedData=False` parameter is now **ignored/moot**. The API enforces app-created filtering at the API level regardless of what you pass.

From Google's documentation:
- `albums.list()` now only returns app-created albums
- `mediaItems.list()` now only returns app-created media
- No way to enumerate user's full library via API

## Impact on This Script

**The core functionality of this script requires adaptation** due to Google's API policy change. The headless Python automation approach no longer works.

Current status:
- ❌ Option 1: Download full album list - Will return 0 albums (or only app-created ones)
- ❌ Option 6: Delete albums - Cannot list albums to delete
- ❌ Option 5: Rename albums - Cannot list albums to rename
- ❌ Option 7: Verify album status - Cannot fetch current state from API

## Path Forward: Adapting to Photos Picker API

The script can be adapted to use the Google Photos Picker API, which requires:
1. User interaction (not fully headless)
2. Web-based UI component for album selection
3. Hybrid approach: user selects via Picker, script automates the actions

This is more involved but would restore the core functionality.

## Why Did Google Do This?

Google is pushing third-party apps toward:
1. The Photos Picker API (user-initiated selection only)
2. Verified partner apps (commercial services that complete Google's verification)
3. Reducing API abuse and privacy concerns with broad library access

This change effectively kills hobby/personal automation projects like this one for managing your own Photos library.

## Historical Context

- **December 2023**: Script worked perfectly with `photoslibrary` scope
- **March 31, 2025**: Google deprecated broad scopes
- **April 1, 2025**: API began rejecting requests with 403 errors
- **October 24, 2025**: Discovered the root cause after extensive debugging

The OAuth token was valid, scopes were configured correctly, everything looked right - because Google silently deprecated the scopes server-side.

## References

- Google Photos Library API Reference: https://developers.google.com/photos/library/reference
- Google Photos Picker API: https://developers.google.com/photos/picker
- Scope deprecation: Check API reference docs for "April 2025 changes" notes

---

**Bottom line**: This script requires adaptation to the Photos Picker API to restore functionality. The current headless Python approach no longer works due to Google's scope deprecation. Work is needed to integrate a web UI picker component with the existing automation logic.

**Documented**: October 24, 2025
