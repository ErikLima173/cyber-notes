# 🐧 linux

## onde ficam os logs

| o quê | Debian / Ubuntu | RHEL / Fedora |
| --- | --- | --- |
| autenticação (ssh, sudo) | `/var/log/auth.log` | `/var/log/secure` |
| sistema | `/var/log/syslog` | `/var/log/messages` |
| logins que deram certo | `last` (lê `/var/log/wtmp`) | igual |
| logins que falharam | `lastb` (lê `/var/log/btmp`) | igual |
| systemd | `journalctl` | `journalctl` |

## investigando um servidor

```bash
# quem está logado agora e quem entrou por último
w
last -a | head -20
sudo lastb -a | head -20

# falhas de ssh por IP (Debian/Ubuntu)
sudo grep "Failed password" /var/log/auth.log | grep -oE "from [0-9.]+" | sort | uniq -c | sort -rn | head

# logs do ssh pelo systemd (o serviço chama "ssh" no Debian/Ubuntu e "sshd" no RHEL)
journalctl -u ssh --since "1 hour ago"

# portas abertas e qual processo está escutando
sudo ss -tulpn

# conexões estabelecidas
ss -tnp state established

# árvore de processos
ps auxf

# arquivos alterados nas últimas 24h em pastas sensíveis
sudo find /etc /usr/bin /usr/sbin -mtime -1 -type f 2>/dev/null

# persistência: tarefas agendadas e serviços
sudo crontab -l; ls -la /etc/cron.*; cat /etc/crontab
systemctl list-timers --all
systemctl list-unit-files --state=enabled

# chaves ssh autorizadas (alguém adicionou uma?)
cat ~/.ssh/authorized_keys
sudo find / -name authorized_keys 2>/dev/null

# contas com shell de login e contas com UID 0
grep -vE "nologin|false$" /etc/passwd
awk -F: '$3 == 0 {print $1}' /etc/passwd

# o que este usuário pode fazer com sudo
sudo -l
```

## permissões

```
-rwxr-x---  1 erik dev  script.sh
│└┬┘└┬┘└┬┘
│ │  │  └── outros: nada
│ │  └───── grupo: ler e executar
│ └──────── dono: ler, escrever e executar
└────────── tipo: - arquivo, d diretório, l link
```

`chmod 750 script.sh` dá o mesmo resultado (r=4, w=2, x=1).

Arquivos com SUID (`-rwsr-xr-x`) rodam com a permissão do dono. Liste com `find / -perm -4000 -type f 2>/dev/null` e desconfie de qualquer um fora do comum.
