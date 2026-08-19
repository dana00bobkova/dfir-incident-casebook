# DFIR Casebook: Safe Synthetic Continuation

## Overview

This project packages a beginner DFIR casebook for a simulated Windows intrusion investigation. It uses setup notes and screenshots captured in the original draft, then adds a clearly labeled synthetic continuation for phases that were not executed because the operator chose to avoid safety risk.

## Legal And Ethical Note

The setup evidence reflects a controlled local lab preparation. The remaining investigative artifacts are synthetic training reconstruction based on the guide. No real malware, credential dumping, third-party targets, raw memory images, or raw Windows logs are included.

## Scenario

A Windows lab VM named `DFIR LAB - WIN11` is modeled as showing suspicious PowerShell activity, local discovery commands, and scheduled task creation. The casebook demonstrates how the evidence would be documented, analyzed, mapped to MITRE ATT&CK, and reported.

## Methodology

The workflow is aligned to NIST SP 800-61 Rev. 3 concepts and the NIST Cybersecurity Framework 2.0 functions: Govern, Identify, Protect, Detect, Respond, and Recover.

## Evidence Sources

- Captured setup screenshots from the original draft
- Synthetic event-log screenshots for training documentation
- Synthetic timeline, IOC list, ATT&CK mapping, Sigma rules, and recommendations
- No raw logs, memory images, or private host data

## Tools Referenced

- VirtualBox
- Windows Event Logs
- PowerShell logging
- Volatility 3
- Autopsy
- Sigma
- MITRE ATT&CK

## Deliverables

- Final report: `reports/incident-report.md`
- Methodology: `docs/methodology.md`
- Scenario: `scenario/scenario.md`
- Timeline: `analysis/timeline/timeline.csv`
- IOCs: `reports/iocs.csv`
- ATT&CK mapping: `reports/attack-mapping.md`
- Sigma rules: `sigma/`
- Screenshots: `screenshots/`

## Portfolio-Safe Description

Built a safe DFIR casebook from a partially completed Windows lab and a clearly labeled synthetic investigation. Documented lab setup, scoped the incident ethically, created a timeline and IOC list, mapped behaviors to MITRE ATT&CK, wrote Sigma detections, and produced an executive-style incident report without running unsafe activity.
