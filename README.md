<h1 align="center">📓 cyber-notes</h1>

<p align="center">
  study notes of a future blue teamer<br />
  quick cheat sheets on networking, linux, windows and MITRE ATT&CK for day-to-day SOC work
</p>

<p align="center">
  <img src="https://img.shields.io/badge/focus-blue_team_%2F_SOC-0D0D0D?style=for-the-badge" alt="focus: blue team / SOC" />
  <img src="https://img.shields.io/badge/status-work_in_progress-E63946?style=for-the-badge" alt="status: work in progress" />
</p>

## 📚 index

| file | what's inside |
| --- | --- |
| [🌐 networking](networking.md) | layers, the TCP handshake, ports that show up in alerts, private ranges, DNS record types |
| [🐧 linux](linux.md) | where the logs live and commands to investigate a server |
| [🪟 windows events](windows-events.md) | the most important Event IDs, logon types and Sysmon events |
| [🎯 MITRE ATT&CK](mitre-attack.md) | the 14 tactics in order and the techniques that show up most in a SOC |
| [🦈 wireshark](wireshark.md) | ready-to-use display and capture filters |
| [🚨 alert triage](alert-triage.md) | triage checklist and incident report template |
| [🔗 resources](resources.md) | where to practice and official documentation |

## 🧭 how I use it

I write these notes while I study and come back to them when I need a quick reminder. When a topic grows, it gets its own file.

The [log-hunter](https://github.com/ErikLima173/log-hunter) tool puts part of these notes into practice: it reads `auth.log` and maps attacks to MITRE ATT&CK.

> ⚠️ For study and defense. Only test techniques on your own systems or with written authorization.
