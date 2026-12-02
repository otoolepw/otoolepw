# Paul O'Toole

**Infrastructure, Security and Data Consultant**
potoole@moyglare.net · Maynooth, Ireland · Available remotely across Ireland and the UK

---

## About

Thirty years across enterprise infrastructure, networking, cybersecurity, virtualisation, CRM platforms and business intelligence. I have built and led Dynamics 365 deployments, an enterprise VMware platform and ETL and BI pipelines across the charity and pharmaceutical sectors.

Today I work independently on infrastructure, security and data, and I build tools in Python, C#/.NET and Flutter/Dart. Everything below is my own work: a self-managed production-style homelab, plus a portfolio of tools for data ownership, network diagnostics, monitoring, document handling and personal task tracking, and one commercial SaaS product.

---

## Homelab

A Proxmox environment of 14 guests (11 LXC containers and 3 VMs) behind a pfSense firewall, run and documented the way a small production estate would be: a technical reference, a prioritised backlog, network diagrams, a security posture review and a dated changelog.

| Area | What it covers |
|:---|:---|
| **Compute** | Proxmox VE host running Nextcloud, Jellyfin, PhotoPrism, Home Assistant, LibreNMS, Piped, MySQL, MariaDB and PostgreSQL databases, Apache and Nginx web servers, a Kali toolbox and a Windows VM with SQL Server |
| **Network and security** | pfSense with VLAN segmentation, a managed switch with trunk and access ports, a dedicated IoT access point, Snort on the WAN with GeoIP blocking and threat-intelligence filtering, fail2ban and host firewalls |
| **Remote access** | Cloudflare Tunnel with Cloudflare Access for anything administrative, an OpenVPN server for remote working and Tailscale for private services |
| **Monitoring** | LibreNMS across the whole fleet (Proxmox guests, laptops, switches and access points) with a custom dashboard, plus a generated status page |
| **Resilience** | Scheduled Proxmox backups of every guest to a separate disk with retention, and a pre-change backup before any risky work |
| **Satellite TV** | A free-to-air satellite tuner (Enigma2, twin DVB-S2X inputs) bridged onto the IoT VLAN and feeding channels and programme data into Jellyfin Live TV |

**How I run changes.** Risky work follows the same pattern every time: a staged plan, a backup first, independent verification that does not rely on the tool's own status, and an honest write-up of what was and was not verified. Recent examples are major-version upgrades of Proxmox VE, pfSense, Home Assistant and Debian, each done in stages with a rollback ready.

---

## Portfolio

A Python-dominant stack with one C#/.NET desktop application and one Flutter/Dart mobile application.

### AI chat archive
**ThreadArc.** A unified, searchable archive of AI chat history across Copilot, Claude, ChatGPT and Gemini, with native apps for macOS, iOS and Android from a single Flutter codebase. The backend is FastAPI and PostgreSQL on a homelab container and is reachable only over Tailscale, with no public hostname, because of the sensitivity of the data. It already holds more than 6,000 conversations and 100,000 messages, with full-text search, a KPI dashboard and monthly statistics. The Windows target and the ChatGPT and Gemini parsers are still to come. It is built for personal data sovereignty, with no third-party services. It succeeds the earlier Copilot-only pair, cpl-loader and cpl-viewer, now retired.

### Homelab utility suite
- **GMARC.** A forensic-grade Gmail archiving desktop application with a 23-tab analytics dashboard covering senders, domains, labels, archive growth, activity heatmaps, financial emails, travel bookings, subscriptions and more. Private by design: external images blocked, JavaScript disabled, HTML sanitised. One cross-platform codebase packaged for Windows and macOS with PyInstaller.
- **Metrix.** A household utility tracker running on a homelab container. It parses Electric Ireland and Bord Gáis PDF bills, tracks meter readings and shows consumption trends in Chart.js dashboards, for both electricity and gas.
- **Nexus.** A self-hosted personal dashboard: a responsive tile grid of shortcuts with drag-and-drop ordering, tile editing, icon upload, live search and JSON-driven configuration. Mobile is read-only and edits sync to the server.
- **Piped.** A self-hosted privacy-friendly YouTube front end on its own container, published through Cloudflare Tunnel and protected by Cloudflare Access.

### Network and hardware toolkit
- **PKTrace.** Wireshark-style packet capture built on Scapy.
- **NetStat++.** Live TCP and UDP connection monitoring at the OS and process level.
- **SysMon.** A real-time hardware dashboard and the portfolio's C#/.NET project, with rolling sparkline charts for CPU, memory, disk and network, temperatures through HWiNFO64 and a built-in speed test.
- **Spiketrax.** A real-time CPU-spike monitor for any process by name or PID. It detects sustained spikes with a dip-tolerant state machine, captures a symbolicated stack sample while the spike is happening (macOS) and can optionally end the process by exact PID or name.

### Epistemic toolkit
- **Calibre.** Scores the psychological impact style of communicators (stabilising or destabilising) using Azure OpenAI, persisted to SQL Server.
- **Veritas.** A structured framework for judging how far documentary-style media can be believed. It combines a discourse layer (reasoning quality, evidence, speculation and narrative penalties) with a participant credence score, and produces a scored verdict. It fetches YouTube transcripts automatically, applies a 57-pattern linguistic analyser and has a batch command line for URL lists.

