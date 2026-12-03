# NHentai Flow (Mobile)

A mobile-first userscript for nhentai that adds queueing, reading progress, filtering, blacklist controls, and quality-of-life improvements.

## Install

1. Install a userscript manager:
   - **Android:** Violentmonkey (recommended) or Tampermonkey
   - **iOS:** a userscript-capable browser/app that supports user scripts
2. Install from Greasy Fork (recommended):

   https://greasyfork.org/en/scripts/608908-nhentai-flow

   Or install/update from the raw script URL:

   https://raw.githubusercontent.com/ortabinkilng/nf-7q4x9k2-mirror/main/Nhentai.user.js

3. Open nhentai and tap the **Flow** button/menu item to access settings.

## Main Features

### Queue
- Add galleries to a reading queue.
- Filter queue by status: **All / Reading / Unread / Finished / Pages**.
- Pin important items to the top.
- Manual reorder mode (up/down) and sort modes.
- **Resume Next** quick action (jumps to the next in-progress/unread item in the current queue view).
- Quick actions: copy IDs, copy pages, remove read, clear, history.

### Reading
- Continue reading memory/resume badges.
- Continue Reading shelf on listing pages for in-progress galleries.
- Visited/read galleries are highlighted from local read progress/history (more reliable than browser-only visited links).
- Reader improvements for mobile (tap/swipe controls, theater behavior, end prompt, etc., depending on settings).
- Private local notes on gallery pages (also visible in queue/history details).

### Blacklist
- Dim or hide cards matching blacklist rules.
- Rule manager in Flow Settings (add/remove/clear/toggle mute).
- Temporarily disable a rule without deleting it (mute toggle).
- One-tap block buttons on tags.
- Supports typed rules like `tag:...`, `artist:...`, `group:...`, `parody:...`, `character:...`, `language:...`, `category:...`, `title:...`, or plain words.

### Discovery / Filtering
- Grid quick filter (keyword/pages/status).
- Saved searches and tag selection tools (if enabled).
- Page-count badges and related metadata features respect the script’s settings.

### Data & Privacy
- Flow data is stored **locally in your browser** (localStorage/IndexedDB where used).
- Flow Settings includes **Export / Import / Sync / Stats** tools.
- Stats includes reading sessions, optional daily/weekly goals, a backup health indicator, and a **Copy Debug Info** button for troubleshooting.
- Backups include settings, queue, searches, favorites, progress/history, page counts, and private gallery notes.
- Import includes validation/migration safeguards for older or malformed backup data.
- No external account is required by the script itself.

## Tips

- **Continue shelf missing?** If you used the shelf “Hide” button, it disables the Continue reading shelf setting. Re-enable “Continue reading shelf” in Flow Settings and save.
- **Missing title/cover in shelf?** Open the gallery once; the script will capture/enrich local metadata for future display.
- **Page counts:** some page-count behavior depends on your settings and explicit reveal behavior.
- **Mobile layout:** the script is designed for mobile; if a UI element looks off after an update, refresh the page and ensure you’re on the latest script version.

## Backup / Restore

Use **Flow Settings → Data**:
- **Export**: downloads a JSON backup.
- **Import**: merge or replace local Flow data.
- **Stats**: shows local data summary.

## Troubleshooting

- If Tampermonkey/Violentmonkey didn’t update, force an update check or reinstall from the raw URL above.
- If something looks broken after a site change, refresh once and check for a newer script version.
- For issues, open a GitHub issue on this repo with:
  - script version
  - browser + userscript manager
  - page URL/type (home/gallery/reader/queue)
  - what you tapped and what happened

## Links

- Greasy Fork: https://greasyfork.org/en/scripts/608908-nhentai-flow
- GitHub: https://github.com/ortabinkilng/nf-7q4x9k2-mirror
- Raw install/update: https://raw.githubusercontent.com/ortabinkilng/nf-7q4x9k2-mirror/main/Nhentai.user.js

## License

Personal-use userscript project. nhentai is a third-party site; this script is not affiliated with or endorsed by nhentai.
