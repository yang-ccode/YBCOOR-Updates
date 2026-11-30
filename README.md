YBCOOR Updates
==============

This public repository contains compiled installers, standalone tools, and signed update feeds. The Revit C# source remains private.

Users install once, then receive an in-Revit notification. Nothing downloads or installs until the user clicks Update. No GitHub account is required. Reopen Revit to load a new version.

Standalone tools
----------------

### Revit Backup Cleaner 1.0.1

Windows 64-bit utility with a Vietnamese interface for reviewing and cleaning numbered Revit backup files such as `Model.0001.rvt` and `Model.0002.rvt`. Runs independently of Revit; the .NET runtime is included.

- [Download Windows installer](https://github.com/yang-ccode/YBCOOR-Updates/releases/download/revit-backup-cleaner-v1.0.1/RevitBackupCleaner-Setup-1.0.1-win-x64.exe)
- [Release notes](https://github.com/yang-ccode/YBCOOR-Updates/releases/tag/revit-backup-cleaner-v1.0.1)
- [Hướng dẫn sử dụng](revit-backup-cleaner/README.md)

Run the installer to install for the current Windows user. Includes a custom icon, Start Menu shortcut, optional Desktop shortcut (selected by default), and a Windows uninstall entry. Quarantine is the default cleanup mode and supports restoration through its journal. This standalone tool does not use or modify the signed in-Revit update channels above.

The earlier [1.0.0 portable ZIP](https://github.com/yang-ccode/YBCOOR-Updates/releases/tag/revit-backup-cleaner-v1.0.0) remains available.
