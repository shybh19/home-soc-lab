# Sysmon Configuration Notes

## 

## Why Sysmon

Default Windows event logging is limited. **Sysmon** (Microsoft Sysinternals) captures much more detail — process creation with full command lines, network connections, file creation events, and more — which is what makes meaningful detection and investigation possible.

## 

## Installation

Run in PowerShell as administrator on the Windows victim VM:

```powershell
mkdir C:\\Sysmon
cd C:\\Sysmon
Invoke-WebRequest -Uri https://download.sysinternals.com/files/Sysmon.zip -OutFile Sysmon.zip
Expand-Archive Sysmon.zip -DestinationPath .
Invoke-WebRequest -Uri https://raw.githubusercontent.com/SwiftOnSecurity/sysmon-config/master/sysmonconfig-export.xml -OutFile sysmonconfig.xml
.\\Sysmon64.exe -accepteula -i sysmonconfig.xml
```

The **SwiftOnSecurity sysmon-config** was used as the detection configuration — a well-known, widely used community baseline that logs high-value security events without excessive noise.

## 

## Connecting Sysmon to the Wazuh Agent

Added to `C:\\Program Files (x86)\\ossec-agent\\ossec.conf`, just above the closing `</ossec\_config>` tag:

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log\_format>eventchannel</log\_format>
</localfile>
```

Then restarted the agent: `Restart-Service -Name wazuh`.

## 

## Verification

* `Get-Service Sysmon64` → confirmed `Running`
* Windows **Event Viewer → Applications and Services Logs → Microsoft → Windows → Sysmon → Operational** → confirmed events were being generated (Event ID 1 = process creation)
* `Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 10` in PowerShell as a quick command-line check

## 