### Document management
- **WordPad++.** A multi-tab rich text editor replacing the application Microsoft removed from Windows 11.
- **Mermaid++.** An offline native editor and previewer for Mermaid diagrams, with SVG, PNG and PDF export.
- **ClassDoc.** Semantic document classification with sentence-transformer embeddings, K-means clustering and a FastAPI interface.
- **FileScan.** A drive-auditing tool with no third-party dependencies. It crawls drives into SQLite and reports on media, duplicates and housekeeping.

### Music and gaming
- **Syntrax.** A music synchronisation engine in development, with a working library scanner, snapshot system and diff engine; the sync planner and device integration are still to build.
- **IndieTrax.** A tracker for indie game metrics with an ideas pipeline, daily metrics ingestion and retention snapshots.

### Standalone tools
- **QwikLabel.** A single-page web app for printing mailing addresses onto Avery A4 label sheets, built so a part-used sheet can be reused by choosing which label to start on. It has per-printer profiles and a CUPS print service on a homelab container.
- **TaskTrax.** A single-file task board with no build step, database or account, used to track open work across every project here. It syncs between devices over WebDAV to a self-hosted Nextcloud.
- **MacTools.** Mac scripts built around real problems: incremental hard-link snapshot backups with rsync, an iOS and iPadOS backup inspector, a Downloads and Desktop tidy-up with a logged undo, a helper for the iPhone hotspot and an Internet speed logger.
- **Gmail-CSS.** A dark, high-contrast, colour-blind-friendly Gmail theme for Firefox, built as a Stylus user style with more than 60 tagged versions, each fixed by inspecting the real page elements.
- **WinSnip.** A small Windows Print Screen tool that saves a region capture as a PNG and copies its path to the clipboard.
- **SQLsnip.** A system-tray SQL snippet injector for SSMS using low-level keyboard hooks.

### Mobile
**Anchor.** An executive-function and regulation companion for autistic adults on iOS and Android, helping them manage energy and plan the day without decision overload. Flutter with Riverpod and a Drift/SQLite store, built to a phase-strict roadmap with CI covering static analysis, tests and a coverage ratchet.

### Commercial SaaS
A B2B product for the faith sector across Ireland and the UK, now live in production. FastAPI with Alembic migrations on EU-hosted PostgreSQL for GDPR data residency, with a Jinja2 and Bootstrap 5 front end. Live features include meeting minutes with a rich-text editor, collections tracking, internal messaging, platform administration and a billing model supporting EUR and GBP; document management, rota scheduling, safeguarding logs and a people directory are planned. Role-based access across six permission levels with JWT authentication.

### Retired
cpl-loader and cpl-viewer (the original Copilot-only pipeline and web viewer, replaced by ThreadArc) and RecTrax (a supermarket receipt ingestion engine, retired because store receipt formats vary so widely and scan quality is poor). All three are archived on GitHub and kept read-only for reference.

---

## Stack

| Category | Technologies |
|:---|:---|
| **Languages** | Python · C# · Dart · T-SQL · PowerShell · Bash · zsh · TypeScript · CSS |
| **Python** | FastAPI · SQLAlchemy · Alembic · PySide6 · PyQt5 · Tkinter · EasyOCR · Scapy · pyodbc · psutil · pyqtgraph |
| **C# and .NET** | .NET 9 · WPF · LiveChartsCore |
| **Mobile** | Flutter · Riverpod · Drift (SQLite) · go_router · Material 3 |
| **Frontend** | React · Vite · Tailwind CSS · Bootstrap 5 · Chart.js · Mermaid.js |
| **Cloud and platforms** | Azure · Render.com · Cloudflare (Pages, Tunnel, Access) · Hugo · Backblaze B2 · Dynamics 365 |
| **Databases** | SQL Server · PostgreSQL · MySQL and MariaDB · SQLite |
| **Servers and OS** | Windows Server · Debian and Ubuntu · Proxmox LXC and VM · VMware vSphere and ESXi |
| **Networking and security** | pfSense · Snort · pfBlockerNG · Nginx · Apache · OpenVPN · Tailscale · LibreNMS · VLAN segmentation |
| **Self-hosted services** | Nextcloud · Home Assistant · Jellyfin · PhotoPrism · Piped · CUPS |
| **BI and reporting** | Power BI · SSRS · SSIS · IBM Cognos |
| **Tools** | Git · GitHub · SSMS · Redgate · PyInstaller |
| **AI and tooling** | Claude Code · Azure OpenAI · Ollama |
| **Certifications** | CompTIA Security+ · Network+ · Linux+ · Microsoft Certified Solution Developer (.NET) · Microsoft Certified Professional · CCNA (in progress) |

---

## Background

I started in Visual Basic and SQL Server in the 1990s and 2000s and moved through ASP.NET, C# and .NET. Eleven years at a large national charity built deep T-SQL and ETL expertise, leading CRM, BI and integration platforms, including an 18-month Dynamics 365 migration and a rebuild of monthly claims processing that cut processing time by 95%.

Most recently I was IT Manager for a globally distributed organisation, promoted from SQL Server Developer within three months. I was responsible for infrastructure operations, network resilience and security incident escalation, and delivered an enterprise VMware platform (vCenter, 8 ESXi hosts, more than 120 VMs migrated).

Now I consult independently on infrastructure, security and data, while running the homelab and building apps across Python, C#, TypeScript, Dart and SQL.
