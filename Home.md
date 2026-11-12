# Welcome to the HashScope & HashScope WebTrace Wiki 🛡️🔬

**HashScope** and **HashScope WebTrace** form an integrated open-source Digital Forensics & Incident Response (DFIR) ecosystem architected by **[TOJO P THOMAS](https://medium.com/@tojopthomas)** *(Cyber Forensic Analyst | Investigator | Researcher)*.

This Wiki serves as the central technical knowledge base, forensic artifact encyclopedia, engineering documentation, operational roadmap, and investigator's field manual for both **HashScope (Zero-Trace Threat Hunting Browser)** and **[HashScope WebTrace v2.4.0 (Browser History & Artifact Examiner)](https://github.com/tojo54/HashScope-WebTrace-Browser-History-Analysis)**.

---

## 📚 Wiki Navigation & Documentation Index

1. **[[Home]]** — Ecosystem Overview, Roadmap & Release Editions
2. **[[HashScope-WebTrace-Overview]]** — Complete Guide to HashScope WebTrace v2.4.0 (14+ Artifact Types, 9+ Browsers, Portable & Installer Modes)
3. **[[Browser-History-Locations-Guide]]** — Default Forensic Artifact File Paths for Chrome, Firefox, Edge, Safari, IE 10/11 (`WebCacheV01.dat`), Tor, Brave, Opera & Vivaldi (Windows, macOS, Linux)
4. **[[Deleted-History-Recovery-and-Carving]]** — Recovering Deleted Browser History from SQLite Freelists, Write-Ahead Logs (`-wal`), Rollback Journals & Volume Shadow Copies (`VSS`)
5. **[[Forensic-Viewers-and-Timestamps]]** — Website Visits Timeline, Cached Web Page Viewer, JSON Viewer, Apple `bplist00` PLIST Viewer, Hex Inspector & Time Zone / DST Conversion Reference
6. **[[Acquisition-and-Report-Builder]]** — Local System, Mounted Disk Image (`E01`/`VHDX`), Remote Network Acquisition (`\\HOSTNAME\C$`) & Court-Admissible Reporting (`PDF`, `XLSX`, `CSV`, `HTML`, `JSON`)

---

## 🎯 Ecosystem Overview & Philosophy

### 1. HashScope Browser (`v1.2.0`) — Zero-Trace Threat Hunting Browser
> **"An investigator's workstation must never become a participant in the crime scene."**

Standard commercial web browsers persist megabytes of cached media, SQLite history databases, cookies, IndexedDB structures, and GPU crash logs to unallocated disk clusters. **HashScope Browser** enforces an **ephemeral volatile-memory boundary**:
- **0-Byte Disk Footprint**: Strictly capped at 10 MB volatile RAM. Zero writes to persistent disk storage.
- **Per-Tab Compartmentalization**: Route individual tabs through independent network adapters (Tor `9050`, WireGuard `1080`, Burp Suite `8080`, Direct) with zero cross-tab session contamination.
- **Cryptographic Chain of Custody**: Generates court-admissible ISO/IEC 27037 evidence archives with verified SHA-256 integrity hashes.

### 2. [HashScope WebTrace (`v2.4.0`)](https://github.com/tojo54/HashScope-WebTrace-Browser-History-Analysis) — Free Browsing History Analysis & Digital Forensic Examiner
> **"Extract, carve, correlate, and verify every digital trace left behind across every browser."**

**[HashScope WebTrace v2.4.0](https://github.com/tojo54/HashScope-WebTrace-Browser-History-Analysis)** is a standalone, cross-platform digital forensic workstation (inspired by Foxton Forensics Browser History Examiner and NirSoft Web Browser Tools) engineered for **Cyber Forensic Analysts, Law Enforcement, Incident Responders, and Corporate SOC Teams**:
- **14+ Forensic Artifact Categories**: Website Visits, Website Visits Timeline, Searches, Downloads, Cookies, Cached Files, Cached Image Gallery, Cached Web Page Viewer, Bookmarks, Logins (Metadata), Form History, Favicons, Thumbnails, Session Data (`SNSS` / `mozLz4`), Browser Settings, Site Settings, Site Storage, Extracted Email Addresses, and URL Category Threat Filter.
- **Multi-Browser Engine**: Supports **Google Chrome, Mozilla Firefox, Microsoft Edge, Apple Safari, Internet Explorer 10/11 (`WebCacheV01.dat`), Tor Browser, Brave, Opera, and Vivaldi**.
- **Deleted History Recovery**: Carves unallocated SQLite Freelist pages, Write-Ahead Logs (`.sqlite-wal`), Rollback Journals, and Windows Volume Shadow Copies (`VSS`).
- **Strict Read-Only Evidence Handling**: Copies locked live databases to isolated temporary forensic buffers and computes **SHA-256 & MD5** hashes prior to inspection.

---

## 🗺️ Strategic Roadmap (2026 – 2027)

| Milestone | Target | Status | Deliverables |
| :--- | :--- | :--- | :--- |
| **Phase 1** | Q3 2026 | **Completed** | HashScope Core 10 MB RAM Engine, Per-Tab Proxy Isolation, Anti-Cloaking Emulation, Email & Event Log Analyzers, Windows 1-File Portable. |
| **Phase 2** | Q4 2026 | **Completed** | **[HashScope WebTrace v2.4.0](https://github.com/tojo54/HashScope-WebTrace-Browser-History-Analysis)**: 14+ Browser Artifact Examiner, SQLite WAL/Freelist Deleted History Carver, Time Zone/DST Engine, PLIST/JSON/Hex Viewers, Native Windows Installer (`Setup.exe`), Portable (`Portable.exe`), and macOS/Linux `.run` builds. |
| **Phase 3** | Q1 2027 | **Active** | In-Browser YARA Rule Engine, Real-Time DOM script scanning, LevelDB IndexedDB deep record carver, MITRE ATT&CK integration. |
| **Phase 4** | Q2 2027 | **Planned** | Android & iOS Mobile Backup Browser Artifact Extractor (`tar`/`ab`/iTunes backup ingestion) + Mobile Threat Hunting Edition. |
| **Phase 5** | Q3 2027 | **Planned** | Enterprise SOC Fleet Coordination Server to correlate multi-host browser timelines across enterprise endpoints. |

---

## ⚡ Current Status & Verified Build Editions

### HashScope WebTrace v2.4.0 (Browser History & Artifact Examiner)
*Repository: [github.com/tojo54/HashScope-WebTrace-Browser-History-Analysis](https://github.com/tojo54/HashScope-WebTrace-Browser-History-Analysis)*

| Edition | Version | Status | Download Link | SHA-256 Checksum |
| :--- | :--- | :--- | :--- | :--- |
| **Windows GUI Installer (`Setup.exe`)** | `v2.4.0` | **Stable** | [Download Setup.exe](https://hashscope.in/downloads/HashScope-WebTrace-Setup.exe) | `CE50C09943E46DC0AA4333A9B6D4BE933BE10FBE54C1E39197809BDB1D0F9EAB` |
| **Windows Standalone Portable (`Portable.exe`)** | `v2.4.0` | **Stable** | [Download Portable.exe](https://hashscope.in/downloads/HashScope-WebTrace-Portable.exe) | `D9EF78E4350448E72AB5714177DBCE59501072CFF00DD3557548B10B26073E58` |
| **macOS & Linux Universal Bundle (`.run`)** | `v2.4.0` | **Stable** | [Download .run Bundle](https://hashscope.in/downloads/HashScope-WebTrace-v2.4.0-macOS-Linux-Portable.run) | `92BE585796E928496C23E21729CF2548BC25DA7F57B5617EAA5F453E37DCBF21` |

### HashScope Browser v1.2.0 (Zero-Trace Threat Hunting Browser)
*Repository: [github.com/tojo54/hashscope](https://github.com/tojo54/hashscope)*

| Edition | Version | Status | Download Link | SHA-256 Checksum |
| :--- | :--- | :--- | :--- | :--- |
| **Windows Desktop Installer** | `v1.2.0` | **Stable** | [Download Setup 1.2.0](https://hashscope.in/downloads/HashScope-Setup-1.2.0.exe) | `B2387F497D96F37752F2BC2B8F12614950306A9DE6E9BCB425E9A4F163BACC1F` |
| **Windows 1-File Portable** | `v1.2.0` | **Stable** | [Download Portable 1.2.0](https://hashscope.in/downloads/HashScope-Portable-1.2.0.exe) | `1E1A190D8A80F78C5E7B15E45E6B223044CEB99E59D8874E743C15B816368B70` |
| **Linux Standalone (`.tar.gz`)** | `v1.2.0` | **Stable** | [Download Linux 1.2.0](https://hashscope.in/downloads/hashscope-1.2.0.tar.gz) | Native 64-bit ELF executable for Kali / Ubuntu / Arch |

---

## 📖 Official Portals & Repositories
- **Official Website**: [https://hashscope.in/](https://hashscope.in/)
- **HashScope WebTrace Section**: [https://hashscope.in/#webtrace](https://hashscope.in/#webtrace)
- **HashScope WebTrace GitHub Repository**: [https://github.com/tojo54/HashScope-WebTrace-Browser-History-Analysis](https://github.com/tojo54/HashScope-WebTrace-Browser-History-Analysis)
- **HashScope Browser GitHub Repository**: [https://github.com/tojo54/hashscope](https://github.com/tojo54/hashscope)
- **Creator Medium Publication**: [https://medium.com/@tojopthomas](https://medium.com/@tojopthomas)
