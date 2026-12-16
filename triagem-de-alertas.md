# 🚨 triagem de alertas

## roteiro rápido

1. **Entender o alerta.** Qual regra disparou? O que ela procura? Que técnica do MITRE ela representa?
2. **Juntar contexto.** Host, usuário, IP, horário. É servidor crítico? Conta privilegiada? Horário comum para esse usuário?
3. **Checar a reputação.** IPs, domínios e hashes no [VirusTotal](https://www.virustotal.com) e no [AbuseIPDB](https://www.abuseipdb.com).
4. **Olhar em volta.** O que aconteceu no mesmo host 15 minutos antes e depois? Outros hosts falaram com o mesmo IP?
5. **Decidir.**
   - ✅ **verdadeiro positivo**: ataque real → conter e escalar
   - ❎ **falso positivo**: comportamento legítimo → documentar e sugerir ajuste na regra
   - ❔ **inconclusivo**: faltou dado → escalar com o que você já tem
6. **Documentar.** Quem lê depois precisa entender sem te perguntar nada.

## perguntas que ajudam

- Isso já aconteceu antes com esse usuário ou host?
- Alguém da TI fez uma mudança agendada nesse horário?
- O IP é interno, de VPN ou de fora?
- Houve sucesso depois das falhas?
- Tem algum processo filho estranho (Word abrindo PowerShell, por exemplo)?

## modelo de relatório

```markdown
## INC-AAAA-NNN — título curto

**severidade:** baixa | média | alta | crítica
**status:** aberto | em análise | contido | encerrado
**classificação:** verdadeiro positivo | falso positivo | inconclusivo

### resumo
Uma ou duas frases: o que aconteceu, onde e qual o impacto.

### linha do tempo (UTC-3)
| horário | evento |
| --- | --- |
| 02:14 | primeiras falhas de SSH vindas de 203.0.113.42 |
| 02:18 | login aceito para o usuário deploy |

### indicadores (IOCs)
- IP: 203.0.113.42
- usuário: deploy

### MITRE ATT&CK
- T1110.001: Brute Force: Password Guessing
- T1078: Valid Accounts

### ações tomadas
- IP bloqueado no firewall
- senha do usuário redefinida

### recomendações
- exigir chave SSH e desativar login por senha
```
