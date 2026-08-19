# Incident Report: Safe Synthetic Suspicious PowerShell Casebook

## Executive Summary

This report documents a safe DFIR casebook built from a partially completed Windows lab setup and a clearly labeled synthetic continuation. The captured setup evidence shows the analyst prepared a Windows lab VM in VirtualBox, recorded host/VM details, installed core lab tools, and began logging preparation. The modeled investigation identifies encoded PowerShell execution, local discovery commands, and scheduled task creation as training behaviors. No real malware, credential dumping, raw logs, raw memory images, or third-party targets were used.

## Scope

The casebook covers one lab-owned Windows virtual machine named `DFIR LAB - WIN11`. Setup evidence is captured from the original draft. Later incident evidence is synthetic reconstruction based on the guide and should not be treated as raw forensic proof.

## NIST SP 800-61 Rev. 3 Alignment

The workflow follows the incident response pattern of preparation, detection and analysis, containment, eradication, recovery, communication, and lessons learned. It also maps naturally to the NIST Cybersecurity Framework 2.0 functions: Govern, Identify, Protect, Detect, Respond, and Recover.

## Incident Narrative

The training scenario models a Windows lab host where PowerShell was launched with an encoded command argument, local discovery commands were observed, and a scheduled task named `DFIR-Lab-Persistence-Test` was created. Because the continuation is synthetic, those events are documented as representative telemetry rather than actual execution evidence.

## Evidence Reviewed

| Evidence ID | Evidence | Purpose | Status |
|---|---|---|---|
| E001 | Captured setup screenshots | VM setup and tool preparation | Actual setup evidence |
| E002 | Synthetic Security 4688 figure | Process creation analysis | Synthetic reconstruction |
| E003 | Synthetic PowerShell 4104 figure | Script block analysis | Synthetic reconstruction |
| E004 | Synthetic Task Scheduler figure | Scheduled task analysis | Synthetic reconstruction |
| E005 | Synthetic Volatility figure | Memory-analysis discussion | Synthetic reconstruction |
| E006 | Synthetic Autopsy figure | Disk-artifact discussion | Synthetic reconstruction |

## Key Findings

1. The lab setup was partially completed and documented with screenshots and notes.
2. The modeled activity is consistent with execution, discovery, and persistence behaviors commonly reviewed in entry-level DFIR projects.
3. The casebook separates captured setup facts from synthetic incident findings.
4. No evidence supports real compromise because no unsafe incident activity was executed for this continuation.
5. The project demonstrates reporting discipline: scope, evidence status, timeline, IOCs, ATT&CK mapping, detections, recommendations, and limitations.

## Timeline

See `analysis/timeline/timeline.csv`.

## Indicators Of Compromise

See `reports/iocs.csv`. Indicators are training indicators from the modeled scenario and should not be used as proof of compromise outside this casebook.

## MITRE ATT&CK Mapping

| Behavior | Technique | ID |
|---|---|---|
| Encoded PowerShell | Command and Scripting Interpreter: PowerShell | T1059.001 |
| Account discovery | Account Discovery | T1087 |
| Host/network discovery | System Information Discovery / System Network Configuration Discovery | T1082 / T1016 |
| Scheduled task persistence | Scheduled Task/Job: Scheduled Task | T1053.005 |

## Impact

The continuation caused no real compromise. In a real environment, similar behavior could indicate attacker execution, local discovery, and persistence and would justify prompt triage.

## Containment

Recommended containment actions include preserving volatile evidence, isolating the host if real suspicious activity is confirmed, disabling suspicious scheduled tasks, and reviewing related logs.

## Eradication

Recommended eradication actions include removing unauthorized tasks, deleting suspicious files or scripts, reviewing user logons, and checking whether similar command lines occurred elsewhere.

## Recovery

Recommended recovery actions include restoring normal access after validation, keeping logging enabled, deploying detections, and monitoring for repeat activity.

## Lessons Learned

Good logging makes DFIR work much more concrete. Process command-line logging, PowerShell script block logging, and a disciplined timeline help an analyst explain what happened without overclaiming.

## Limitations

This is a safe synthetic continuation, not a full forensic examination. Memory analysis, event-log parsing, Autopsy review, and incident screenshots after setup are representative training artifacts. Raw logs and memory images were intentionally omitted.
