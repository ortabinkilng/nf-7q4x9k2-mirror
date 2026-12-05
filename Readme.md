# NHentai Flow (Mobile)

A mobile-first userscript for nhentai that adds a full reading queue, smart reader modes, instant grid filtering, blacklist controls, local ratings/bookmarks, and quality-of-life upgrades—all stored locally in your browser.

---

## Install

1. Install a userscript manager:
   - **Android:** Violentmonkey (recommended) or Tampermonkey
   - **iOS:** A userscript-capable browser/app that supports user scripts
2. Install from Greasy Fork (recommended):
   - https://greasyfork.org/en/scripts/608908-nhentai-flow
   - Or install/update directly from the raw script URL: https://raw.githubusercontent.com/ortabinkilng/nh-flow-mobile/main/Nhentai.user.js
3. Open nhentai and tap the **Flow** button/menu item to configure settings.

---

## Features

### Queue & Organization
- **Reading Queue Dock & Full View:** Add galleries to your queue, pin favorites to the top, manually reorder items, or sort by newest, oldest, shuffle, shortest, or longest.
- **Custom Queue Folders:** Organize queued items into folders (`Top Picks`, `Read Later`, `Series`, or create custom folders) and filter the dock by folder.
- **Status Filtering & Prune:** Filter by **All / Reading / Unread / Finished / Pages**, jump straight in with **Resume Next**, or pick a **Random Unread** item with the dice button.
- **Batch Queue Mode:** Tap **Batch** in the grid quick-filter bar to multi-select cards on any listing page and queue or favorite them all at once.
- **Quick Exports:** Copy all queued IDs, page counts, or formatted `Title — URL` links for the current queue/folder.

### Reader Experience
- **Compact Burger Tools Drawer (`☰`):** Keeps the bottom reader bar a clean, aligned single row (`[↩]  << < page > >>  [☰]`) with all extra tools tucked inside a collapsible drawer.
- **Image Fit & Spread Modes:** Cycle **Auto / Fit Height / Fit Width / 1:1 Original** (`Z` shortcut) or toggle **Double-Page Spread** on wide landscape screens (respecting LTR / Manga RTL direction).
- **Vertical Long-Strip Mode:** Stack remaining pages vertically inside the reader with adjustable **page gap** (`0px`–`24px`) and smooth **Auto-Scroll** (Slow / Medium / Fast).
- **Hands-Free Auto-Advance:** Flip pages automatically at a configurable interval (`3s`–`60s`), pausing automatically on tap, tab hide, or final page.
- **Preloading & Offline Caching:** Configurable **Preload Pages Ahead** (`1`–`10` pages), a **Cache All** button to preload an entire gallery with live progress, plus automatic **broken-image retry** with a tap-to-reload fallback.
- **Visual Comfort & Display:** **AMOLED True-Black** background, **Screen Brightness Dimmer** (`30%`–`100%`), **Color Filters** (`Grayscale`, `Warm Sepia`, `Soft Contrast`), **2px top-edge progress bar**, **Wake Lock** (keeps screen awake), and adjustable **tap-zone widths** (`20%`–`45%`).
- **Page Bookmarks & Final-Page Prompt:** Bookmark specific `(gallery, page)` spots from the reader menu (accessible from gallery pages and the Queue dock's Bookmarks modal), and jump to **Next in Queue** or **Random Favorite** on the final page.

### Browsing, Cards & Search
- **Card Badges & Previews:** Inline hover/swipe page previews with seek scrubbing, **Page Count**, **Language** (`EN` / `JP` / `CN` / `KR`), **Resume**, **Visited**, and **Similar Already-Read** badges.
- **Direct Resume on Tap:** Optional toggle so tapping an in-progress card opens straight to your saved page instead of the overview page.
- **Continue Reading Shelf:** Compact horizontal row of in-progress galleries above listing grids.
- **Grid Quick-Filter & Sort:** Filter loaded cards live by keyword, page count range, language (`EN` / `JP` / `CN`), or status (**All / Unvisited / In Progress / Completed / In Queue / Favorited / Has Pages**), and sort by **Default / Pages High→Low / Pages Low→High / Unread First**.
- **Inline Load Next Page:** Append the next page's cards directly onto listing and search grids without a full page reload, plus a floating **Back to Top** button and **Scroll Position Memory** on Back.
- **Saved Searches & Query Chips:** Save/organize searches into groups, auto-append a **Default Search Suffix** on submit, and tap query chips on `/search/` pages to flip `-exclude` or remove terms.
- **Tag Select & Action Sheet:** Multi-select tags on gallery pages to search or **Block (N)** straight to your blacklist; long-press/right-click any card to preview info, copy **Full Info**, or jump to/block the artist or group.

### Blacklist
- **Flexible Rules:** Supports plain terms, typed rules (`tag:`, `artist:`, `group:`, `parody:`, `character:`, `language:`, `category:`, `title:`), and `/regex/` patterns.
- **Actions & Reveal:** Dim, hide, or show a tap-to-reveal placeholder on matching cards.
- **Quick Management:** Mute/unmute individual rules without deleting them, block directly from gallery tags or the card action sheet, and **Export / Import Rules** in Flow Settings.

### Privacy, Notes, Ratings & Backups
- **Privacy Thumbnail Blur:** Blur covers and thumbnails across grids, Queue, History, Continue Reading, and gallery thumbnails (unblurs on hover/tap while keeping active reader pages clear).
- **Private Notes & 1–5 Star Ratings:** Save local notes and star ratings on gallery pages, shown in Queue and History.
- **Searchable History & Stats:** Filter your **Recently Viewed** history by title, ID, or note, track daily/weekly reading goals with completion toasts, and view backup health + debug info.
- **Full Local Backup & Restore:** Export and import (`Merge` or `Replace`) all settings, queue, folders, bookmarks, ratings, saved searches, favorites, progress/history, page counts, and notes—with automatic validation/migration and a 14-day backup reminder.

---

## Tips

- **Continue shelf missing?** If you tapped **Hide** on the shelf, re-enable **Continue reading shelf** in **Flow Settings → Tools**.
- **Want crisp reader pages with Privacy Blur on?** Privacy Blur intentionally blurs covers and thumbnails only, leaving active reader pages clear.
- **Force-update in Violentmonkey/Tampermonkey:** If an update doesn't appear right away, trigger a manual update check from your userscript manager dashboard.

---

## Links

- **Greasy Fork:** https://greasyfork.org/en/scripts/608908-nhentai-flow
- **GitHub:** https://github.com/ortabinkilng/nh-flow-mobile
- **Raw Install/Update:** https://raw.githubusercontent.com/ortabinkilng/nh-flow-mobile/main/Nhentai.user.js

---

## License

Personal-use userscript project. nhentai is a third-party site; this script is not affiliated with or endorsed by nhentai.
