# HashScope WebTrace v2.4.0 — Forensic Overview & Capabilities 🔬

**Official Repository:** [https://github.com/tojo54/HashScope-WebTrace-Browser-History-Analysis](https://github.com/tojo54/HashScope-WebTrace-Browser-History-Analysis)  
**Official Web Portal:** [https://hashscope.in/#webtrace](https://hashscope.in/#webtrace)  
**Developer & Research Lead:** **TOJO P THOMAS** — *Cyber Forensic Analyst | Investigator | Researcher*

---

## 📌 What is HashScope WebTrace?

**HashScope WebTrace v2.4.0** is a professional, free cross-platform **Browsing History Analysis & Digital Forensic Artifact Examiner** built for **Windows, macOS, and Linux**. It is engineered to give Cyber Forensic Analysts, Law Enforcement Investigators, Incident Responders (DFIR), and Security Researchers a unified workstation combining the visual correlation power of **Foxton Forensics Browser History Examiner** with the portable speed of **NirSoft Web Browser Tools**.

It comes in two forensic deployment modes:
1. **Portable Edition (`HashScope-WebTrace-Portable.exe` / `.run`)**: Zero-installation standalone executable designed to run directly from a write-protected forensic USB thumb drive during live incident response triage.
2. **Installer Edition (`HashScope-WebTrace-Setup.exe`)**: Full workstation GUI setup wizard that installs to `%LOCALAPPDATA%\Programs\HashScope-WebTrace`, creates Desktop and Start Menu shortcuts, and registers the Windows Control Panel uninstaller.

---

## 📊 Complete Browser & Data Type Support Matrix (14+ Artifact Categories)

| Forensic Artifact Category | Chrome / Chromium | Mozilla Firefox | Microsoft Edge | IE 10 / 11 (`WebCacheV01`) | Apple Safari | Tor Browser | Brave / Opera / Vivaldi |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1. Website Visits** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **2. Website Visits Timeline** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **3. Searches (Engines, Social, E-Commerce)** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **4. Downloads & File Transfers** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **5. Cookies** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **6. Cached Files (Disk Cache)** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **7. Cached Image Gallery** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **8. Cached Web Page Viewer** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **9. Bookmarks** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **10. Logins (Account Metadata & Timestamps)** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **11. Form History / Autofill** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **12. Favicons** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **13. Thumbnails (`Top Sites`)** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **14. Session Data (`SNSS` / `mozLz4`)** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **15. Browser Settings (`Preferences` / `prefs.js`)** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **16. Site Settings (Camera, Mic, Location, USB)** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **17. Site Storage (`LocalStorage` / `IndexedDB`)** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **18. Extracted Email Addresses** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **19. URL Category Threat Filter** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **20. Deleted History Recovery (WAL / Freelist / VSS)** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

---

## 🔍 Deep-Dive into Specialized Forensic Modules

### 1. Search History & Query Extraction
Automatically parses search engine queries (`Google`, `Bing`, `DuckDuckGo`, `Yahoo`, `Yandex`, `Brave Search`), social media lookups (`YouTube`, `Reddit`, `GitHub`, `X/Twitter`, `LinkedIn`), and e-commerce searches (`Amazon`, `eBay`, `Flipkart`) from both dedicated `keyword_search_terms` tables and URL query parameters (`q=`, `query=`, `search_query=`, `p=`, `k=`).

### 2. Automated Email Address Extraction
Scans visited URLs, page titles, form autofill entries, login usernames, cookie values, and session payloads to automatically extract and deduplicate email addresses associated with user accounts and webmail sessions.

### 3. URL Category & Threat Intelligence Filter
Classifies every URL into forensic investigation categories so analysts can isolate high-risk activity in seconds:
- **Malicious / Phishing / C2**
- **Dark Web / `.onion` Hidden Services**
- **Adult / Explicit Content**
- **Cloud Storage & Exfiltration** (`MEGA`, `Google Drive`, `Dropbox`, `OneDrive`, `WeTransfer`, `Pastebin`)
- **Cryptocurrency & Exchanges** (`Binance`, `Coinbase`, `Kraken`, `Monero`)
- **Webmail & Messaging** (`ProtonMail`, `Gmail`, `Outlook`, `Telegram`, `Discord`)
- **Remote Access & Admin Portals**
- **Social Media**, **Search Engines**, **Shopping**, **Finance**, and **Development**
