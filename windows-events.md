# 🪟 windows events

Open them in **Event Viewer** (`eventvwr.msc`). Most of them live under *Windows Logs → Security*.

## Event IDs every SOC watches

| ID | log | meaning |
| --- | --- | --- |
| 4624 | Security | successful logon (check the logon type) |
| 4625 | Security | failed logon |
| 4634 / 4647 | Security | logoff |
| 4648 | Security | logon with explicit credentials (runas, for example) |
| 4672 | Security | logon with special privileges (admin account) |
| 4688 | Security | process created (enable command line logging) |
| 4697 | Security | service installed |
| 4698 | Security | scheduled task created |
| 4720 | Security | user account created |
| 4722 | Security | account enabled |
| 4724 | Security | password reset attempt |
| 4728 / 4732 / 4756 | Security | user added to a global / local / universal group |
| 4740 | Security | account locked out |
| 4768 / 4769 | Security | Kerberos: TGT request / service ticket request |
| 4771 | Security | Kerberos: pre-authentication failed |
| 4776 | Security | NTLM credential validation |
| 1102 | Security | audit log cleared ⚠️ |
| 104 | System | system log cleared ⚠️ |
| 7045 | System | new service installed |
| 4104 | PowerShell/Operational | PowerShell script block executed |

## logon types (the *Logon Type* field in 4624/4625)

| type | name | example |
| --- | --- | --- |
| 2 | Interactive | someone at the machine's keyboard |
| 3 | Network | access to a shared folder (SMB) |
| 4 | Batch | scheduled task |
| 5 | Service | service starting |
| 7 | Unlock | screen unlock |
| 8 | NetworkCleartext | password sent in cleartext (IIS basic auth, for example) |
| 10 | RemoteInteractive | RDP |
| 11 | CachedInteractive | logon with cached credentials, without reaching the domain |

## Sysmon

[Sysmon](https://learn.microsoft.com/sysinternals/downloads/sysmon) records details that Windows does not log by default. Its events live in *Microsoft-Windows-Sysmon/Operational*.

| ID | event |
| --- | --- |
| 1 | process created (with hash and command line) |
| 3 | network connection |
| 7 | image (DLL) loaded |
| 8 | CreateRemoteThread (code injection) |
| 10 | process access (e.g. something reading `lsass.exe` memory) |
| 11 | file created |
| 13 | registry value set |
| 22 | DNS query |

## combinations worth a closer look

- several **4625** followed by a **4624** for the same account → brute force that worked
- **4720** followed by **4732** into the *Administrators* group → a new account becoming admin
- **1102** or **104** → someone covering their tracks
- **4688** or Sysmon **1** with `powershell.exe -enc` → encoded command, common in malware
