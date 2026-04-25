# credhound | Credential Forensics Suite

## 1. Tool Overview

credhound is a PyQt5-based forensic analysis tool designed for authorized security auditing and local system inspection. It scans files and directories for potentially sensitive patterns such as emails, tokens, API keys, hashes, and other exposed secrets.

The tool also includes modules for analyzing browser-related artifacts and generating structured forensic reports for review purposes. It is intended strictly for educational and authorized penetration testing / security research environments.

---

## 2. Installation Instructions

1. Clone or download the project folder.
2. Ensure Python 3.8+ is installed.
3. Open a terminal in the project directory.
4. Install dependencies using:

```bash
pip install -r requirements.txt
```

---

## 3. Dependencies and Prerequisites

### Required Python Packages:

* PyQt5
* reportlab

### From requirements.txt:

* PyQt5>=5.15
* reportlab>=3.6

### Standard Library Modules Used:

* os, re, glob, json, sys, datetime, threading

### Additional Modules (Project-specific):

* browser_parser (browser artifact analysis module)
* report_generator (report generation engine)

Ensure all project files are present before execution.

---

## 4. Execution Steps

1. Navigate to the project directory:

```bash
cd project_folder
```

2. Run the GUI application:

```bash
python gui.py
```

3. Inside the application:

   * Select scanning options from the interface
   * Start scan using the provided button
   * View detected findings in the results table
   * Generate a report using the report feature

---

## 5. Platform Compatibility

* Windows 10 / 11 (Recommended)
* Linux distributions (Kali, Ubuntu, etc.)
* macOS (with PyQt5 support)

Notes:

* Some browser artifact paths may differ depending on the operating system.
* Administrator/root privileges may be required for full system scanning.

---

## 6. Troubleshooting

### PyQt5 not found

```bash
pip install PyQt5
```

### reportlab errors

```bash
pip install reportlab
```

### Missing modules (browser_parser / report_generator)

Ensure all project files are present in the same directory as gui.py.

### No scan results appearing

* Verify selected scan scope
* Ensure target directories/files exist
* Check file permissions

### Permission issues

Run the application with sudo if accessing restricted directories.
