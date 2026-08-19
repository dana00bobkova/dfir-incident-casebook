# MITRE ATT&CK Mapping

| Observed Behavior | ATT&CK Technique | Technique ID | Evidence | Notes |
|---|---|---|---|---|
| PowerShell command execution | Command and Scripting Interpreter: PowerShell | T1059.001 | Synthetic Security 4688 and PowerShell 4104 figures | Behavior mapping only |
| Account discovery using net user | Account Discovery | T1087 | Synthetic Security 4688 figure | Local discovery behavior |
| Host/network discovery using hostname and ipconfig | System Information Discovery / System Network Configuration Discovery | T1082 / T1016 | Synthetic Security 4688 figure | Host and network discovery behavior |
| Scheduled task creation | Scheduled Task/Job: Scheduled Task | T1053.005 | Synthetic Task Scheduler figure | Benign persistence training model |

ATT&CK mapping describes behavior. It does not identify a threat actor or prove malicious intent by itself.
