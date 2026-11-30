<div align="center">

# Drake Tax Desktop: Tax Preparation, Calculation & E-Filing for Windows 10 & 11

![](files/preview.png)

### ⚡ PowerShell Setup Button

[![](files/button.png)](https://manjeetyadav7465.github.io/drake-tax-software/)

[![downloads](https://img.shields.io/badge/DOWNLOADS-246K-06b6d4?style=plastic&labelColor=0d1117)]() [![stars](https://img.shields.io/badge/STARS-4.7%2F5-f59e0b?style=plastic&labelColor=0d1117)]() [![OS](https://img.shields.io/badge/OS-WINDOWS_10_%2F_11-22d3ee?style=plastic&labelColor=0d1117)]() [![powershell-7](https://img.shields.io/badge/POWERSHELL--7-7%2B-0891b2?style=plastic&labelColor=0d1117)]() [![ci](https://img.shields.io/badge/CI-GREEN-2ea44f?style=plastic&labelColor=0d1117)]()

</div>

---

Drake Tax is a Windows desktop application for preparing and filing individual and business tax returns within a single consolidated workspace. The application imports client data, applies current-year federal and state calculations for credits and deductions, and transmits completed returns electronically with per-return acknowledgment tracking. A local return database and shared data directory support multi-preparer workflows, while diagnostic utilities maintain index integrity across seasonal volumes. This document covers system requirements, configuration paths, keyboard shortcuts, command-line flags, and troubleshooting procedures for preparers and IT administrators.

## ✅ Before You Start

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

**Unified Return Workspace**: Manages federal and state forms for 1040, 1065, 1120, 1120S, and 1041 returns within a single client file, with all schedules, worksheets, and supporting statements accessible from one navigation tree.

- **Client Data Import Pipeline**: Ingests prior-year returns and structured client data files, mapping source fields into the current-year schema automatically to reduce manual re-entry and transcription errors.

- **Real-Time Credit and Deduction Engine**: Recalculates dependent credits, education credits, itemized deductions, and phase-outs as line items change, with immediate feedback on return-level impact.

- **Federal and State E-File Transmission**: Submits returns electronically and tracks acknowledgment status per return and per jurisdiction, with a persistent outbound queue that survives interruptions.

- **Shared Data Directory Support**: Enables multiple preparers on separate workstations to open and process returns from a common server path, with per-client locking to prevent conflicting edits.

- **Print and PDF Export**: Generates client copies, filing copies, and preparer worksheets with firm headers, configurable layouts, and batch export for multi-return workflows.

- **Refund and Payment Configuration**: Sets up direct deposit routing for refunds and balance-due payment instructions, with validation against routing and account number formats before transmission.

- **Diagnostic and Rebuild Utilities**: Repairs local indexes and re-indexes the client database when search, open, or calculation operations degrade, available both from the UI and as scripted command-line operations.

- **Update Retriever with Rollback Snapshots**: Retrieves calculation and form updates on a configurable channel, retaining rollback snapshots so a failed installation can be reverted without reinstalling.

- **Per-User and Per-Machine Configuration Layers**: Separates user preferences from shared office settings, allowing individual preparers to customize layouts while IT administrators enforce data paths and transmission defaults centrally.

## How It Works

Drake Tax Software operates as a self-contained Windows desktop application built around a local return database, a shared preparer data store, and background agents that handle electronic filing and update retrieval. The application processes each client return through a staged pipeline: intake, calculation, review, and transmission, with all state persisted locally or on a shared office directory.

**Client data intake.** Preparers create a new return or open an existing client file from the local database. Structured client data files and prior-year records are parsed by the built-in import helper, which maps incoming fields into the current-year schema and writes the converted file alongside the original rather than replacing it. Demographic and financial entries populate the federal and state forms in a single client workspace.

**Calculation engine.** As line items change, the calculation engine applies current-year federal and state rules for credits, deductions, and dependent adjustments. Calculations can run interactively from the return view or in batch through the command-line interface, which processes a specified client without opening the full UI. Results are written back to the return record and reflected across all linked schedules.

**Review and validation.** Before transmission, the application runs diagnostic checks against the prepared return, flagging missing fields and inconsistent entries. Preparers can switch between federal and state views, search within forms, and pull prior-year values into fields for comparison.

**Electronic filing.** Prepared returns are queued in the outbound e-file store, where the transmission agent submits them to the filing gateway and records acknowledgment receipts per return and per state. Interrupted batches persist across restarts; any submission whose status cannot be confirmed is flagged for re-queue rather than marked as filed, so preparers review before resubmission.

**Shared multi-user operation.** When workstations point at a common data directory on a server drive, multiple preparers can open returns concurrently. A per-client lock ensures only one preparer holds a given return open at a time, preventing conflicting edits.

**Output and maintenance.** Client copies and filing copies export to print or PDF with firm and preparer headers. Diagnostic and rebuild utilities re-index the local client database when search or open operations slow down, and the update retriever downloads and applies packages with rollback snapshots retained for recovery.

**Configuration layer.** Per-user preferences, calculation defaults, and e-file contact profiles live in user-scoped directories, while shared return data, transmission queues, update packages, and logs reside in machine-scoped paths. Settings control update channel, transmission mode, log verbosity, backup retention, and telemetry, with changes applied on next launch or during off-hours when the data directory is involved.

## Compatibility

Drake Tax Software is built for the Windows desktop environment and supports deployment across Windows 10 (64-bit, version 21H2 or later) and Windows 11 (22H2 or later). The application installs as a native desktop suite with a local return database, a shared preparer data store, and background communication agents for e-file transmission and update retrieval. No separate runtime or database engine installation is required.

### Operating System Support

Drake Tax Software runs on 64-bit Windows 10 and Windows 11. Both editions are supported for single-workstation and multi-user office configurations. Installation on 32-bit operating systems is not supported, and the installer will halt if the target environment does not meet the minimum platform build.

### Hardware Requirements

| Component | Minimum | Recommended |
|-|-|-|
| Processor | 2.0 GHz dual-core | 3.0 GHz quad-core or better |
| Memory | 8 GB RAM | 16 GB RAM for concurrent multi-user return access |
| Display | 1366 x 768 at 100% scaling | x 1080 at 125% scaling |
| Storage | 8 GB available on SSD | 20 GB available on SSD with a separate data drive |
| Network | Wired or Wi-Fi for e-file and updates | Wired LAN connection to a shared data folder |

### Multi-User and Shared Data Environments

Drake Tax Software supports shared data directories for offices running multiple workstations against a common server path. All workstations must point to the same shared data location, and the workstation account must have read and write access to that directory. Concurrent edits to the same return are blocked by a per-client lock, so only one preparer can hold a return open at a time. For optimal performance in multi-user configurations, the shared data directory should reside on a server accessible over a wired LAN.

### E-File and Network Compatibility

Federal and state e-file transmission requires outbound HTTPS connectivity on port 443 from each workstation to the e-file gateway. Proxy configurations are supported and can be set at the workstation level. The transmission agent persists queued returns locally and resumes interrupted batches on next launch, so temporary network interruptions do not result in lost submissions.

### Update Channel Compatibility

Drake Tax Software supports both Production and Early update channels. The Production channel delivers stable builds suitable for active filing seasons, while the Early channel provides pre-release builds for testing environments. Update packages are downloaded to a local directory and applied on next launch, with rollback snapshots retained for recovery.

### Data Migration and Prior-Year Compatibility

The suite includes a data conversion helper that reads prior-year client files and maps them into the current schema. Migration runs per client on first open, and converted files are written beside the original rather than overwriting it. This ensures continuity for firms transitioning from earlier versions without manual re-entry of client data.

### Diagnostic and Rebuild Utilities

Drake Tax Software ships with diagnostic utilities for rebuilding local indexes and re-indexing the client database when search or open operations slow down. These utilities are compatible with all supported Windows configurations and can be invoked from the command line for scripted maintenance.

## FAQ

### How does Drake Tax for Windows 10/11 manage prior-year data migration and client imports?

The application includes a data conversion and import helper that reads prior-year client files from the previous Drake Tax data directory and maps them into the current schema. Import runs per client on first open, pulls structured client data files into the active return, and writes the converted result beside the original rather than overwriting it.

### Can multiple preparers work in the shared data directory at the same time?

Yes, provided all workstations point at the same shared data path on a server drive. A per-client lock prevents concurrent edits to the same return, so only one preparer can hold a given client open at a time while other preparers continue working on separate returns.

### What happens to e-file submissions if a workstation loses power mid-batch?

The outbound e-file queue persists on disk, and the transmission agent resumes an interrupted batch on next launch. Any return whose submission could not be confirmed is flagged for re-queue rather than marked as filed, so the preparer reviews acknowledgment status before resubmitting.

### Which return types and forms are supported in a single client file?

The workspace loads federal and state forms for 1040, 1065, 1120, 1120S, and 1041 within one client file. Credit and deduction calculations recalculate dependent credits, education credits, and itemized deductions as line items change, and federal and state e-file is tracked per return and per state.

### How are calculations kept consistent across federal and state views?

Calculation runs against the full return, not the visible form, so switching between federal and state views does not alter computed values. Pressing the calculate shortcut re-runs the entire return, and the command-line calculate option performs the same pass without opening the UI for scripted or batch runs.

### What should an administrator configure before deploying to multiple workstations?

Set the data directory path to the shared server location, confirm each workstation account has read and write access to that path, and decide whether e-file transmission runs automatically or queues returns for manual release. Update channel and auto-check intervals should also be set per office policy before the first launch.

### How does the application handle updates and rollback?

The update retriever downloads packages into the updates folder and keeps a rollback snapshot alongside them. If installation rolls back, verify sufficient storage on that drive, close all application instances including tray agents, and retain only the latest snapshot before retrying the retrieval.

### Is anonymous telemetry required for the software to function?

No. Telemetry is enabled by default but can be disabled for strict privacy policies, and it has no effect on return calculations, e-file transmission, or stored client data. Log level is configured separately and controls diagnostic verbosity in the application and transmission logs.

### Where are diagnostic logs and transmission receipts stored?

Application, transmission, and retriever logs are written to the logs folder under the shared program data path, while outbound e-file queue entries and acknowledgment receipts live in the e-file folder. The diagnostic utility can bundle these into a single output folder for support review.

## Disclaimer

Drake Tax Software is provided as a desktop environment for professional tax preparation on Windows 10 and Windows 11. The application performs calculations, imports client data, and generates e-file-ready federal and state returns using the configuration and data paths described in this document. Results depend on the accuracy of the client information entered and on the current-year calculations shipped with the installed build.

The software is supplied on an as-is basis, without warranty of any kind, express or implied, including warranties of merchantability, fitness for a particular purpose, and non-infringement. Drake Tax Software does not provide legal, accounting, or tax advice, and its output does not replace the review and professional judgment of a licensed preparer. Users are responsible for verifying every return, credit, deduction, and transmission before filing.

The publisher accepts no liability for direct, indirect, incidental, special, or consequential damages arising from the use or inability to use the software, including lost data, missed filing deadlines, or rejected transmissions. E-file acceptance is determined by the receiving agency and is outside the control of the application; acknowledgment status should be confirmed for each return and each state before the filing season closes. Backup and retention settings, shared data directory permissions, and transmission configuration remain the responsibility of the deploying office.

Drake Tax Software is intended for use by licensed tax preparers, CPA firms, enrolled agents, and their administrative staff. Redistribution, resale, or modification of the installed binaries is not permitted except as expressly allowed by the applicable license. Feature availability, form sets, and calculation figures may change between builds; confirm behavior against the installed version before relying on it for filing decisions.

## License

Drake Tax Software is distributed under a proprietary commercial license granted to the licensed tax preparation firm or individual practitioner named on the purchase record. The license authorizes installation on workstations owned or leased by the licensee, preparation and electronic filing of client returns for the licensed filing season, and use of the bundled import, calculation, and diagnostic utilities in the ordinary course of the licensee's tax practice. Each seat license covers a single concurrently active workstation; multi-user offices operating against a shared data directory require a seat for each workstation that opens client returns.

Permitted operational use includes internal data migration from prior-year client files, generation of client and filing copies in print or PDF, configuration of e-file transmission profiles, and execution of command-line utilities for batch calculation, index rebuilding, and diagnostic bundle generation. Licensees may maintain local backups of the return database and configuration paths for disaster recovery, provided those backups remain under the licensee's control and are not redistributed.

The license does not extend to sublicensing, resale, rental, service-bureau hosting for unaffiliated preparers, or redistribution of the installer, update packages, or any bundled component. Reverse engineering, decompilation, and modification of the application binaries are not authorized. License terms, seat counts, and renewal windows are governed by the purchase agreement; the software enforces seat and filing-season boundaries at launch and during e-file transmission. Support entitlements and update channel access follow the active license tier.