# 🔄 Generic Remake Tool V6

A comprehensive desktop application for managing ICCID-based SIM card remake operations with dual-control authentication, smart card integration, advanced reporting, and complete activity logging.

---

# 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technical Requirements](#technical-requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [First Run](#first-run)
- [Usage Guide](#usage-guide)
- [File Output Format](#file-output-format)
- [Security Features](#security-features)
- [Smart Card Integration](#smart-card-integration)
- [Application Workflow](#application-workflow)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Backup and Recovery](#backup-and-recovery)
- [Troubleshooting](#troubleshooting)
- [Performance Notes](#performance-notes)
- [Version History](#version-history)
- [License](#license)

---

# 📖 Overview

Generic Remake Tool V6 is designed for telecom and SIM card management operations where secure ICCID remake processing is required. The application provides controlled access using role-based authentication, smart card integration, automated report generation, and detailed activity tracking.

The tool helps operators efficiently process remake batches while maintaining strict operational security and audit compliance.

---

# ✨ Features

## ✅ Core Functionality

- **ICCID Management**
  - Parse ICCIDs from CSV and TXT files
  - Validate ICCID length and formatting
  - Detect duplicate ICCIDs automatically
  - Bulk processing support for large datasets

- **Dual-Control Authentication**
  - Requires simultaneous approval from:
    - Remake Generator
    - IPA Person
  - Prevents unauthorized remake generation
  - Session validation for sensitive operations

- **Smart Card Integration**
  - Read ICCID directly from physical SIM cards
  - Supports ISO APDU and GSM APDU commands
  - Auto-detect compatible smart card readers
  - Real-time card insertion detection

- **Excel Report Generation**
  - Generate CMS-PRD-F52 formatted reports
  - Automatic logo insertion
  - Batch-wise remake tracking
  - Timestamped report creation

- **IN File Generation**
  - Export selected ICCIDs for production systems
  - Retain complete original row data
  - Preserve input file formatting

- **Remove CSV Generation**
  - Automatically generate remaining ICCID list
  - Exclude selected remake ICCIDs
  - Useful for inventory reconciliation

---

## 👥 User Management (Admin Only)

- Create new user accounts
- Assign user roles:
  - Remake Generator
  - IPA Person
  - Admin
- Enable or disable accounts
- Reset or change passwords
- Prevent deletion of the final Admin account
- Password policy enforcement
- User activity monitoring

---

## 📊 Activity Log System

### Read-Only Audit Logging

- Immutable activity tracking
- Real-time event monitoring
- Advanced filtering options
- Export logs to CSV
- Search logs by:
  - Username
  - Category
  - Timestamp
  - Keywords

### Log Categories

| Category | Description |
|----------|-------------|
| LOGIN | User login events |
| LOGOUT | User logout events |
| FILE | File import/export operations |
| CARD | Smart card interactions |
| SELECT | ICCID selection events |
| GENERATE | Report generation events |
| SEARCH | Search operations |
| USER_MGMT | User management actions |
| ERROR | System and runtime errors |
| INFO | Informational events |
| SYSTEM | Internal application events |

---

## 🖥️ User Interface

- Split-panel operational layout
- Left panel for ICCID selection
- Right panel for selected remake preview
- Checkbox-based multi-selection
- Select-all header checkbox
- Search and quick-filter functionality
- Status indicators with color coding
- Auto-refresh smart card detection
- Responsive and operator-friendly design
- Dark mode compatible UI
- Progress indicators for large operations

---

# 💻 Technical Requirements

## Hardware Requirements

| Hardware | Requirement |
|----------|-------------|
| Smart Card Reader | PC/SC compatible reader |
| RAM | Minimum 4 GB |
| Processor | Intel i3 or equivalent |
| Storage | Minimum 500 MB free space |
| SIM Cards | ICCID-accessible cards |

---

## Software Requirements

| Component | Version |
|-----------|---------|
| Python | 3.9 or later |
| Windows OS | Windows 10/11 |
| Smart Card Driver | PC/SC compatible |

---

## Python Dependencies

```bash
pip install openpyxl cryptography pyscard pillow pandas tkintertable
```

### Dependency Details

| Package | Purpose |
|---------|---------|
| `openpyxl` | Excel report generation |
| `cryptography` | Credential encryption |
| `pyscard` | Smart card communication |
| `pillow` | Logo and image handling |
| `pandas` | CSV and data processing |
| `tkintertable` | Enhanced table display |

---

# ⚙️ Configuration

## Default File Paths

| Path | Purpose |
|------|---------|
| `D:\REMAKE-OUTPUT\` | Generated output files |
| `D:\logo.gif` | Application logo |
| `D:\Logo.png` | Window icon |
| `D:\CMS-PRD-F52_Remake_Batch_Card.xlsx` | Excel template |
| `D:\REMAKE-OUTPUT\activity_log.csv` | Activity log storage |

### Recommended Folder Structure

```text
D:\
│
├── REMAKE-OUTPUT
│   ├── Reports
│   ├── IN_FILES
│   ├── REMOVE_FILES
│   └── Logs
│
├── Templates
│   └── CMS-PRD-F52_Remake_Batch_Card.xlsx
│
└── Assets
    ├── logo.gif
    └── Logo.png
```

---

# 🚀 Installation

## 1. Clone Repository

```bash
git clone https://github.com/yourusername/generic-remake-tool.git
cd generic-remake-tool
```

---

## 2. Create Virtual Environment

```bash
python -m venv venv
```

### Activate Environment

#### Windows

```bash
venv\Scripts\activate
```

#### Linux/macOS

```bash
source venv/bin/activate
```

---

## 3. Install Dependencies

```bash
pip install -r requirements.txt
```

Or manually:

```bash
pip install openpyxl cryptography pyscard pillow pandas tkintertable
```

---

## 4. Run Application

```bash
python main.py
```

---

# 🔐 First Run

On the first application launch:

1. Default admin account is created
2. Configure output directories
3. Verify smart card reader detection
4. Add operational users
5. Import Excel template

### Default Credentials

```text
Username: admin
Password: admin123
```

⚠️ Change the default password immediately after first login.

---

# 📘 Usage Guide

## Step 1: Login

- Enter valid credentials
- Dual authorization required for remake generation
- User role displayed after login

---

## Step 2: Import ICCID File

Supported formats:

- CSV
- TXT

### Import Features

- Auto ICCID parsing
- Duplicate detection
- Invalid row highlighting
- Row count validation

---

## Step 3: Select ICCIDs

Selection methods:

- Individual checkbox selection
- Bulk select/deselect
- Search-based selection
- Smart card scan addition

---

## Step 4: Smart Card Reading

Insert SIM card into reader.

The application will:

- Detect card automatically
- Read ICCID using APDU commands
- Match against loaded records
- Highlight matching entry

---

## Step 5: Generate Output Files

### Available Outputs

| File Type | Description |
|----------|-------------|
| Excel Report | CMS-PRD-F52 report |
| IN File | Selected ICCIDs |
| Remove CSV | Remaining ICCIDs |
| Activity Export | Audit log export |

Generated files include timestamps for traceability.

---

# 📂 File Output Format

## Example Output Files

```text
REMAKE_REPORT_20260508_101530.xlsx
REMAKE_IN_20260508_101530.csv
REMOVE_LIST_20260508_101530.csv
ACTIVITY_LOG_EXPORT_20260508_101530.csv
```

---

# 🔒 Security Features

## Authentication Security

- Encrypted password storage
- Role-based access control
- Dual-user authorization
- Account lock support
- Session timeout protection

## Data Security

- Immutable activity logs
- File integrity validation
- Secure export generation
- Audit-ready operation history

## Encryption

The application uses:

- Fernet symmetric encryption
- Secure password hashing
- Protected credential storage

---

# 💳 Smart Card Integration

## Supported APDU Modes

| Mode | Description |
|------|-------------|
| ISO APDU | Standard smart card communication |
| GSM APDU | GSM SIM specific communication |

## Reader Compatibility

Supports most PC/SC compatible readers including:

- ACS Readers
- HID Omnikey
- Gemalto Readers
- Identiv Readers

---

# 🔄 Application Workflow

```text
Login
   ↓
Load ICCID File
   ↓
Select ICCIDs
   ↓
Optional Smart Card Verification
   ↓
Dual Authorization
   ↓
Generate Reports
   ↓
Export Files
   ↓
Activity Logging
```

---

# ⌨️ Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| Ctrl + O | Open input file |
| Ctrl + S | Generate output |
| Ctrl + F | Search ICCID |
| Ctrl + A | Select all ICCIDs |
| Ctrl + L | Open activity logs |
| F5 | Refresh smart card status |
| Esc | Clear selection |

---

# 💾 Backup and Recovery

## Recommended Backup Items

- User database
- Activity logs
- Excel templates
- Generated reports
- Configuration files

## Backup Frequency

| Data Type | Recommended Frequency |
|-----------|----------------------|
| Logs | Daily |
| User Database | Weekly |
| Reports | After generation |
| Templates | Monthly |

---

# 🛠️ Troubleshooting

## Smart Card Reader Not Detected

### Solution

- Verify reader drivers are installed
- Reconnect USB device
- Restart application
- Check PC/SC service status

---

## Excel Report Generation Failed

### Solution

- Verify template path exists
- Ensure Excel file is not open
- Check write permissions

---

## Login Failure

### Solution

- Verify username and password
- Check if account is disabled
- Reset password via Admin account

---

## Missing Python Modules

### Solution

```bash
pip install -r requirements.txt
```

---

# ⚡ Performance Notes

- Recommended maximum CSV size: 100,000 rows
- Smart card reading speed depends on reader hardware
- SSD storage improves report generation speed
- Large logs should be archived periodically

---

# 🆕 Version History

## V6.0

### Added

- Complete activity logging system
- Smart card auto-detection
- Dual-control authentication
- Enhanced Excel report generation
- User management panel
- Search-based ICCID selection
- Immutable audit logging

### Improved

- Faster CSV processing
- Better UI responsiveness
- Improved error handling
- Optimized export generation

### Fixed

- Duplicate ICCID detection issues
- Session timeout bugs
- Smart card communication stability

---

# 📄 License

This project is intended for internal enterprise operational use.

Unauthorized distribution or modification may be restricted according to organizational policies.

---

# 👨‍💻 Author

Generic Remake Tool V6 Development Team

---

# 📧 Support

For issues, enhancements, or deployment support:

```text
support@yourcompany.com
```

---

# ✅ Future Enhancements

- Database integration
- API-based ICCID validation
- Multi-language support
- PDF report generation
- Real-time dashboard analytics
- Remote smart card reader support
- Automated backup scheduling
- QR code integration for batch tracking

---

# 🎯 Summary

Generic Remake Tool V6 provides a secure and efficient solution for ICCID remake operations with enterprise-grade authentication, audit tracking, smart card integration, and automated reporting.


