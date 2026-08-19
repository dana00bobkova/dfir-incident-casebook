# Containment, Eradication, And Recovery Recommendations

## Containment

- If this behavior were observed in a real environment, isolate the affected host after preserving volatile evidence where feasible.
- Preserve logs and memory before rebooting when business impact allows.
- Disable suspicious scheduled tasks.
- Review related hosts for matching PowerShell and scheduled task activity.

## Eradication

- Remove unauthorized scheduled tasks.
- Remove suspicious marker files, scripts, or unknown tooling.
- Review PowerShell history, recent logons, and process creation logs for related commands.
- Confirm that no credential dumping, lateral movement, or external command-and-control behavior occurred.

## Recovery

- Reconnect the host only after suspicious persistence is removed and monitoring is active.
- Deploy detections for encoded PowerShell and suspicious scheduled task creation.
- Monitor for repeat activity and validate that logging remains enabled.

## Lessons Learned

- Scope and ethics should be explicit before collecting evidence.
- Process command-line logging and PowerShell script block logging make Windows investigations much clearer.
- Timelines help separate observed facts from analyst inference.
- Memory analysis is time-sensitive and may miss short-lived processes.
