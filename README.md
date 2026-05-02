# 🛡️ ITsBadawi AI Log Analyzer

<div align="center">

![Version](https://img.shields.io/badge/Version-3.0-blue?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11-0078D4?style=for-the-badge&logo=windows)
![PowerShell](https://img.shields.io/badge/PowerShell-5.1%2B-5391FE?style=for-the-badge&logo=powershell)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)
![AI](https://img.shields.io/badge/AI-Groq%20LLaMA3-FF6B35?style=for-the-badge)

**A professional AI-powered Windows Event Log analyzer and auto-fix tool for IT Support Engineers.**

[Features](#-features) • [Requirements](#-requirements) • [Installation](#-installation) • [Usage](#-usage) • [Screenshots](#-screenshots) • [Auto-Fix Engine](#-auto-fix-engine) • [AI Integration](#-ai-integration) • [FAQ](#-faq)

</div>

---

## 📌 Overview

**ITsBadawi AI Log Analyzer** is a professional-grade PowerShell diagnostic tool designed for IT Support Engineers. It scans Windows Event Logs (System & Application), analyzes errors using a built-in Knowledge Base, and leverages AI (Groq LLaMA3) for unknown critical events — then generates a beautiful dark-mode HTML report.

The tool also includes an **Auto-Fix Engine** that automatically applies safe, non-destructive fixes for common Windows issues and generates a detailed fix report.

> Built by **Ahmed Badawi (ITsBadawi)** — designed to feel like a real-world IT utility used by system administrators.

---

## ✨ Features

| Feature | Description |
|---|---|
| 📊 **Event Log Analysis** | Scans System and/or Application logs with deduplication |
| 🕐 **Flexible Time Range** | Last Hour / 24 Hours / 3 Days / 7 Days |
| 🧠 **Knowledge Base** | 25+ known Windows Event IDs with causes and solutions |
| 🤖 **AI Analysis** | Groq LLaMA3 (free) for unknown critical events |
| 🔑 **Smart Key Management** | Save API key locally — enter once, reuse forever |
| 🌐 **Dark HTML Report** | Professional dark-mode report with live search filter |
| ⚙️ **Auto-Fix Engine** | 9 safe automated fixes applied in one click |
| 📋 **Fix Report** | Detailed success/failure report for every fix applied |
| 🚀 **One-Click Launch** | `.bat` files — no configuration needed |

---

## 💻 Requirements

| Requirement | Details |
|---|---|
| **OS** | Windows 10 or Windows 11 |
| **PowerShell** | Version 5.1+ (pre-installed on all modern Windows) |
| **Permissions** | Administrator (auto-requested by launcher) |
| **Internet** | Only needed for AI analysis (optional) |
| **API Key** | Free Groq API key (optional — for AI only) |

> ✅ No installation required. No dependencies. No .NET or extra software needed.

---

## 📁 File Structure

```
ITsBadawi_Tool/
├── ITsBadawi_AI_Log_Analyzer.ps1   # Main analyzer script
├── ITsBadawi_AutoFix.ps1           # Auto-Fix engine
├── RUN_ITsBadawi.bat               # Launcher for the analyzer
├── RUN_AutoFix.bat                 # Launcher for the auto-fix engine
└── README.md                       # This file
```

---

## 🚀 Installation

1. **Download** the ZIP file from the [Releases](../../releases) page
2. **Extract** all files into a single folder
3. That's it — no installation required

```
📁 ITsBadawi_Tool\
├── ITsBadawi_AI_Log_Analyzer.ps1
├── ITsBadawi_AutoFix.ps1
├── RUN_ITsBadawi.bat
├── RUN_AutoFix.bat
└── README.md
```

---

## 📖 Usage

### Running the Log Analyzer

1. Double-click **`RUN_ITsBadawi.bat`**
2. Click **Yes** on the UAC Administrator prompt
3. Follow the interactive menu:
   - Enter or skip your Groq API Key
   - Choose scan time range (1 Hour / 24 Hours / 3 Days / 7 Days)
   - Choose logs to scan (System / Application / All)
4. Wait for the analysis to complete
5. The HTML report opens automatically in your browser

### Running the Auto-Fix Engine

1. Double-click **`RUN_AutoFix.bat`**
2. Click **Yes** on the UAC Administrator prompt
3. The engine runs all 9 safe fixes automatically
4. A detailed fix report opens in your browser when complete

---

## 📸 Screenshots

### Main Report
> Dark-mode HTML report with event analysis, severity badges, and confidence levels

### Auto-Fix Report
> Color-coded success/failure results for each fix applied

---

## ⚙️ Auto-Fix Engine

The Auto-Fix Engine applies **9 safe, non-destructive fixes** automatically:

| # | Fix | Command | Safe? |
|---|---|---|---|
| 1 | Flush DNS Cache | `ipconfig /flushdns` | ✅ |
| 2 | Sync System Time | `w32tm /resync /force` | ✅ |
| 3 | Rebuild Performance Counters | `lodctr /r` | ✅ |
| 4 | Restart Critical Services | `Start-Service` | ✅ |
| 5 | Restart VSS Service | `Restart-Service VSS` | ✅ |
| 6 | Trigger Windows Update | `UsoClient StartScan` | ✅ |
| 7 | Disk Online Scan | `Repair-Volume -Scan` | ✅ |
| 8 | SFC System File Scan | `sfc /scannow` | ✅ |
| 9 | Reset Winsock & IP Stack | `netsh winsock reset` | ✅ |

> ⚠️ A **system reboot** is recommended after running the Auto-Fix Engine to fully apply all changes.

### What the Auto-Fix Engine does NOT do

- ❌ No registry modifications
- ❌ No driver installations
- ❌ No file deletions
- ❌ No format or partition operations
- ❌ No changes that require manual rollback

---

## 🤖 AI Integration

The tool integrates with **Groq API** (free) using the `llama-3.3-70b-versatile` model.

### When is AI used?

AI analysis is triggered **only** when:
- The event is **not found** in the Knowledge Base
- The severity is **Critical**

AI is **NOT** used for:
- Info or Warning events
- Known events (already in Knowledge Base)

### Getting a Free Groq API Key

1. Go to [console.groq.com](https://console.groq.com)
2. Create a free account (no credit card required)
3. Click **API Keys** → **Create API Key**
4. Copy the key (starts with `gsk_...`)
5. Paste it when the tool asks on first run

> The key is saved locally at `%APPDATA%\ITsBadawi\groq_key.txt` and reused automatically.

### AI Prompt Design

```
System: "You are a senior IT support engineer.
         Analyze Windows Event Logs.
         Respond EXACTLY in this format:
         Cause: <short cause>
         Solution: <clear fix>"

User: "Event ID: {id}
       Source: {source}
       Level: {level}
       Message: {first 500 chars}"
```

---

## 📚 Knowledge Base

The tool includes a built-in Knowledge Base with 25+ known Windows Event IDs:

| Event ID | Source | Issue |
|---|---|---|
| 7023 | Service Control Manager | Service terminated unexpectedly |
| 7009 | Service Control Manager | Service timeout |
| 7034 | Service Control Manager | Service crashed |
| 7000 | Service Control Manager | Service failed to start |
| 10016 | DistributedCOM | DCOM permission error |
| 1014 | DNS Client | DNS resolution failure |
| 41 | Kernel-Power | Unexpected reboot |
| 6008 | EventLog | Unexpected shutdown |
| 1000 | Application Error | Application crash |
| 1001 | Windows Error Reporting | BSOD captured |
| 55 | NTFS | File system corruption |
| 36 | W32Time | Time sync failure |
| 153 | disk | Disk controller error |
| 5719 | NETLOGON | Domain controller unreachable |
| 20 | Windows Update | Update download failed |
| 219 | Kernel-PnP | Driver problem |
| 167 | Hyper-V | Hypervisor warning |
| ... | ... | ... |

---

## 🔒 Security & Privacy

- **No data is sent externally** except when AI is enabled and only the Event ID, Source, Level, and first 500 characters of the message are sent to Groq
- **API key is stored locally** in your AppData folder, never transmitted elsewhere
- **No telemetry** — the tool does not phone home
- **Open source** — all code is visible and auditable

---

## 🛠️ Troubleshooting

### Tool closes immediately
- Make sure you are running `RUN_ITsBadawi.bat`, not the `.ps1` directly
- The bat file handles Administrator elevation automatically

### "No events found"
- Try a longer time range (7 Days)
- Select "All" when choosing logs to scan

### AI returns errors
- Verify your Groq API key is correct at [console.groq.com](https://console.groq.com)
- Check internet connectivity
- The tool works without AI — Knowledge Base analysis is always available

### SFC scan says "cannot perform requested operation"
- This means Windows Resource Protection found issues but couldn't fix them
- Run `DISM /Online /Cleanup-Image /RestoreHealth` first, then retry SFC

### chkdsk / Repair-Volume access denied
- Make sure you launched via `RUN_AutoFix.bat` (runs as Administrator)
- Some drives may be locked — run `chkdsk C: /f` manually on next reboot

---

## 📋 Report Fields Explained

| Column | Description |
|---|---|
| **Time** | When the event occurred |
| **Event ID** | Windows Event identifier |
| **Source** | Component that generated the event |
| **Log** | System or Application log |
| **Severity** | Critical / Warning / Info |
| **Count** | How many times this event occurred |
| **Cause** | Root cause analysis |
| **Solution** | Recommended fix |
| **Confidence** | High (KB) / AI / Low |
| **Fix** | Auto-Fix available or manual required |

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

## 👤 Author

**Ahmed Badawi — ITsBadawi**

- 💼 IT Support Engineer
- 🐙 GitHub: [@ITsBadawi](https://github.com/ITsBadawi)

---

## 🌟 Support

If this tool helped you, please consider:
- ⭐ Starring the repository
- 🐛 Reporting bugs via [Issues](../../issues)
- 💡 Suggesting features via [Discussions](../../discussions)

---

<div align="center">

**Built with ❤️ for IT Support Engineers**

*ITsBadawi AI Log Analyzer v3.0*

</div>
