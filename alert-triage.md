# 🚨 alert triage

## quick checklist

1. **Understand the alert.** Which rule fired? What does it look for? Which MITRE technique does it represent?
2. **Gather context.** Host, user, IP, time. Is it a critical server? A privileged account? A normal time for this user?
3. **Check reputation.** IPs, domains and hashes on [VirusTotal](https://www.virustotal.com) and [AbuseIPDB](https://www.abuseipdb.com).
4. **Look around.** What happened on the same host 15 minutes before and after? Did other hosts talk to the same IP?
5. **Decide.**
   - ✅ **true positive**: a real attack → contain and escalate
   - ❎ **false positive**: legitimate behavior → document it and suggest a rule tweak
   - ❔ **inconclusive**: missing data → escalate with what you have
6. **Document.** Whoever reads it later should understand it without having to ask you anything.

## questions that help

- Has this happened before with this user or host?
- Did IT make a scheduled change at that time?
- Is the IP internal, VPN or external?
- Was there a success after the failures?
- Is there an odd child process (Word spawning PowerShell, for example)?

## report template

```markdown
## INC-YYYY-NNN — short title

**severity:** low | medium | high | critical
**status:** open | under analysis | contained | closed
**classification:** true positive | false positive | inconclusive

### summary
One or two sentences: what happened, where, and the impact.

### timeline (UTC-3)
| time | event |
| --- | --- |
| 02:14 | first SSH failures from 203.0.113.42 |
| 02:18 | login accepted for user deploy |

### indicators (IOCs)
- IP: 203.0.113.42
- user: deploy

### MITRE ATT&CK
- T1110.001: Brute Force: Password Guessing
- T1078: Valid Accounts

### actions taken
- IP blocked at the firewall
- user's password reset

### recommendations
- require SSH keys and disable password login
```
