# ⚠️ PROJECT OBSOLETE - Google Photos API Breaking Change (April 2025)

## TL;DR - This Script No Longer Works

**This script is permanently broken and cannot be fixed without a complete rewrite.** Google deprecated the API scopes that allowed third-party apps to access your Google Photos library in March/April 2025.

**What broke**: The script can no longer download a list of your albums from Google Photos. The API now only returns albums that this specific app created (which is zero albums for everyone).

**Bottom line**: You cannot use this script to manage your Google Photos albums anymore. Google killed the functionality this tool depended on.

---

## What Happened

**As of March 31 - April 1, 2025**, Google deprecated the broad Photos Library API scopes that this script relied on:

- ❌ `https://www.googleapis.com/auth/photoslibrary` (DEPRECATED)
- ❌ `https://www.googleapis.com/auth/photoslibrary.readonly` (DEPRECATED)
- ❌ `https://www.googleapis.com/auth/photoslibrary.sharing` (DEPRECATED)

These scopes now return **403 PERMISSION_DENIED: "insufficient authentication scopes"** even when the token appears valid.

## Why This Completely Broke the Script

The Photos Library API now **only allows access to media/albums created by your app**. This means:

- The API will return **ZERO albums** for 99.9% of users (since your albums were created manually in Google Photos, not by this app)
- You cannot list your existing albums
- You cannot bulk delete albums
- You cannot bulk rename albums

**The core functionality that this script was built for is now impossible via the API.**

## What Google Replaced It With (Useless for This Use Case)

Google now only offers these restricted scopes:
- ✓ `https://www.googleapis.com/auth/photoslibrary.readonly.appcreateddata` (read app-created content)
- ✓ `https://www.googleapis.com/auth/photoslibrary.edit.appcreateddata` (edit app-created content)

**Why this doesn't help**: These scopes ONLY return albums/media that this specific Python app created. Since all your albums were created manually in Google Photos (or imported from iPhoto, etc.), the API returns zero albums. You literally cannot access your own library anymore.

## Alternatives for Album Cleanup (None are Great)

There is no good replacement for what this script did. Your options:

### 1. Manual Deletion (The Original Problem This Script Solved)
- Click through Google Photos web UI one album at a time
- The exact tedious process this script was meant to avoid
- Google has successfully eliminated automation for hobby projects

### 2. Google Photos Picker API (Doesn't Work for Bulk Operations)
- Google's "official" replacement
- Requires building a web UI where users manually select albums one-by-one
- Not suitable for bulk automation (defeats the entire purpose)
- **Documentation**: https://developers.google.com/photos/picker/guides

### 3. Google Takeout (Manual Export, Not Real Automation)
- Export all your Google Photos data via https://takeout.google.com
- Download the archive, process locally
- One-off only, doesn't actually delete anything from Google Photos

### 4. Verified Partner Apps (Not Available to Individuals)
- Some commercial apps that completed Google's verification may still have access
- Requires Google partnership - not available for personal/hobby projects
- Likely expensive commercial services

## Technical Details

The `excludeNonAppCreatedData=False` parameter is now **ignored/moot**. The API enforces app-created filtering at the API level regardless of what you pass.

From Google's documentation:
- `albums.list()` now only returns app-created albums
- `mediaItems.list()` now only returns app-created media
- No way to enumerate user's full library via API

## Impact on This Script - Everything is Broken

Every single feature of this script is now non-functional:

- ❌ **Option 1: Download full album list** - Returns 0 albums
- ❌ **Option 6: Delete albums** - No albums to delete (can't list them)
- ❌ **Option 5: Rename albums** - No albums to rename (can't list them)
- ❌ **Option 7: Verify album status** - Cannot fetch any state from API

## Is There a Path Forward?

**No practical path forward exists** without fundamentally changing what this tool does:

- The Photos Picker API requires a web UI and manual user selection (defeats bulk automation)
- A complete rewrite would be needed to build a web interface
- Even then, users would still need to manually select albums one-by-one (no better than just deleting manually)
- The original value proposition (bulk automated cleanup) is impossible under Google's new model

**This project is obsolete and unmaintained.**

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

## Final Verdict

**This script is permanently broken.** Google's API changes make the core functionality (listing and bulk-managing your Google Photos albums) impossible for third-party hobby projects. There is no viable fix or workaround.

If you need to clean up Google Photos albums, you're back to doing it manually through the Google Photos web interface.

**Project Status**: Obsolete and unmaintained as of October 24, 2025.
