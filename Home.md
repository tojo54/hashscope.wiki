# Welcome to the HashScope Wiki 🛡️

**HashScope** is an open-source, zero-trace, per-tab isolated forensic web browser architected by **[TOJO P THOMAS](https://medium.com/@tojopthomas)** *(Cyber Forensic Analyst | Investigator | Researcher)*.

This wiki serves as the central technical knowledge base, engineering documentation, operational roadmap, and investigator's field manual for the HashScope ecosystem.

---

## 📚 Table of Contents
1. [Project Overview & Philosophy](#-project-overview--philosophy)
2. [Strategic Roadmap (2026 – 2027)](#-strategic-roadmap-2026--2027)
3. [Current Status & Build Editions](#-current-status--build-editions)
4. [Core Architectural Pillars](#-core-architectural-pillars)
5. [Investigator Field Guides](#-investigator-field-guides)

---

## 🎯 Project Overview & Philosophy

Standard commercial web browsers (Google Chrome, Microsoft Edge, Mozilla Firefox) are engineered for consumer convenience and advertising telemetry: they persist megabytes of cached media, SQLite history databases, cookies, IndexedDB structures, and GPU crash logs to unallocated disk clusters.

### The HashScope Rule:
> **"An investigator's workstation must never become a participant in the crime scene."**

HashScope enforces an **ephemeral volatile-memory boundary**:
- **0-Byte Disk Footprint**: Strictly capped at 10 MB volatile RAM. Zero writes to persistent disk storage.
- **Per-Tab Compartmentalization**: Route individual tabs through independent network adapters (Tor, WireGuard, Burp Suite, Direct) with zero cross-tab session contamination.
- **Cryptographic Chain of Custody**: Generates court-admissible ISO/IEC 27037 evidence archives with verified SHA-256 integrity hashes.

---

## 🗺️ Strategic Roadmap (2026 – 2027)

| Milestone | Target | Status | Deliverables |
| :--- | :--- | :--- | :--- |
| **Phase 1** | Q3 2026 | **Completed** | Core 10 MB RAM Engine, Per-Tab Proxy Isolation, Anti-Cloaking Emulation, Email & Event Log Analyzers, Windows 1-File Portable. |
| **Phase 2** | Q4 2026 | **Active** | Google Chrome-Style Auto-Update Center, Linux native 64-bit packages (`.tar.gz`/`.zip`), Multi-OS CI pipeline. |
| **Phase 3** | Q1 2027 | **Planned** | In-Browser YARA Rule Engine, Real-Time DOM script scanning, Exploit Kit de-obfuscation, MITRE ATT&CK integration. |
| **Phase 4** | Q2 2027 | **Planned** | Android Mobile Threat Hunting Edition published on Google Play Store with per-tab `VpnService` routing. |
| **Phase 5** | Q3 2027 | **Planned** | Enterprise SOC Fleet Coordination Server to push custom threat feeds and blocklists to student labs. |

---

## ⚡ Current Status & Build Editions

| Edition | Version | Status | Primary Target |
| :--- | :--- | :--- | :--- |
| **Windows Desktop Installer** | `v1.2.0` | **Stable** | Windows 11 / 10 / Server (with Desktop icon) |
| **Windows 1-File Portable** | `v1.2.0` | **Stable** | USB Drives & Incident Response field kits |
| **Linux Standalone** | `v1.2.0` | **Stable** | Kali Linux, Debian, Ubuntu, Arch |
| **Debian / Ubuntu (.deb)** | `v1.2.0` | **Building** | Kali Linux forensics repositories |
| **Apple macOS (.dmg)** | `v1.2.0` | **In CI** | Apple Silicon (M1–M4) & Intel |
| **Android APK** | `v1.2.0` | **Roadmap** | Mobile Threat Hunting Edition |

---

## 🔬 Core Architectural Pillars

1. **Ephemeral Volatile RAM Enforcer**: Strict 10 MB memory ceiling. Disables Chromium application cache, GPU shader cache, and crash dumps.
2. **Multi-Route Proxy Multiplexing**: Independent per-tab routing for Tor (`9050`), WireGuard (`1080`), Burp Suite (`8080`), and Direct.
3. **ISO/IEC 27037 Court-Admissible Packaging**: Automated compilation of lossless viewport screenshots, rendered DOM snapshots, TLS certificate chains, and SHA-256 custody manifests.

---

## 📖 External Links & Portals
- **Official Web Portal**: [tojo54.github.io/hashscope](https://tojo54.github.io/hashscope/)
- **Creator Medium Publication**: [medium.com/@tojopthomas](https://medium.com/@tojopthomas)
- **GitHub Repository**: [github.com/tojo54/hashscope](https://github.com/tojo54/hashscope)