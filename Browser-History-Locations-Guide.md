# Forensic Browser History & Artifact Locations Guide 📂

**HashScope WebTrace v2.4.0** automatically discovers and parses browser profiles from the standard operating system locations below across **Windows, macOS, and Linux**, as well as mounted forensic disk images (`E01`, `VHDX`, `RAW`) and remote Windows network shares (`\\HOSTNAME\C$`).

---

## 1. 🌐 Google Chrome

### Default Profile Paths
* **Windows:** `%LOCALAPPDATA%\Google\Chrome\User Data\<Profile>\`  
  *(e.g., `C:\Users\<Username>\AppData\Local\Google\Chrome\User Data\Default\`)*
* **macOS:** `~/Library/Application Support/Google/Chrome/<Profile>/`
* **Linux:** `~/.config/google-chrome/<Profile>/`

### Key Forensic Artifact Files
* `History` *(SQLite 3)* — Website visits (`urls`, `visits`), keyword searches (`keyword_search_terms`), and downloads (`downloads`, `downloads_url_chains`).
* `Network/Cookies` or `Cookies` *(SQLite 3)* — Persistent HTTP/HTTPS cookies (`cookies` table).
* `Bookmarks` *(JSON)* — Hierarchical user bookmarks and creation/modification WebKit timestamps.
* `Login Data` *(SQLite 3)* — Saved credential origins, usernames, creation timestamps, and usage counts (`logins` table).
* `Web Data` *(SQLite 3)* — Form history (`autofill`), credit card metadata, and autofill profiles.
* `Favicons` *(SQLite 3)* — Site icon mappings (`favicons`, `favicon_bitmaps`, `icon_mapping`).
* `Top Sites` *(SQLite 3)* — Most visited sites and page thumbnails (`top_sites`).
* `Sessions/Session_*` & `Sessions/Tabs_*` *(Binary `SNSS`)* — Active and recently closed tab state and back/forward navigation stacks.
* `Preferences` & `Secure Preferences` *(JSON)* — Browser configuration, installed extensions, and per-origin site permissions (Camera, Microphone, Geolocation, Notifications, USB).
* `Cache/Cache_Data/` (`data_0`..`data_3`, `f_000*`, `index`) — Chromium disk cache blocks and cached HTTP headers/payloads.
* `Local Storage/leveldb/` & `IndexedDB/` — Per-origin HTML5 key-value storage.

---

## 2. 🧭 Microsoft Edge (Chromium)

### Default Profile Paths
* **Windows:** `%LOCALAPPDATA%\Microsoft\Edge\User Data\<Profile>\`
* **macOS:** `~/Library/Application Support/Microsoft Edge/<Profile>/`
* **Linux:** `~/.config/microsoft-edge/<Profile>/`

### Key Forensic Artifact Files
* Shares the Chromium SQLite/JSON/SNSS schema (`History`, `Network/Cookies`, `Bookmarks`, `Login Data`, `Web Data`, `Favicons`, `Top Sites`, `Sessions/Session_*`, `Preferences`, `Cache/Cache_Data/`, `Collections/collectionsSQLite`).

---

## 3. 🦊 Mozilla Firefox

### Default Profile Paths
* **Windows:** `%APPDATA%\Mozilla\Firefox\Profiles\*.default-release\`
* **macOS:** `~/Library/Application Support/Firefox/Profiles/*.default-release/`
* **Linux:** `~/.mozilla/firefox/*.default-release/`

### Key Forensic Artifact Files
* `places.sqlite` *(SQLite 3)* — Website visits (`moz_places`, `moz_historyvisits`), bookmarks (`moz_bookmarks`), and input history (`moz_inputhistory`).
* `cookies.sqlite` *(SQLite 3)* — Browser cookies (`moz_cookies` table, PRTime microsecond timestamps).
* `formhistory.sqlite` *(SQLite 3)* — Form autofill entries and search bar history (`moz_formhistory`).
* `favicons.sqlite` *(SQLite 3)* — Cached site icons (`moz_icons`, `moz_pages_w_icons`).
* `logins.json` *(JSON)* — Saved login origins, usernames, and Unix millisecond timestamps (`timeCreated`, `timeLastUsed`, `timePasswordChanged`).
* `sessionstore.jsonlz4` & `sessionstore-backups/recovery.jsonlz4` *(Mozilla `mozLz4a` Compressed JSON)* — Open tabs, closed tabs, session cookies, and scroll positions.
* `prefs.js` & `permissions.sqlite` (`moz_perms`) — Browser preferences and per-site hardware/privacy permissions.
* `cache2/entries/` *(SHA-1 named binary cache files)* — Cached web pages, images, and HTTP response headers.
* `storage/default/https+++*/ls/data.sqlite` — Per-origin LocalStorage databases.

---

## 4. 🍎 Apple Safari

### Default Profile Paths
* **macOS:** `~/Library/Safari/` & `~/Library/Cookies/` & `~/Library/Caches/com.apple.Safari/`
* **iOS Backup / Mounted Image:** `HomeDomain/Library/Safari/`

### Key Forensic Artifact Files
* `History.db` *(SQLite 3)* — Website visits (`history_items`, `history_visits` using Cocoa CoreData timestamps: seconds since `2001-01-01 00:00:00 UTC`).
* `Bookmarks.plist` *(Apple Binary Property List `bplist00`)* — Bookmarks and Reading List items.
* `Downloads.plist` *(Apple Binary/XML Property List)* — Downloaded file history and source URLs.
* `LastSession.plist` & `BrowserState.db` — Open tabs and window session state.
* `PerSitePreferences.db` — Site-specific permissions (Camera, Microphone, Location, Auto-Play).
* `Cookies.binarycookies` — Binary cookie store for Safari and WebKit apps.
* `Cache.db` *(SQLite 3)* — `cfurl_cache_response` and `cfurl_cache_receiver_data`.

---

## 5. 🏛️ Microsoft Internet Explorer 10 / 11 & Legacy Edge

### Default Profile Paths
* **Windows:**  
  * `%LOCALAPPDATA%\Microsoft\Windows\WebCache\WebCacheV01.dat` *(ESENT / Extensible Storage Engine Database)*  
  * `%LOCALAPPDATA%\Microsoft\Windows\INetCache\`  
  * `%APPDATA%\Microsoft\Windows\Cookies\`  
  * `%USERPROFILE%\Favorites\` (`*.url` shortcut files)

### Key Forensic Artifact Files
* `WebCacheV01.dat` — Unified ESENT database storing `Container_n` tables for History (`Hist*`), Cache (`Content`), Cookies (`Cookies`), and `iedownload` records using 64-bit Windows `FILETIME` (`100-nanosecond` intervals since `1601-01-01 00:00:00 UTC`).
* `V01*.log` & `WebCacheV01.jfm` — ESENT transaction logs used to carve uncommitted or recently purged browsing records.

---

## 6. 🧅 Tor Browser, Brave, Opera & Vivaldi

* **Tor Browser:**  
  * Windows: `Desktop\Tor Browser\Browser\TorBrowser\Data\Browser\profile.default\`  
  * Linux/macOS: `~/tor-browser/Browser/TorBrowser/Data/Browser/profile.default/`
* **Brave Browser:**  
  * Windows: `%LOCALAPPDATA%\BraveSoftware\Brave-Browser\User Data\<Profile>\`  
  * macOS: `~/Library/Application Support/BraveSoftware/Brave-Browser/<Profile>/`  
  * Linux: `~/.config/BraveSoftware/Brave-Browser/<Profile>/`
* **Opera / Opera GX:**  
  * Windows: `%APPDATA%\Opera Software\Opera Stable\` & `Opera GX Stable\`
* **Vivaldi:**  
  * Windows: `%LOCALAPPDATA%\Vivaldi\User Data\<Profile>\`
