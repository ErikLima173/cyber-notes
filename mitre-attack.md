# 🎯 MITRE ATT&CK

[MITRE ATT&CK](https://attack.mitre.org) organizes what attackers do into **tactics** (the goal) and **techniques** (how they do it). In a SOC, it helps put a name on what an alert shows and think about the attacker's next step.

## the 14 tactics (Enterprise), in order

| # | tactic | ID | attacker's goal |
| --- | --- | --- | --- |
| 1 | Reconnaissance | TA0043 | gather information about the target |
| 2 | Resource Development | TA0042 | set up infrastructure, accounts and tools |
| 3 | Initial Access | TA0001 | get into the network |
| 4 | Execution | TA0002 | run code |
| 5 | Persistence | TA0003 | stay in after a reboot |
| 6 | Privilege Escalation | TA0004 | gain higher permissions |
| 7 | Defense Evasion | TA0005 | avoid being detected |
| 8 | Credential Access | TA0006 | steal passwords and tokens |
| 9 | Discovery | TA0007 | learn the environment |
| 10 | Lateral Movement | TA0008 | move to other machines |
| 11 | Collection | TA0009 | gather the data of interest |
| 12 | Command and Control | TA0011 | control compromised machines |
| 13 | Exfiltration | TA0010 | get the data out |
| 14 | Impact | TA0040 | destroy, encrypt or disrupt systems |

## techniques that show up most in alerts

| technique | ID | where it shows up |
| --- | --- | --- |
| Phishing | T1566 | email with a malicious attachment or link |
| Valid Accounts | T1078 | login with a stolen password |
| Brute Force | T1110 | many failed logins (4625, `auth.log`) |
| Command and Scripting Interpreter: PowerShell | T1059.001 | `powershell.exe -enc ...` |
| Scheduled Task/Job | T1053 | new scheduled task (4698, cron) |
| Boot or Logon Autostart Execution: Registry Run Keys | T1547.001 | `Run` key changed (Sysmon 13) |
| OS Credential Dumping | T1003 | access to `lsass.exe` memory (Sysmon 10) |
| Network Service Discovery | T1046 | port scanning |
| Remote Services: RDP | T1021.001 | logon type 10 from inside the network |
| Remote Services: SMB/Windows Admin Shares | T1021.002 | access to `C$`, `ADMIN$` |
| Application Layer Protocol | T1071 | C2 hidden in HTTP/HTTPS or DNS |
| Indicator Removal: Clear Windows Event Logs | T1070.001 | events 1102 and 104 |
| Exfiltration Over Web Service | T1567 | large upload to the cloud |
| Data Encrypted for Impact | T1486 | ransomware |

## pyramid of pain

The higher the indicator you block, the more it costs the attacker to change it:

```
            /\        TTPs (behavior)            ← hardest to change
           /  \       tools
          /    \      network and host artifacts
         /      \     domain names
        /        \    IP addresses
       /__________\   hashes                     ← trivial to change
```
