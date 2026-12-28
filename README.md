# 🗂️ Windows Tools & Utilities Reference

A categorized list of commonly used Windows folders, tools, and commands for quick access, troubleshooting, and optimization.

---

## 📁 File & Folder Use

| Command/Path     | Description                     |
|------------------|---------------------------------|
| `explorer`       | Opens File Explorer             |
| `%userprofile%`  | User's profile directory        |
| `%appdata%`      | AppData\Roaming folder          |
| `.`              | Current directory               |
| `..`             | Parent directory                |
| `recent`         | Recent files folder             |

---

## 🛠️ Utility Tools

| Tool             | Description                     |
|------------------|---------------------------------|
| `notepad`        | Basic text editor               |
| `write`          | WordPad                         |
| `mspaint` / `pbrush` | Microsoft Paint            |
| `calc`           | Calculator                      |
| `snippingtool`   | Snipping Tool (screenshots)     |
| `osk`            | On-Screen Keyboard              |

---

## 🖥️ System Check & Specification

| Command          | Function                         |
|------------------|----------------------------------|
| `dxdiag`         | DirectX Diagnostic Tool          |
| `msinfo32`       | System Information               |
| `winver`         | Windows Version                  |
| `cmd`            | Command Prompt                   |
| `powershell`     | Windows PowerShell               |

---

## 🧹 Cleanup & Performance Boost

| Tool/Path        | Purpose                          |
|------------------|----------------------------------|
| `cleanmgr`       | Disk Cleanup Utility             |
| `%temp%` / `temp`| Temporary files folder           |
| `prefetch`       | Prefetched files cache           |
| `msconfig`       | System Configuration Utility     |
| `scandisk`       | Disk error checker               |
| `defrag`         | Disk defragmenter                |

---

## ⚙️ Settings & Utility

| Tool             | Description                      |
|------------------|----------------------------------|
| `control`        | Control Panel                    |
| `appwiz.cpl`     | Programs & Features              |
| `services.msc`   | Windows Services Manager         |
| `taskmgr`        | Task Manager                     |
| `sysedit`        | System Configuration Editor      |
| `regedit`        | Registry Editor                  |
| `cliconfg`       | SQL Server/ODBC Config Tool      |
| `mobsync`        | Offline Files Manager            |
| `sfc`            | System File Checker              |
| `hwinfo` / `hwinfo /ui` | Hardware Info Tool        |

---

## 🌐 Network & Browser

| Tool/Command       | Description                    |
|--------------------|--------------------------------|
| `ncpa.cpl`         | Network Connections            |
| `inetcpl.cpl`      | Internet Properties            |
| `ping google.com` | Test internet connectivity      |
| `ftp`              | File Transfer Protocol         |
| `chrome`           | Open Google Chrome             |

---

## 🛠️ Fix: Taskbar Icons Not Showing

To fix missing taskbar icons in Windows:

### 📂 Registry Path

```bash
Computer\HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Shell\Update\Packages
```

### 📝 Steps

1. Open Registry Editor (`regedit`)
2. Navigate to the path above
3. Right-click in the right pane > **New > DWORD (32-bit) Value**
4. Set the name to: `UndockingDisabled`
5. Right-click the value > **Modify**
6. Set:
   - **Base:** Decimal  
   - **Value:** `1`
7. **Restart your computer**

---

> ✅ Use these tools responsibly and always back up the registry before making changes.

## Star History

<a href="https://www.star-history.com/?repos=abdullah-al-faahim%2Fwinruncommands&type=date&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=abdullah-al-faahim/winruncommands&type=date&theme=dark&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=abdullah-al-faahim/winruncommands&type=date&legend=top-left" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=abdullah-al-faahim/winruncommands&type=date&legend=top-left" />
 </picture>
</a>
