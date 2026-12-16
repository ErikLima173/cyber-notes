# 🎯 MITRE ATT&CK

O [MITRE ATT&CK](https://attack.mitre.org) organiza o que atacantes fazem em **táticas** (o objetivo) e **técnicas** (como fazem). No SOC, ele serve para dar nome ao que o alerta mostra e para pensar no próximo passo do atacante.

## as 14 táticas (Enterprise), na ordem

| # | tática | ID | objetivo do atacante |
| --- | --- | --- | --- |
| 1 | Reconnaissance | TA0043 | juntar informação sobre o alvo |
| 2 | Resource Development | TA0042 | preparar infraestrutura, contas e ferramentas |
| 3 | Initial Access | TA0001 | entrar na rede |
| 4 | Execution | TA0002 | rodar código |
| 5 | Persistence | TA0003 | continuar lá depois de um reboot |
| 6 | Privilege Escalation | TA0004 | ganhar mais permissão |
| 7 | Defense Evasion | TA0005 | não ser detectado |
| 8 | Credential Access | TA0006 | roubar senhas e tokens |
| 9 | Discovery | TA0007 | entender o ambiente |
| 10 | Lateral Movement | TA0008 | pular para outras máquinas |
| 11 | Collection | TA0009 | juntar os dados de interesse |
| 12 | Command and Control | TA0011 | controlar as máquinas invadidas |
| 13 | Exfiltration | TA0010 | tirar os dados de lá |
| 14 | Impact | TA0040 | destruir, criptografar ou parar sistemas |

## técnicas que mais aparecem em alerta

| técnica | ID | onde aparece |
| --- | --- | --- |
| Phishing | T1566 | e-mail com anexo ou link malicioso |
| Valid Accounts | T1078 | login com senha roubada |
| Brute Force | T1110 | muitas falhas de login (4625, `auth.log`) |
| Command and Scripting Interpreter: PowerShell | T1059.001 | `powershell.exe -enc ...` |
| Scheduled Task/Job | T1053 | tarefa agendada nova (4698, cron) |
| Boot or Logon Autostart: Registry Run Keys | T1547.001 | chave `Run` alterada (Sysmon 13) |
| OS Credential Dumping | T1003 | acesso à memória do `lsass.exe` (Sysmon 10) |
| Network Service Discovery | T1046 | varredura de portas |
| Remote Services: RDP | T1021.001 | logon tipo 10 vindo de dentro da rede |
| Remote Services: SMB/Windows Admin Shares | T1021.002 | acesso a `C$`, `ADMIN$` |
| Application Layer Protocol | T1071 | C2 escondido em HTTP/HTTPS ou DNS |
| Indicator Removal: Clear Windows Event Logs | T1070.001 | eventos 1102 e 104 |
| Exfiltration Over Web Service | T1567 | upload grande para nuvem |
| Data Encrypted for Impact | T1486 | ransomware |

## pirâmide da dor

Quanto mais alto o indicador que você bloqueia, mais caro fica para o atacante trocar:

```
            /\        TTPs (comportamento)        ← mais difícil de trocar
           /  \       ferramentas
          /    \      artefatos de rede e de host
         /      \     domínios
        /        \    endereços IP
       /__________\   hashes                      ← trivial de trocar
```
