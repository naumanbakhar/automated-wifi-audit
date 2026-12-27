# Automated WiFi Audit

![Automated WiFi Audit — Python, PyQt5, Linux](docs/images/automated-wifi-audit-banner.jpg)

A Python and PyQt5 desktop project for wireless security assessment in controlled, explicitly authorized lab environments. It brings workflow state monitoring, network records, capture review and reporting into a dark-themed application interface.

The supplied application identifies itself as **Black Turbans Of Salam — WiFi Security Toolkit**, version 2.0. This repository uses **Automated WiFi Audit** as its project title.

## Overview

The application combines an automated assessment workflow with a visual workspace for monitoring progress, reviewing data and inspecting captured records. Its source includes background process management, environment checks, a structured log, and separate CSV and capture-result dialogs.

**Important:** The supplied code also contains active wireless testing and credential-audit functionality that can disrupt connectivity. Keep the project in an isolated, authorized environment and do not operate it on third-party networks. The original source has been preserved without adding new testing capabilities.

## Features

- Desktop GUI with a welcome screen, module launcher, and dark theme.
- Centralized workflow display with status and progress indicators.
- Network records table showing channels, encryption information and signal observations.
- CSV viewer with separate access-point, station and raw-data views.
- Capture review dialogs and optional Wireshark integration.
- Real-time log, execution state handling and process stop controls.

## Technology stack

| Component | Technology |
| --- | --- |
| Language | Python 3 |
| UI framework | PyQt5 / Qt |
| Platform | Linux |
| Data format | CSV and packet-capture files |
| Integrations | Linux wireless utilities, Aircrack-ng suite; optional Wireshark |

## Interface previews

The images below were rendered directly from the supplied PyQt5 layout using fictitious lab records. All wireless commands were blocked during screenshot capture, and no live wireless scan, password test or network disruption occurred.

### Audit workspace

![Offline audit dashboard](docs/images/audit-dashboard.png)

### Network records

![Synthetic network records](docs/images/network-records.png)

### CSV review

![CSV viewer with sample records](docs/images/csv-viewer.png)

## Repository contents

- `main.py` — Original user-provided Python source.
- `requirements.txt` — Python UI dependency.
- `.gitignore` — Excludes common local development, capture and credential-related artifacts.
- `docs/images/` — Project cover and offline interface previews.

## Responsible use and project status

This repository is intended for controlled and authorized testing and educational review. Never include real captures, private network details, credentials or logs in a repository. Review all source code, permissions and local regulations before using active testing functions.

The original Python source passed syntax parsing. The UI was rendered off-screen for documentation; hardware compatibility, actual wireless operations and end-to-end audit results have not been tested. This is a Linux desktop application, not a hosted web application.
