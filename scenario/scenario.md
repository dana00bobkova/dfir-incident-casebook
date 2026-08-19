# Scenario

## Summary

This casebook investigates a simulated suspicious PowerShell incident on a Windows lab machine. Setup evidence was captured from the original draft. Later investigation phases are synthetic reconstruction for safe documentation practice.

## Lab Host

- VM name: DFIR LAB - WIN11
- VM software: VirtualBox
- Operating system: Windows 11 lab VM
- Host context: Home computer with 64 GB RAM and virtualization enabled
- Windows edition recorded on host: Windows 11 Pro Version 25H2, OS Build 26200.8875
- Date of lab note: August 17, 2026
- Time zone: America/New_York

## Simulated Activity

The modeled activity includes encoded PowerShell execution, local discovery commands, and scheduled task creation. The activity was not executed as part of this safe continuation.

## Scope

This investigation covers a lab-owned Windows virtual machine and synthetic training artifacts only.

## Out Of Scope

- Real malware
- Credential dumping
- Attacks against third-party systems
- Collection of private or unrelated personal data
- Uploading raw memory images or raw Windows logs

## Expected Evidence Sources

- Windows Security event log
- PowerShell Operational event log
- Task Scheduler Operational event log
- Selected disk artifacts
- Autopsy review screenshots
- Volatility 3 output if memory is safely collected in a future run
