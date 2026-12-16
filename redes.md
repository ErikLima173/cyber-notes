# 🌐 redes

## modelo TCP/IP x OSI

| TCP/IP | OSI | exemplos |
| --- | --- | --- |
| aplicação | 7 aplicação · 6 apresentação · 5 sessão | HTTP, DNS, SSH, SMTP, TLS |
| transporte | 4 transporte | TCP, UDP |
| internet | 3 rede | IP, ICMP |
| acesso à rede | 2 enlace · 1 física | Ethernet, Wi-Fi, ARP |

## handshake TCP

```
cliente                servidor
   | ---- SYN ----------> |
   | <--- SYN, ACK ------ |
   | ---- ACK ----------> |   conexão aberta
```

- Muitos `SYN` sem o `ACK` final, vindos de vários IPs: pode ser SYN flood.
- Muitos `SYN` de um IP para várias portas: varredura de portas (port scan).
- `RST` logo após o `SYN`: porta fechada.

## flags TCP

`SYN` abre · `ACK` confirma · `FIN` encerra com educação · `RST` derruba · `PSH` entrega já · `URG` urgente

## portas que mais aparecem em alerta

| porta | serviço | por que ficar de olho |
| --- | --- | --- |
| 21 | FTP | credenciais em texto puro |
| 22 | SSH | força bruta é constante na internet |
| 23 | Telnet | texto puro, não deveria estar exposto |
| 25 | SMTP | envio de e-mail, spam e phishing |
| 53 | DNS (UDP/TCP) | tunelamento e domínios maliciosos |
| 80 / 443 | HTTP / HTTPS | ataques web e comando e controle (C2) |
| 88 | Kerberos | ataques a Active Directory |
| 135 | RPC (Windows) | movimentação lateral |
| 137–139 | NetBIOS | enumeração em redes Windows |
| 389 / 636 | LDAP / LDAPS | consultas ao Active Directory |
| 445 | SMB | movimentação lateral e ransomware |
| 1433 | SQL Server | banco exposto |
| 3306 | MySQL | banco exposto |
| 3389 | RDP | força bruta e acesso remoto |
| 5432 | PostgreSQL | banco exposto |
| 5985 / 5986 | WinRM | execução remota no Windows |

## faixas de IP privadas (RFC 1918)

```
10.0.0.0/8        10.0.0.0    – 10.255.255.255
172.16.0.0/12     172.16.0.0  – 172.31.255.255
192.168.0.0/16    192.168.0.0 – 192.168.255.255
```

Outras especiais: `127.0.0.0/8` (loopback), `169.254.0.0/16` (link-local, sinal de DHCP falhando) e `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24` (reservadas para documentação, RFC 5737).

## registros DNS

| tipo | para quê |
| --- | --- |
| A / AAAA | nome → IPv4 / IPv6 |
| CNAME | apelido para outro nome |
| MX | servidor de e-mail do domínio |
| TXT | texto livre: SPF, DKIM, DMARC, verificações |
| NS | servidores de nome do domínio |
| PTR | IP → nome (DNS reverso) |

Sinais estranhos em DNS: subdomínios longos e aleatórios (possível tunelamento), muitas consultas `TXT` e domínios recém-registrados.
