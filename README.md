# Remake-Generation-Tool
# Generic Remake Tool V6

A comprehensive desktop application for managing ICCID-based SIM card remake operations with dual-control authentication, smart card integration, and complete activity logging.

## Features

### Core Functionality
- **ICCID Management** - Parse and manage ICCIDs from CSV/TXT input files
- **Dual-Control Authentication** - Requires Remake Generator and IPA Person roles simultaneously
- **Smart Card Integration** - Read ICCID directly from physical SIM cards (supports ISO and GSM APDUs)
- **Excel Report Generation** - Create CMS-PRD-F52 formatted Excel files with logo insertion
- **IN File Generation** - Export selected ICCIDs with full original row data for remake production
- **Remove CSV Generation** - Export remaining ICCIDs (original minus selected)

### User Management (Admin Only)
- Create new users with role assignment (Remake Generator, IPA Person, Admin)
- Modify user roles and account status
- Delete users (with protection against deleting last Admin)
- Change passwords for any user

### Activity Log (Read-Only)
- Complete audit trail of all user actions
- Real-time log viewing with filtering by category, user, and search
- Statistics dashboard showing event counts by category
- Export logs to CSV (read-only export, original log unmodifiable)
- Categories: LOGIN, LOGOUT, FILE, CARD, SELECT, GENERATE, SEARCH, USER_MGMT, ERROR, INFO, SYSTEM

### User Interface
- Split-panel design with checkbox selection in left panel
- Right panel shows live view of all checked ICCIDs
- Bulk selection with checkbox header toggle
- Search with ability to add matches to remake selection
- Auto-read smart card detection
- Color-coded status indicators

## Technical Requirements

### Hardware
- Smart card reader (for SIM card reading functionality)
- SIM cards with ICCID accessible via APDU commands

### Software Dependencies

```bash
pip install openpyxl cryptography pyscard pillow
# 🔄 Generic Remake Tool V6

A comprehensive desktop application for managing ICCID-based SIM card remake operations with dual-control authentication, smart card integration, and complete activity logging.

## 📋 Table of Contents
- [Features](#features)
- [Technical Requirements](#technical-requirements)
- [Installation](#installation)
- [First Run](#first-run)
- [Usage Guide](#usage-guide)
- [File Output Format](#file-output-format)
- [Security Features](#security-features)
- [Troubleshooting](#troubleshooting)
- [Version History](#version-history)

## ✨ Features

### Core Functionality
- **ICCID Management** - Parse and manage ICCIDs from CSV/TXT input files
- **Dual-Control Authentication** - Requires Remake Generator and IPA Person roles simultaneously
- **Smart Card Integration** - Read ICCID directly from physical SIM cards (supports ISO and GSM APDUs)
- **Excel Report Generation** - Create CMS-PRD-F52 formatted Excel files with logo insertion
- **IN File Generation** - Export selected ICCIDs with full original row data for remake production
- **Remove CSV Generation** - Export remaining ICCIDs (original minus selected)

### User Management (Admin Only)
- Create new users with role assignment (Remake Generator, IPA Person, Admin)
- Modify user roles and account status
- Delete users (with protection against deleting last Admin)
- Change passwords for any user

### Activity Log (Read-Only)
- Complete audit trail of all user actions
- Real-time log viewing with filtering by category, user, and search
- Statistics dashboard showing event counts by category
- Export logs to CSV (read-only export, original log unmodifiable)
- Categories: LOGIN, LOGOUT, FILE, CARD, SELECT, GENERATE, SEARCH, USER_MGMT, ERROR, INFO, SYSTEM

### User Interface
- Split-panel design with checkbox selection in left panel
- Right panel shows live view of all checked ICCIDs
- Bulk selection with checkbox header toggle
- Search with ability to add matches to remake selection
- Auto-read smart card detection
- Color-coded status indicators

## 💻 Technical Requirements

### Hardware
- Smart card reader (for SIM card reading functionality)
- SIM cards with ICCID accessible via APDU commands

### Software Dependencies

| Package | Purpose |
|---------|---------|
| `openpyxl` | Excel file generation and manipulation |
| `cryptography` | User credential encryption (Fernet symmetric encryption) |
| `pyscard` | Smart card communication (optional - card reading disabled if missing) |
| `pillow` | Image handling for logos and icons |

### File Paths (Configurable in source)

| Path | Purpose |
|------|---------|
| `D:\REMAKE-OUTPUT\` | Default output directory for generated files |
| `D:\logo.gif` or `D:\Logo.png` | Application logo and window icon |
| `D:\CMS-PRD-F52_Remake_Batch_Card.xlsx` | Master Excel template |
| `D:\REMAKE-OUTPUT\activity_log.csv` | Activity log storage |

## 🚀 Installation

### 1. Clone the repository
```bash
git clone https://github.com/yourusername/generic-remake-tool.git
cd generic-remake-tool
