# 🌐 networking

## TCP/IP vs OSI

| TCP/IP | OSI | examples |
| --- | --- | --- |
| application | 7 application · 6 presentation · 5 session | HTTP, DNS, SSH, SMTP, TLS |
| transport | 4 transport | TCP, UDP |
| internet | 3 network | IP, ICMP |
| network access | 2 data link · 1 physical | Ethernet, Wi-Fi, ARP |

## TCP handshake

```
client                 server
   | ---- SYN ----------> |
   | <--- SYN, ACK ------ |
   | ---- ACK ----------> |   connection open
```

- Lots of `SYN` without the final `ACK`, from many IPs: possible SYN flood.
- Lots of `SYN` from one IP to many ports: port scan.
- `RST` right after the `SYN`: closed port.

## TCP flags

`SYN` opens · `ACK` acknowledges · `FIN` closes politely · `RST` tears down · `PSH` deliver now · `URG` urgent

## ports that show up most in alerts

| port | service | why watch it |
| --- | --- | --- |
| 21 | FTP | plaintext credentials |
| 22 | SSH | brute force is constant on the internet |
| 23 | Telnet | plaintext, should never be exposed |
| 25 | SMTP | email sending, spam and phishing |
| 53 | DNS (UDP/TCP) | tunneling and malicious domains |
| 80 / 443 | HTTP / HTTPS | web attacks and command and control (C2) |
| 88 | Kerberos | Active Directory attacks |
| 135 | RPC (Windows) | lateral movement |
| 137–139 | NetBIOS | enumeration on Windows networks |
| 389 / 636 | LDAP / LDAPS | Active Directory queries |
| 445 | SMB | lateral movement and ransomware |
| 1433 | SQL Server | exposed database |
| 3306 | MySQL | exposed database |
| 3389 | RDP | brute force and remote access |
| 5432 | PostgreSQL | exposed database |
| 5985 / 5986 | WinRM | remote execution on Windows |

## private IP ranges (RFC 1918)

```
10.0.0.0/8        10.0.0.0    – 10.255.255.255
172.16.0.0/12     172.16.0.0  – 172.31.255.255
192.168.0.0/16    192.168.0.0 – 192.168.255.255
```

Other special ranges: `127.0.0.0/8` (loopback), `169.254.0.0/16` (link-local, a sign that DHCP failed) and `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24` (reserved for documentation, RFC 5737).

## DNS records

| type | used for |
| --- | --- |
| A / AAAA | name → IPv4 / IPv6 |
| CNAME | alias to another name |
| MX | the domain's mail server |
| TXT | free text: SPF, DKIM, DMARC, verifications |
| NS | the domain's name servers |
| PTR | IP → name (reverse DNS) |

Odd signs in DNS: long random-looking subdomains (possible tunneling), lots of `TXT` queries and newly registered domains.
