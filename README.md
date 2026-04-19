# Suspicious Powershell Execution Detection

## Summary
Powershell executed with hidden flags indicating suspicious behavior.

## Detection Method
Used Sysmon Event ID 1 logs in splunk.

## Query 

index=endpoint EventCode=1 CommandLine="*-nop*"

## Evidence
-process: powershell.exe
-command: -nop -w hidden -c "start-sleep 5"
-parent process:powershell

## Why Suspicious

Hidden execution is often used by attacker to avoid detection.

## Conclusion

Possible malicious script execution detected.
