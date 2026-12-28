# Windows Forensics: Recovering and Analyzing Deleted Files on Windows Systems

![Windows](https://img.shields.io/badge/OS-Windows%2010%20%7C%2011-blue?logo=windows)
![Digital Forensics](https://img.shields.io/badge/Domain-Digital%20Forensics-red)
![DFIR](https://img.shields.io/badge/Focus-DFIR-orange)
![Recuva](https://img.shields.io/badge/Tool-Recuva-green)
![FTK Imager](https://img.shields.io/badge/Tool-FTK%20Imager-blue)
![Autopsy](https://img.shields.io/badge/Tool-Autopsy-purple)

## 1. Introduction

Digital forensics is the process of identifying, preserving, collecting, examining, and analyzing digital evidence to investigate security incidents, unauthorized activities, data loss, and potential cybercrime.

On Windows systems, deleting a file does not necessarily mean that its contents have been permanently erased. Depending on the storage technology, filesystem, deletion method, and subsequent disk activity, information associated with deleted files may remain recoverable.

This project demonstrates how to recover and investigate deleted files on Windows systems using three digital forensic tools:

- **Recuva:** A Windows file recovery utility used to identify and recover deleted files.
- **FTK Imager:** A forensic acquisition tool used to create forensic images of storage devices.
- **Autopsy:** A digital forensic investigation platform built around The Sleuth Kit.

The project follows a practical Digital Forensics and Incident Response (DFIR) workflow, covering evidence preservation, forensic acquisition, deleted-file recovery, metadata examination, timeline analysis, and forensic reporting.

**Important:** In a real investigation, avoid installing recovery utilities on the original evidence system or recovering files onto the original evidence drive. Preserve the evidence first and perform analysis using a verified forensic image or working copy.

## 2. Project Objectives and Learning Outcomes

The primary objectives of this project are:

1. Understand how deleted files can remain recoverable on Windows systems.
2. Learn the fundamentals of Windows digital forensics.
3. Understand NTFS filesystem structures and deleted-file handling.
4. Create forensic disk images using FTK Imager.
5. Identify and recover deleted files using Recuva.
6. Analyze deleted files using Autopsy.
7. Examine file metadata and filesystem timestamps.
8. Investigate Windows Security Event Logs.
9. Correlate recovered files with available system artifacts.
10. Understand evidence integrity and chain of custody.
11. Develop practical skills applicable to incident response and security investigations.

## 3. Project Architecture

### 3.1 Forensic Investigation Workflow

The following diagram illustrates the recommended forensic investigation workflow.

```mermaid
flowchart TD
    A["Windows Evidence System"] --> B["Evidence Preservation"]
    B --> C["FTK Imager"]
    C --> D["Forensic Disk Image"]
    D --> E["Integrity Verification"]
    E --> F["Autopsy Analysis"]
    D --> G["Working Copy for Recuva"]
    G --> H["Deleted File Recovery"]
    F --> I["Deleted File Examination"]
    H --> I
    I --> J["Metadata Examination"]
    J --> K["Windows Artifact Correlation"]
    K --> L["Timeline Analysis"]
    L --> M["Forensic Investigation Report"]

    style A fill:#dbeafe,stroke:#2563eb,color:#111827
    style D fill:#dcfce7,stroke:#16a34a,color:#111827
    style M fill:#fef3c7,stroke:#d97706,color:#111827
```

### 3.2 Architecture Components

| Component | Responsibility |
|---|---|
| Windows Evidence System | Contains the files and system artifacts being investigated. |
| Evidence Preservation | Prevents unnecessary modification of the original evidence. |
| FTK Imager | Acquires forensic images of storage devices. |
| Forensic Disk Image | Preserves a bit-for-bit representation of the acquired source, subject to acquisition limitations. |
| Integrity Verification | Uses cryptographic hashes to verify evidence integrity. |
| Recuva | Identifies and recovers deleted files from suitable working media. |
| Autopsy | Analyzes filesystem structures, deleted files, metadata, and supported Windows artifacts. |
| Timeline Analysis | Helps correlate filesystem activity and other available events. |
| Forensic Report | Documents evidence, procedures, findings, and limitations. |

### 3.3 Forensic Data Flow

1. Preserve the original Windows storage device.
2. Acquire a forensic image using FTK Imager.
3. Verify the integrity of the acquired image.
4. Load the forensic image into Autopsy.
5. Identify deleted files and examine filesystem metadata.
6. Use Recuva against suitable working media when additional recovery examination is required.
7. Correlate filesystem findings with available Windows artifacts.
8. Prepare a forensic investigation report.

## 4. Lab Environment and Prerequisites

### 4.1 Hardware Requirements

| Component | Recommended Configuration |
|---|---|
| Host Operating System | Windows 10 or Windows 11 |
| RAM | 8 GB minimum; 16 GB recommended |
| Processor | Dual-core or higher |
| Storage | 50 GB or more available |
| Virtualization | Oracle VirtualBox or VMware Workstation |
| Evidence Storage | Separate virtual disk or external storage |
| Analysis Storage | Separate disk or partition |

These are recommended laboratory resources, not official minimum vendor requirements.

### 4.2 Software Requirements

| Software | Purpose |
|---|---|
| Windows 10/11 | Forensic evidence generation and investigation |
| Recuva | Deleted-file recovery |
| FTK Imager | Forensic acquisition and disk imaging |
| Autopsy | Digital forensic analysis |
| VirtualBox / VMware | Isolated laboratory environment |
| PowerShell | Windows forensic commands and event examination |

### 4.3 Knowledge Prerequisites

- Basic understanding of Windows operating systems.
- Familiarity with Windows File Explorer and command-line operations.
- Basic understanding of NTFS filesystems.
- Familiarity with file creation, deletion, and modification.
- Basic understanding of cryptographic hashes.
- Administrative privileges for appropriate acquisition and examination operations.

## 5. Tools and Technologies

### 5.1 Recuva

Recuva is a Windows file recovery utility that can scan storage devices for deleted files and attempt to recover their contents.

**Key Capabilities:**

- Scans storage locations for deleted files.
- Supports recovery of various file types.
- Provides file recovery status information.
- Supports recovery from compatible storage devices.

**Official Website:** https://www.ccleaner.com/recuva

**Forensic Limitation:** Recuva is a recovery utility, not a complete forensic acquisition or evidence-analysis platform. It should not replace forensic imaging and evidence preservation.

### 5.2 FTK Imager

FTK Imager is a forensic acquisition utility used to create forensic images of storage devices and inspect supported digital evidence.

**Key Capabilities:**

- Physical and logical evidence acquisition, depending on source and configuration.
- Forensic image creation.
- Image integrity verification.
- Evidence preview and examination.
- Support for forensic image formats such as E01 and raw formats.

**Official Website:** https://www.exterro.com/ftk-imager

### 5.3 Autopsy

Autopsy is a digital forensic investigation platform that provides a graphical interface for analyzing forensic images and other supported data sources.

**Key Capabilities:**

- Filesystem examination.
- Deleted-file identification.
- File metadata analysis.
- Keyword searching.
- Timeline analysis.
- Hash analysis.
- Extraction and examination of supported Windows artifacts.

**Official Website:** https://www.autopsy.com/

## 6. Understanding Deleted Files in Windows

### 6.1 How File Deletion Works in NTFS

NTFS (New Technology File System) is the default filesystem used by most modern Windows installations.

When a file is deleted from an NTFS volume:

1. Windows removes the active directory reference.
2. The corresponding Master File Table (MFT) entry is marked as available for reuse.
3. The storage clusters previously allocated to the file can become available for new data.
4. The original file contents may remain on the storage device until overwritten.
5. Subsequent disk activity can overwrite the file's metadata or content, reducing recovery possibilities.

The NTFS Master File Table maintains metadata about files and directories, including names, timestamps, and references to file content.

### 6.2 Factors Affecting File Recovery

| Factor | Impact on Recovery |
|---|---|
| File overwritten | Recovery may become impossible or incomplete. |
| SSD TRIM | The storage device may discard deleted data, reducing recovery opportunities. |
| Secure deletion | Overwritten content is generally not recoverable through ordinary recovery methods. |
| Filesystem metadata reuse | Original filenames and directory information may become unavailable. |
| Disk formatting | Recovery depends on the formatting method and subsequent disk activity. |
| File fragmentation | Recovery may be more difficult if the original file was fragmented. |

**Important:** File recovery is never guaranteed. A file appearing in a recovery tool does not necessarily mean its original contents can be restored successfully.

### 6.3 Important Windows Forensic Artifacts

| Artifact | Forensic Relevance |
|---|---|
| `$MFT` | Contains NTFS file and directory metadata. |
| `$LogFile` | Records NTFS filesystem transaction information. |
| `$UsnJrnl` | Records filesystem change journal activity when available. |
| `$Recycle.Bin` | Stores information and content associated with files deleted through the Windows Recycle Bin. |
| Windows Event Logs | May contain security, authentication, and system activity records. |
| Registry Hives | Can provide information about system configuration and user activity. |
| Prefetch Files | Can provide evidence of application execution, subject to configuration and availability. |

These artifacts do not all provide direct proof of file deletion. Their availability and evidentiary value depend on system configuration, retention, filesystem state, and investigative context.

## 7. Tools Installation and Configuration

### 7.1 Installing Recuva

**Objective:** Install Recuva to identify and recover deleted files from supported storage devices.

**Download:**

https://www.ccleaner.com/recuva

**Installation Steps:**

1. Open the official Recuva website.
2. Download the available installer.
3. Run the installer on your laboratory Windows system.
4. Follow the installation wizard.
5. Launch Recuva.
6. Verify that the application opens successfully.

**Verification:**

Confirm that the Recuva recovery wizard is available.

**Forensic Precaution:** Avoid installing Recuva on the original evidence system after deletion has occurred. Installation can write data to the disk and overwrite recoverable information.

### 7.2 Installing FTK Imager

**Objective:** Install FTK Imager to acquire forensic images of storage devices.

**Download:**

https://www.exterro.com/ftk-downloads

**Installation Steps:**

1. Open the official Exterro download page.
2. Locate FTK Imager.
3. Download the installer.
4. Run the installation package.
5. Follow the installation wizard.
6. Launch FTK Imager.
7. Verify that the application opens successfully.

**Verification:**

Confirm that FTK Imager displays its main interface and provides the option to add or create forensic evidence images.

### 7.3 Installing Autopsy

**Objective:** Install Autopsy for forensic examination and analysis.

**Download:**

https://www.autopsy.com/download/

**Installation Steps:**

1. Open the official Autopsy website.
2. Navigate to the download section.
3. Download the Windows installer.
4. Run the installer.
5. Follow the installation wizard.
6. Launch Autopsy.
7. Verify that the application opens successfully.

**Verification:**

Confirm that Autopsy launches and displays its case-management interface.

## 8. Practical Exercises

The following exercises demonstrate a complete deleted-file investigation workflow.

### Exercise 1: Creating a Windows Forensic Test Environment

**Objective:**

Create a controlled Windows environment containing sample files that can be deleted and subsequently investigated.

This exercise establishes known test evidence so that recovery results can be compared against the original files.

**Steps:**

1. Open your Windows virtual machine.
2. Create a dedicated test directory.
3. Create sample documents and text files.
4. Record the original filenames and file sizes.
5. Calculate SHA-256 hashes of the original files.
6. Delete selected sample files.
7. Avoid creating additional data on the test volume after deletion.

**Configuration / Commands:**

Open Windows PowerShell.

Create the test directory:

```powershell
New-Item -Path "C:\ForensicLab" -ItemType Directory -Force

New-Item -Path "C:\ForensicLab\Evidence" -ItemType Directory -Force
```

Create sample files:

```powershell
Set-Content -Path "C:\ForensicLab\Evidence\Confidential_Report.txt" `
    -Value "Sample forensic investigation document."

Set-Content -Path "C:\ForensicLab\Evidence\User_Activity.txt" `
    -Value "Sample user activity evidence."

Set-Content -Path "C:\ForensicLab\Evidence\Investigation_Notes.txt" `
    -Value "Sample investigation notes."
```

Create an additional sample document:

```powershell
@"
Windows Digital Forensics Laboratory

Project: Deleted File Recovery
Evidence Type: Sample Document
Purpose: Testing file recovery and metadata examination.
"@ | Set-Content "C:\ForensicLab\Evidence\Forensic_Report.txt"
```

Calculate the original SHA-256 hashes:

```powershell
Get-ChildItem "C:\ForensicLab\Evidence" -File |
    Get-FileHash -Algorithm SHA256 |
    Format-Table Path, Hash -AutoSize
```

Record the resulting hashes.

Delete two sample files:

```powershell
Remove-Item "C:\ForensicLab\Evidence\User_Activity.txt"

Remove-Item "C:\ForensicLab\Evidence\Investigation_Notes.txt"
```

Verify the remaining files:

```powershell
Get-ChildItem "C:\ForensicLab\Evidence"
```

**Expected Output:**

- Four sample files are initially created.
- Original SHA-256 hashes are generated.
- Two selected files are deleted.
- Two files remain in the evidence directory.

**Validation:**

Confirm that:

- `Confidential_Report.txt` exists.
- `Forensic_Report.txt` exists.
- `User_Activity.txt` is no longer present.
- `Investigation_Notes.txt` is no longer present.

**Forensic Note:** This is a controlled learning exercise, not a production evidence acquisition. For a more realistic investigation, use a separate virtual evidence disk and preserve its state before conducting recovery operations.

### Exercise 2: Creating a Forensic Disk Image Using FTK Imager

**Objective:**

Create a forensic image of the laboratory storage device using FTK Imager.

A forensic image allows investigators to examine a preserved representation of a storage device without repeatedly accessing the original evidence.

**Steps:**

1. Launch FTK Imager.
2. Connect the laboratory evidence disk.
3. Where possible, use a hardware write blocker between the evidence device and acquisition workstation.
4. Select **File → Create Disk Image**.
5. Choose the appropriate source type.
6. Select the laboratory evidence drive.
7. Review the source information carefully.
8. Select the destination image format.
9. Choose E01 (Expert Witness Format).
10. Enter the evidence details.
11. Select the image destination on a separate storage device.
12. Enable image verification if the option is available.
13. Start the acquisition process.
14. Wait for the imaging process to complete.
15. Record the acquisition details and verification results.

**Configuration / Example:**

| Setting | Example |
|---|---|
| Evidence Description | Windows Forensic Test Disk |
| Evidence Number | CASE-001 |
| Examiner | Lab Investigator |
| Image Format | E01 |
| Destination | `D:\ForensicEvidence\` |
| Compression | Default or appropriate laboratory setting |
| Image Verification | Enabled |

The destination must be separate from the source evidence device.

**Expected Output:**

You should obtain a forensic image file, for example:

```text
D:\ForensicEvidence\Windows_Evidence.E01
```

Depending on image size and segmentation settings, FTK Imager may generate multiple image segments.

**Validation:**

1. Open FTK Imager.
2. Navigate to the image verification functionality.
3. Select the newly created evidence image.
4. Run the verification process.
5. Record the calculated and verification hash results.

A successful verification confirms that the image matches its recorded acquisition hash, where an acquisition hash is available. It does not independently prove that the original source was unchanged before acquisition.

### Exercise 3: Recovering Deleted Files Using Recuva

**Objective:**

Learn how Recuva identifies deleted files and attempts to recover their contents.

**Steps:**

1. Launch Recuva.
2. Start the recovery wizard.
3. Select **All Files**.
4. Select the laboratory evidence volume or an appropriate working copy.
5. Start the scan.
6. Review the results.
7. Identify deleted sample files.
8. Review the recovery status.
9. Select the files you want to recover.
10. Click **Recover**.
11. Select a separate recovery destination.

**Configuration / Example:**

| Setting | Example |
|---|---|
| File Type | All Files |
| Scan Location | Laboratory evidence volume or working copy |
| Recovery Destination | `D:\RecoveredFiles\` |
| Deep Scan | Use when necessary |
| Recovery Selection | Deleted sample files |

**Important:** Do not scan or recover directly onto the original evidence device in a forensic investigation. Recuva should be used against suitable working media. Its standard workflow does not mean it can directly process every E01 forensic image.

**Expected Output:**

Recuva may identify:

- `User_Activity.txt`
- `Investigation_Notes.txt`

The recovery status may indicate different recovery probabilities.

**Validation:**

Verify the recovered files:

```powershell
Get-ChildItem "D:\RecoveredFiles" -File
```

Calculate SHA-256 hashes:

```powershell
Get-ChildItem "D:\RecoveredFiles" -File |
    Get-FileHash -Algorithm SHA256 |
    Format-Table Path, Hash -AutoSize
```

Compare the recovered hashes with the original hashes recorded in Exercise 1.

Identical SHA-256 hashes indicate that the recovered file content matches the original sample file content.

Recuva does not guarantee successful recovery, particularly when content has been overwritten or damaged.

### Exercise 4: Analyzing Deleted Files Using Autopsy

**Objective:**

Use Autopsy to examine the forensic image and identify deleted files and their associated filesystem information.

**Steps:**

1. Launch Autopsy.
2. Select **New Case**.
3. Enter a case name.
4. Specify the case storage location.
5. Enter the examiner information.
6. Add the forensic image as a data source.
7. Select the appropriate image type.
8. Browse to the E01 image.
9. Configure the available ingest modules.
10. Enable relevant filesystem and deleted-file analysis options.
11. Enable other relevant modules, such as hash calculation, file type identification, and keyword searching.
12. Start the ingest process.
13. Wait for analysis to complete.
14. Navigate through the Data Sources and Views sections.
15. Locate deleted files and inspect their associated metadata.

**Configuration / Example:**

| Setting | Example |
|---|---|
| Case Name | Windows_Deleted_File_Investigation |
| Case Number | CASE-001 |
| Examiner | Lab Investigator |
| Data Source | Disk Image |
| Image File | `Windows_Evidence.E01` |
| Filesystem | NTFS, if applicable |
| Ingest Modules | Relevant available modules |

**Finding Deleted Files:**

Within the Autopsy interface:

- Expand the relevant data source.
- Examine the filesystem hierarchy.
- Look for the deleted-file view or deleted-file indicators.
- Review unallocated-space findings where applicable.
- Examine individual file entries.

Autopsy's exact navigation and available results depend on the installed version and selected ingest modules.

**Expected Output:**

Autopsy may identify deleted files and display information such as:

- Original filename, when available.
- Previous directory location, when available.
- File size.
- Filesystem metadata.
- File allocation status.
- Recoverable file content, when available.

**Validation:**

Confirm whether the deleted test files appear in Autopsy.

Compare their names and content with the known original evidence from Exercise 1.

Do not assume that every deleted entry can be fully recovered. A metadata entry may survive even when the original file content does not.

### Exercise 5: Examining Metadata of Recovered Files

**Objective:**

Extract and interpret file metadata to understand the properties and historical information associated with recovered files.

**Steps:**

1. Open the existing Autopsy case.
2. Locate the recovered or deleted file.
3. Select the file.
4. Examine the file's information and metadata panes.
5. Review the available timestamps.
6. Record the file size.
7. Identify the file type.
8. Examine the available filesystem metadata.
9. Compare the results with the original sample-file records.
10. Document any inconsistencies.

**Metadata to Examine:**

| Metadata | Description |
|---|---|
| File Name | Name associated with the file. |
| File Size | Size of the file in bytes. |
| File Type | Identifies the file format. |
| Created Time | Available creation timestamp. |
| Modified Time | Available modification timestamp. |
| Accessed Time | Available last-access timestamp. |
| Filesystem Metadata | Information extracted from filesystem structures. |
| SHA-256 | Cryptographic hash used for content comparison. |

**Important NTFS Consideration:**

NTFS maintains timestamps in different metadata attributes, including `$STANDARD_INFORMATION` and `$FILE_NAME`. Their values may differ.

Timestamp interpretation must account for:

- Filesystem behavior.
- Time-zone conversion.
- Timestamp updates and copying.
- Application activity.
- Potential timestamp manipulation.

A file's creation timestamp should not automatically be treated as proof of when the user originally created its content.

**Expected Output:**

You should be able to identify the available metadata associated with recovered files and document the timestamps, file size, type, and other relevant properties.

**Validation:**

Compare:

1. Original sample-file metadata.
2. Metadata displayed in Autopsy.
3. Metadata of the recovered copy.
4. Original and recovered SHA-256 hashes.

Document differences and explain possible reasons.

### Exercise 6: Correlating Recovered Files with Windows System Events

**Objective:**

Correlate deleted-file evidence with available Windows system artifacts to understand the broader context of the investigation.

**Steps:**

1. Open the forensic case in Autopsy.
2. Examine the available filesystem timeline.
3. Identify relevant file creation and modification activity.
4. Examine Windows Event Logs if available in the image.
5. Review authentication events.
6. Examine relevant application execution artifacts.
7. Look for available filesystem journal information.
8. Correlate timestamps across the available artifacts.
9. Document supporting evidence and limitations.

**Windows Event Log Investigation:**

Windows Security Event ID 4660 can indicate that an object was deleted.

However, Event ID 4660 does not contain the deleted object's name. Microsoft recommends correlating it with Event ID 4663, which may contain the object name and access information, including DELETE access, when the appropriate auditing configuration is enabled.

**PowerShell Commands:**

Open PowerShell as Administrator.

Examine recent Security log events:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4660, 4663
} -MaxEvents 50 |
    Format-List TimeCreated, Id, Message
```

Examine recent logon events:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4624
} -MaxEvents 20 |
    Format-List TimeCreated, Id, Message
```

Examine recent process creation events:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4688
} -MaxEvents 20 |
    Format-List TimeCreated, Id, Message
```

**Important:** These commands examine the Security log of the Windows system on which they are executed. In a forensic investigation, use the original system's preserved Security event log extracted from the evidence image rather than relying on the analysis workstation's own event log.

The events may not exist if the relevant auditing was not enabled, the log was cleared, or the records have expired.

**Expected Output:**

You may identify:

- User logon activity.
- File access and deletion-related events.
- Process creation records.
- Relevant timestamps.
- Associated account and process information.

**Validation:**

Compare the available timestamps and event details with the filesystem evidence.

Do not claim that a particular user deleted a file solely because their account logged in near the same time. Look for corroborating evidence, such as a matching object name, handle information, account SID, process details, and other relevant artifacts.

### Exercise 7: Preparing a Digital Forensic Investigation Report

**Objective:**

Document the investigation in a structured format suitable for technical review and incident-response reporting.

**Steps:**

1. Record the case identification details.
2. Document the evidence source.
3. Record the acquisition date and time.
4. Record the acquisition tool and version.
5. Document image hashes.
6. Record the deleted files identified.
7. Document recovery results.
8. Include relevant metadata findings.
9. Document correlated Windows artifacts.
10. Identify limitations and unresolved questions.
11. Prepare the final investigation report.

**Example Evidence Report:**

| Field | Example |
|---|---|
| Case ID | CASE-001 |
| Evidence Description | Windows Laboratory Disk |
| Acquisition Tool | FTK Imager |
| Image Format | E01 |
| Filesystem | NTFS |
| Analysis Tool | Autopsy |
| Recovery Tool | Recuva |
| Evidence Integrity | Record actual verification result |
| Investigation Status | Pending examination / completed examination |

**Expected Output:**

A structured report containing:

- Evidence acquisition details.
- Hash verification information.
- Deleted-file identification.
- Recovery results.
- Metadata analysis.
- Windows event correlation.
- Investigation findings.
- Limitations and recommendations.

## 9. Dashboard and Forensic Analysis Examples

Unlike infrastructure monitoring platforms, Autopsy is an investigation and evidence-analysis platform rather than a real-time monitoring dashboard.

Its interface provides several useful views for forensic examination.

### 9.1 Deleted Files Analysis

Investigators can examine:

- Deleted filesystem entries.
- Recoverable file content.
- Original filenames and paths, when available.
- File allocation status.
- Associated filesystem metadata.

### 9.2 Timeline Analysis

Timeline analysis helps investigators examine activity across a selected period.

Relevant information may include:

- File creation.
- File modification.
- File access.
- Available deletion-related artifacts.
- Application execution.
- User activity.

### 9.3 File Metadata Examination

Metadata examination provides additional context about files and their filesystem representation.

**Note:** Screenshots included in the repository should be captured from your actual laboratory implementation. Do not present illustrative interface images as evidence of successful execution.

## 10. Troubleshooting Guide

| Problem | Possible Cause | Recommended Solution |
|---|---|---|
| Recuva cannot find deleted files | File content overwritten or metadata reused | Stop writing to the source and examine a preserved image. |
| Recuva reports poor recovery status | File content is damaged or partially overwritten | Try a deeper scan on suitable working media. |
| Recovered file cannot open | File content is incomplete or corrupted | Compare hashes and examine file content. |
| FTK Imager cannot detect a drive | Permissions, connectivity, or storage-device issue | Check device connectivity and administrative access. |
| FTK Imager image verification fails | Image corruption or modification | Recheck the acquisition and original verification records. |
| Autopsy cannot load an image | Unsupported format, damaged image, or incorrect selection | Verify the image format and acquisition integrity. |
| Autopsy analysis takes a long time | Large image or extensive ingest operations | Review enabled ingest modules and available system resources. |
| Deleted files are not displayed | Filesystem metadata unavailable or overwritten | Examine unallocated space and filesystem artifacts. |
| Windows Security events are missing | Auditing was not enabled or logs were cleared | Examine other available forensic artifacts. |
| Timestamps appear inconsistent | Time-zone differences or filesystem timestamp behavior | Verify time-zone settings and compare multiple timestamp sources. |

## 11. Security and Enterprise Forensic Best Practices

Digital evidence must be handled carefully to maintain its integrity and investigative value.

### 11.1 Evidence Preservation

- Avoid unnecessary interaction with the original evidence device.
- Use a hardware write blocker where applicable.
- Acquire a forensic image before conducting recovery operations.
- Maintain an original evidence image and a separate working copy.
- Record the date, time, examiner, and acquisition details.
- Document any actions that may modify evidence.

### 11.2 Evidence Integrity

Use cryptographic hashes to verify evidence integrity.

For example, calculate the SHA-256 hash of a forensic image:

```powershell
Get-FileHash `
    -Path "D:\ForensicEvidence\Windows_Evidence.E01" `
    -Algorithm SHA256
```

Record the resulting hash in the investigation report.

**Important Distinction:** A SHA-256 hash calculated after acquisition establishes a reference value for subsequent integrity checks. It does not independently establish that the original source was unchanged before acquisition.

### 11.3 Chain of Custody

Maintain a documented record of evidence handling.

| Information | Description |
|---|---|
| Evidence ID | Unique evidence identification number |
| Description | Description of the collected storage device |
| Collected By | Name or identifier of the examiner |
| Collection Date | Date and time of acquisition |
| Storage Location | Secure evidence storage location |
| Hash Value | Recorded evidence hash |
| Transfer Record | Record of evidence transfers |
| Access Record | Record of authorized access |

### 11.4 Access Control

- Restrict evidence access to authorized personnel.
- Use separate accounts for forensic examination.
- Protect evidence storage using appropriate access controls.
- Avoid transferring evidence through unsecured channels.
- Maintain secure backups of important forensic images.

### 11.5 Additional Enterprise Considerations

- Use isolated forensic workstations.
- Maintain documented acquisition procedures.
- Preserve original Windows Event Logs.
- Synchronize and document system time-zone information.
- Keep forensic software updated.
- Maintain an audit trail of investigation activities.
- Follow applicable organizational policies and legal requirements.

## 12. Learning Outcomes

After completing this project, you should be able to:

| Skill | Learning Outcome |
|---|---|
| Windows Forensics | Understand basic Windows forensic investigation concepts. |
| NTFS Analysis | Understand the role of the Master File Table and filesystem metadata. |
| File Recovery | Identify and recover deleted files using Recuva. |
| Forensic Imaging | Acquire forensic disk images using FTK Imager. |
| Evidence Integrity | Calculate and verify cryptographic hashes. |
| Autopsy Analysis | Examine forensic images and identify deleted files. |
| Metadata Analysis | Interpret file properties and available timestamps. |
| Timeline Analysis | Correlate filesystem activity with other available artifacts. |
| Event Log Analysis | Investigate relevant Windows Security events. |
| Evidence Handling | Understand chain of custody and evidence preservation. |
| Incident Response | Document findings and prepare forensic investigation reports. |

## 13. Official Documentation and References

### Forensic Tools

**Recuva**

- [Official Recuva Website](https://www.ccleaner.com/recuva)
- [Recuva Support](https://support.ccleaner.com/)

**FTK Imager**

- [Official FTK Imager Product Page](https://www.exterro.com/ftk-imager)
- [FTK Imager Downloads](https://www.exterro.com/ftk-downloads)

**Autopsy**

- [Official Autopsy Website](https://www.autopsy.com/)
- [Autopsy Downloads](https://www.autopsy.com/download/)
- [The Sleuth Kit](https://www.sleuthkit.org/)

### Windows Forensics

**Microsoft Windows Security Auditing**

- [Event ID 4660 – An Object Was Deleted](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4660)
- [Event ID 4663 – An Attempt Was Made to Access an Object](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4663)
- [Event ID 4624 – An Account Was Successfully Logged On](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624)
- [Event ID 4688 – A New Process Has Been Created](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4688)

## 14. Conclusion

Recovering and analyzing deleted files is an important part of Windows digital forensics. Although a file may no longer be visible through Windows File Explorer, its filesystem metadata or underlying content may remain available for forensic examination.

This project demonstrates how three complementary tools can support a deleted-file investigation:

- **Recuva** helps identify and recover deleted files.
- **FTK Imager** supports forensic acquisition and evidence preservation.
- **Autopsy** provides a platform for examining deleted files, filesystem metadata, and available Windows artifacts.

By combining file recovery, forensic imaging, metadata examination, and timeline correlation, investigators can develop a more comprehensive understanding of activities occurring on a Windows system.

The most important lesson is that successful digital forensics is not simply about recovering deleted files. It is about preserving evidence integrity, validating findings, correlating independent sources of information, and producing accurate, defensible investigation reports.

## 15. Technical Corrections and Improvements

The original project was reviewed and improved to align with professional digital forensic investigation practices.

| Original Approach | Improvement |
|---|---|
| Recover files directly from the Windows system | Preserve evidence before recovery and analyze a working copy. |
| Create an image without discussing evidence integrity | Include cryptographic hash verification. |
| Treat Recuva as a forensic investigation platform | Distinguish recovery utilities from forensic acquisition and analysis platforms. |
| Navigate to a generic File Analysis module | Use Autopsy's data-source, views, deleted-file, and ingest workflows. |
| Assume file timestamps establish deletion time | Explain timestamp limitations and corroboration requirements. |
| Assume Windows logs contain all deletion activity | Explain auditing prerequisites and Event IDs 4660 and 4663. |
| Examine only recovered files | Include NTFS metadata and other Windows forensic artifacts. |
| Omit investigation documentation | Include chain of custody and a structured forensic report. |

**Additional Technical Consideration:** The original project did not specify SSD TRIM behavior, evidence write protection, or the limitations of recovering files from overwritten storage. These have been included because they materially affect the reliability of a Windows deleted-file investigation.

---

**Project Domain:** Digital Forensics and Incident Response (DFIR)  
**Operating System:** Windows 10 / Windows 11  
**Tools:** Recuva, FTK Imager, Autopsy, PowerShell  
**Filesystem Focus:** NTFS  
**Project Type:** Practical Windows Forensics Laboratory
