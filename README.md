# FrameShift — SaveFile Catalog

Official PC game save files catalog consumed by **FrameShift**.

## Structure
- `manifest.json` — Live catalog loaded automatically by FrameShift.
- `files/` — Hosted `.zip` / `.7z` save archives (or host larger files via GitHub Releases).

## Entry Format (`manifest.json`)
```json
{
  "schemaVersion": 1,
  "updatedAt": "2026-12-30",
  "saves": [
    {
      "id": "game-slug-100",
      "name": "Game Name",
      "title": "100% Complete — All Endings",
      "steamAppId": "123456",
      "author": "FrameShift",
      "version": "1.0",
      "tags": ["100%", "NG+"],
      "notes": "Load from main menu.",
      "downloadUrl": "https://raw.githubusercontent.com/berylm7/SaveFile/main/files/game-slug-100.zip",
      "sha256": "<64-char-sha256>",
      "savePath": "%LOCALAPPDATA%\\GameFolder\\Saved\\SaveGames\\*",
      "archiveType": "zip",
      "steamCloudWarning": true
    }
  ]
}
```

## Supported `savePath` Placeholders
- `%LOCALAPPDATA%`
- `%APPDATA%`
- `%USERPROFILE%`
- `%DOCUMENTS%`
- `%SAVED_GAMES%`
- `%PUBLIC_DOCUMENTS%`
- `%PROGRAMDATA%`
- `%STEAM_USERDATA%`
- `%STEAM_REMOTE%`
- `%GAME_DIR%`
- `*` wildcard segment for numeric user-ID folders (e.g., SteamID64).