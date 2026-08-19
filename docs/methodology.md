# Methodology

## Completed Setup From Draft

The draft recorded the following setup facts:

- Host computer had 64 GB RAM.
- Virtualization was enabled.
- Host Windows edition was recorded as Windows 11 Pro Version 25H2, OS Build 26200.8875.
- VirtualBox was selected for the lab.
- VM name was recorded as `DFIR LAB - WIN11`.
- VM settings included 8 CPU cores, 8192 MB memory, an 80 GB dynamically allocated disk, and NAT networking.
- Tools listed as installed or prepared included Git for Windows, Python 3, Sysmon, WinPmem, and Autopsy.
- PowerShell script block logging preparation commands were captured in the draft.

## Safe Continuation Approach

The remaining casebook phases were completed as a synthetic reconstruction. This keeps the project useful for learning and portfolio formatting while avoiding claims that unexecuted forensic actions were actually performed.

## Evidence Collection Model

| Evidence ID | Source | File Name | Status | Notes |
|---|---|---|---|---|
| E001 | Captured setup screenshots | screenshots/captured/ | Actual setup evidence | Extracted from the provided Word draft |
| E002 | Windows Security log | Security.evtx | Synthetic model | No raw log included |
| E003 | PowerShell Operational log | PowerShell-Operational.evtx | Synthetic model | No raw log included |
| E004 | Task Scheduler log | TaskScheduler-Operational.evtx | Synthetic model | No raw log included |
| E005 | Memory image | lab-memory.raw | Not collected | Excluded for safety and privacy |
| E006 | Disk artifacts | artifact-set.zip | Synthetic model | No raw disk artifact archive included |

## Analysis Method

1. Preserve the scope and safety statement.
2. Separate captured setup evidence from synthetic reconstruction.
3. Build a timeline that distinguishes observed setup facts from modeled incident facts.
4. Map modeled behaviors to MITRE ATT&CK without implying a real threat actor.
5. Write detections and recommendations for defensive learning.
