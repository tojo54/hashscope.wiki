# Forensic Evidence Acquisition & Court-Admissible Report Builder ⚖️📑

**HashScope WebTrace v2.4.0** supports four distinct forensic acquisition workflows and includes a full **Chain-of-Custody Report Builder**.

---

## 📥 4 Evidence Acquisition Modes

### 1. 💻 Load History from Local System (Live Triage)
* Automatically enumerates all user accounts and browser profiles installed on the local workstation (`Default`, `Profile 1..N`, `*.default-release`, `TorBrowser`, etc.).
* **Locked File Bypass**: When a browser is actively running and holds an OS file lock on `History`, `Cookies`, or `WebCacheV01.dat`, HashScope WebTrace copies the database and its companion `-wal`/`-shm` files into an isolated read-only staging buffer before parsing — never modifying a single byte of the original evidence.

### 2. 🖴 Load History from External Drive or Mounted Forensic Image
* Point HashScope WebTrace at any mounted drive letter (`E:\`, `F:\`) or directory path mounted via **FTK Imager, Arsenal Image Mounter, KAPE, EnCase, or SleuthKit** (`E01`, `VHDX`, `VMDK`, `RAW/DD`).
* Recursively discovers all Windows (`Users\*\AppData`), macOS (`Users/*/Library`), and Linux (`home/*/.config` & `.mozilla`) browser profiles across the mounted volume.

### 3. 🌐 Load History from Remote Windows Computer (Network Acquisition)
* Remotely acquire browser history over an enterprise network via administrative SMB shares (`\\TARGET-PC\C$\Users\<Username>\AppData\...`) or WinRM/UNC paths during live SOC incident response without installing an agent on the suspect endpoint.

### 4. 📂 Load Individual Artifact Files Manually
* Load specific standalone evidence files (`History`, `places.sqlite`, `Cookies`, `Bookmarks`, `Bookmarks.plist`, `sessionstore.jsonlz4`, `WebCacheV01.dat`, or raw `.json` / `.plist` files) directly for targeted examination.

---

## 📑 Court-Admissible Report Builder & Data Export

Every investigation can be exported using the built-in **Report Builder (`Export / Report`)** with customizable **Case Number, Case Name, Examiner Name, Evidence Tag, and Target Time Zone**:

1. **Forensic HTML / Printable PDF Report (`.html` / `.pdf`)**:
   * Includes Case Metadata Header, Examiner Attribution (**TOJO P THOMAS — Cyber Forensic Analyst | Investigator | Researcher**), Executive Summary Statistics, **SHA-256 & MD5 Chain-of-Custody Evidence Hash Table**, and filtered artifact tables formatted for direct printing or PDF archiving.
2. **Microsoft Excel Workbook (`.xlsx` / `.xml`)**:
   * Multi-column spreadsheet compatible with Microsoft Excel and LibreOffice Calc for pivot-table correlation.
3. **Forensic CSV Export (`.csv`)**:
   * UTF-8 BOM-encoded comma-separated values ready for ingestion into **Splunk, ELK Stack, Timesketch, or Autopsy**.
4. **Structured JSON Evidence Package (`.json`)**:
   * Full machine-readable export containing case metadata, chain-of-custody hashes, and all extracted artifact records.
