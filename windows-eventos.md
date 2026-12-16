# 🪟 eventos do windows

Abra no **Visualizador de Eventos** (`eventvwr.msc`). A maioria fica em *Logs do Windows → Segurança*.

## Event IDs que todo SOC acompanha

| ID | log | o que significa |
| --- | --- | --- |
| 4624 | Segurança | logon com sucesso (veja o tipo de logon) |
| 4625 | Segurança | logon falhou |
| 4634 / 4647 | Segurança | logoff |
| 4648 | Segurança | logon usando credenciais explícitas (runas, por exemplo) |
| 4672 | Segurança | logon com privilégios especiais (conta administrativa) |
| 4688 | Segurança | processo criado (ative o registro da linha de comando) |
| 4697 | Segurança | serviço instalado |
| 4698 | Segurança | tarefa agendada criada |
| 4720 | Segurança | conta de usuário criada |
| 4722 | Segurança | conta habilitada |
| 4724 | Segurança | tentativa de redefinir senha |
| 4728 / 4732 / 4756 | Segurança | usuário adicionado a grupo global / local / universal |
| 4740 | Segurança | conta bloqueada |
| 4768 / 4769 | Segurança | Kerberos: pedido de TGT / de ticket de serviço |
| 4771 | Segurança | Kerberos: falha na pré-autenticação |
| 4776 | Segurança | validação de credencial NTLM |
| 1102 | Segurança | log de auditoria apagado ⚠️ |
| 104 | Sistema | log do sistema apagado ⚠️ |
| 7045 | Sistema | serviço novo instalado |
| 4104 | PowerShell/Operational | bloco de script do PowerShell executado |

## tipos de logon (campo *Logon Type* do 4624/4625)

| tipo | nome | exemplo |
| --- | --- | --- |
| 2 | Interactive | alguém no teclado da máquina |
| 3 | Network | acesso a pasta compartilhada (SMB) |
| 4 | Batch | tarefa agendada |
| 5 | Service | serviço iniciando |
| 7 | Unlock | desbloqueio de tela |
| 8 | NetworkCleartext | senha enviada em texto puro (IIS básico, por exemplo) |
| 10 | RemoteInteractive | RDP |
| 11 | CachedInteractive | logon com credencial em cache, sem falar com o domínio |

## Sysmon

O [Sysmon](https://learn.microsoft.com/sysinternals/downloads/sysmon) grava detalhes que o Windows não registra por padrão. Os eventos ficam em *Microsoft-Windows-Sysmon/Operational*.

| ID | evento |
| --- | --- |
| 1 | processo criado (com hash e linha de comando) |
| 3 | conexão de rede |
| 7 | imagem (DLL) carregada |
| 8 | CreateRemoteThread (injeção de código) |
| 10 | acesso a processo (ex.: alguém lendo a memória do `lsass.exe`) |
| 11 | arquivo criado |
| 13 | valor do registro alterado |
| 22 | consulta DNS |

## combinações que merecem atenção

- vários **4625** seguidos de um **4624** para a mesma conta → força bruta que deu certo
- **4720** seguido de **4732** no grupo *Administradores* → conta nova virando admin
- **1102** ou **104** → alguém apagando rastros
- **4688** ou Sysmon **1** com `powershell.exe -enc` → comando codificado, comum em malware
