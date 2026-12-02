<h1 align="center">Ibm SPSS - Statistical Analysis and Data Modeling Suite on Windows 10/11</h1>

<p align="center"><i>IBM SPSS Statistics is a statistical analysis and data modeling application for Windows 10 and 11. It supports regression, ANOVA, data visualization, and syntax scripting for academic and market research workflows. This page describes the Windows client build and its configuration surface.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-166534?style=flat&labelColor=161b22" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Ibm SPSS on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://bnavarro521.github.io/ibm-spss-win/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Overview

IBM SPSS Statistics is a desktop application for statistical analysis, data modeling, and reporting. The Windows build runs the Statistics Viewer, Data Editor, and Syntax Editor as native processes and reads data from spreadsheets, databases, and SPSS .sav files through an installed driver layer.

The Windows client writes its settings under the user's AppData profile, keeps session logs in the local application data folder, and stores shared assets under ProgramData when installed for all users. Installation scope, license activation, and the choice between local and network license servers are decisions the user makes; the installer pre-configures default paths, the Python and R integration hooks, and the file associations for .sav and .spv documents.

## Capabilities

* Registers the Statistics Viewer, Data Editor, and Syntax Editor as separate executables launched from the Start menu and file associations.
* Installs ODBC drivers for reading Access, SQL Server, and Oracle sources directly into the Data Editor.
* Runs the bundled Python 3 and R runtimes through the extension hub when SPSSINC and R integration packages are present.
* Writes session logs and output to the location set in Edit > Options > File Locations on the local filesystem.
* Provides a syntax editor that executes command syntax against the open dataset and logs each run to the Output Viewer.
* Connects to a network license manager over TCP port 27000 when the local license file is absent.
* Saves charts and tables to .spv, .pdf, and .docx output formats from the Export dialog.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 version 1809 | Windows 11 22H2 |
| CPU | 2 cores, 2.0 GHz | 4 cores, 2.5 GHz |
| RAM | 8 GB | 16 GB |
| Display | 1024 x 768 | 1920 x 1080 |
| Storage | 4 GB free | 10 GB free |
| License server port | TCP 27000 | TCP 27000 with redundant manager |

## Edition Comparison

| Edition | Dataset limit | Python and R integration | Network license | Best for |
|---------|---------------|--------------------------|-----------------|----------|
| Base | 2 GB in memory | Included | Optional | Coursework and single-user analysis |
| Standard | 8 GB in memory | Included | Included | Departmental research with shared licenses |
| Professional | No fixed limit | Included with extension hub | Included | Market research teams running large surveys |
| Premium | No fixed limit | Included, plus text analytics | Included, plus failover | Organizations combining survey and text data |

Choose Base or Standard when the working datasets fit in memory and a single analyst drives the session. Pick Professional or Premium when surveys exceed the in-memory threshold or when the analysis pipeline mixes structured and unstructured text across a team.

## Configuration Reference

Settings, logs, and plugins sit under the user and shared profiles on the local disk.

| Path | Purpose |
|------|---------|
| `%APPDATA%\IBM\SPSS\Statistics\<version>\` | Per-user options, recent files, and window layout |
| `%LOCALAPPDATA%\IBM\SPSS\Statistics\<version>\Logs\` | Session and syntax execution logs |
| `%PROGRAMDATA%\IBM\SPSS\Statistics\<version>\` | Shared license files and extension hub packages |
| `%APPDATA%\IBM\SPSS\Statistics\<version>\Extensions\` | Installed Python and R extension bundles |
| `%LOCALAPPDATA%\IBM\SPSS\Statistics\<version>\Cache\` | Temporary output and chart render cache |
| `%PROGRAMFILES%\IBM\SPSS\Statistics\<version>\` | Application binaries and bundled runtime libraries |

## Everyday Usage

* Open the Data Editor from the Start menu, then use File > Open > Data to load a .sav or Excel file into the active dataset.
* Run Analyze > Regression > Linear from the menu bar to fit a model and send the output to the Viewer.
* Open the Syntax Editor and paste a command block, then press Ctrl+R to execute it against the open dataset.
* Use Edit > Options > File Locations to change the output directory before exporting charts or tables.

## FAQ

### Can SPSS connect to a license server on another machine?

Yes. Set the license manager hostname in the License Authorization Wizard, and the client contacts the manager on TCP port 27000. If the local license file exists, the client uses it first and skips the network check.

### Where does SPSS store the extension packages installed from the hub?

Extension bundles land under `%APPDATA%\IBM\SPSS\Statistics\<version>\Extensions\` for the current user, or under the ProgramData shared path when installed for all users. The Extension Hub dialog lists what is installed and where.

### Can I run syntax in batch mode from the Windows command line?

Yes. The statistics executable accepts a syntax file and an output path as arguments, runs the commands without the graphical interface, and writes results to the specified .spv file. This is the usual path for scheduled or scripted runs.

### What happens to open datasets when the network license manager goes offline?

The client keeps working for the grace period configured on the license manager. After that period, new sessions fail to authenticate and the application shows the license error dialog until the manager is reachable again.

## Notes

IBM SPSS Statistics is a trademark of International Business Machines Corporation. This page documents the Windows client build and configuration paths; it is not affiliated with or endorsed by IBM. Version-specific behavior may differ.