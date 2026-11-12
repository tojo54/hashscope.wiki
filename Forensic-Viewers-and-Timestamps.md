# Built-In Forensic Viewers & Time Zone / DST Conversion Reference 🕒🔎

**HashScope WebTrace v2.4.0** embeds specialized forensic sub-viewers directly inside the workstation UI so investigators do not need external hex editors, plist converters, or epoch calculators.

---

## 1. 📈 Website Visits Timeline (`Histogram & Chronological Correlator`)
* Interactive visual activity histogram charting browsing density across **Hourly, Daily, and Monthly** buckets.
* Correlates activity spikes across **all installed browsers simultaneously** (e.g., observing a user switch from Google Chrome to Tor Browser at `02:14 UTC`).
* Supports 1-click drill-down into any time slice.

## 2. 🖼️ Cached Image Gallery & Cached Web Page Viewer
* **Cached Image Gallery**: Extracts `JPEG`, `PNG`, `GIF`, `WebP`, `SVG`, and `ICO` files from Chromium `Cache_Data` (`f_000*` / `data_*`) and Firefox `cache2/entries/`, displaying a visual thumbnail grid with SHA-256 hashes, byte sizes, and source profile attribution.
* **Cached Web Page Viewer**: Reconstructs cached HTML/CSS/JSON responses in a **strictly sandboxed offline preview** (`sandbox=""` with network scripts disabled) alongside raw HTTP response headers and HTML source code so the investigator can view the page in the exact state seen by the user without triggering live network callbacks.

## 3. 🧬 JSON Viewer & Apple Binary (`bplist00`) PLIST Viewer
* **JSON Tree Viewer**: Parses and formats complex nested browser JSON structures (`Bookmarks`, `Preferences`, `Secure Preferences`, `logins.json`, decompressed `sessionstore.jsonlz4` payloads, and cached REST API responses) with instant key/value search.
* **Apple Binary & XML PLIST Viewer**: Native binary parser for Apple's `bplist00` format (`Bookmarks.plist`, `Downloads.plist`, `LastSession.plist`, `History.plist`), decoding offset tables, UIDs, dictionaries, arrays, and Cocoa CoreData timestamps into structured trees.

## 4. 🔢 Forensic Hex / ASCII Inspector
* Every single record across all 14+ artifact categories can be inspected in the **Lower Evidence Inspector Drawer**, which displays:
  * **Parsed Key-Value Metadata**
  * **Raw 16-Byte Hexadecimal & ASCII Dump**
  * **Source File Path & Cryptographic Integrity Hashes (`SHA-256` & `MD5`)**

---

## 5. 🌍 Time Zone & Daylight Saving Time (DST) Conversion Reference

Different browser engines store timestamps in completely different epochs and precisions. **HashScope WebTrace** automatically normalizes all of them into **ISO-8601 UTC** and dynamically converts every timestamp in the UI and exported reports to your chosen **Investigator Time Zone** (`UTC`, `America/New_York`, `Europe/London`, `Asia/Kolkata`, `Asia/Tokyo`, `Australia/Sydney`, etc.) with historical **Daylight Saving Time (DST)** rules applied.

| Browser / Artifact | Native Timestamp Format | Epoch Start (`0`) | Unit Precision | Conversion Formula to Unix Epoch (Seconds) |
| :--- | :--- | :--- | :--- | :--- |
| **Chrome / Edge / Brave / Opera / Vivaldi** (`History`, `Cookies`, `Bookmarks`, `Login Data`) | **WebKit / Chromium Timestamp** (64-bit signed integer) | `1601-01-01 00:00:00 UTC` | Microseconds ($10^{-6}\text{ s}$) | $$\text{Unix}_{\text{sec}} = \frac{\text{WebKit}}{1{,}000{,}000} - 11{,}644{,}473{,}600$$ |
| **Mozilla Firefox / Tor Browser** (`places.sqlite`, `cookies.sqlite`, `formhistory.sqlite`) | **PRTime Timestamp** (64-bit signed integer) | `1970-01-01 00:00:00 UTC` | Microseconds ($10^{-6}\text{ s}$) | $$\text{Unix}_{\text{sec}} = \frac{\text{PRTime}}{1{,}000{,}000}$$ |
| **Apple Safari** (`History.db`, `Bookmarks.plist`, `LastSession.plist`) | **Cocoa / CoreData Timestamp** (64-bit float or integer) | `2001-01-01 00:00:00 UTC` | Seconds ($1\text{ s}$) | $$\text{Unix}_{\text{sec}} = \text{Cocoa} + 978{,}307{,}200$$ |
| **Internet Explorer 10/11** (`WebCacheV01.dat`, NTFS `$STANDARD_INFORMATION`) | **Windows FILETIME** (64-bit unsigned integer) | `1601-01-01 00:00:00 UTC` | 100-Nanosecond ticks ($10^{-7}\text{ s}$) | $$\text{Unix}_{\text{sec}} = \frac{\text{FILETIME}}{10{,}000{,}000} - 11{,}644{,}473{,}600$$ |
| **Firefox `logins.json` & `sessionstore.jsonlz4`** | **Unix Epoch Milliseconds** | `1970-01-01 00:00:00 UTC` | Milliseconds ($10^{-3}\text{ s}$) | $$\text{Unix}_{\text{sec}} = \frac{\text{Timestamp}_{\text{ms}}}{1{,}000}$$ |
