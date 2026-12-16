# 🦈 wireshark

## display filters (green bar, after capturing)

| filter | shows |
| --- | --- |
| `ip.addr == 192.168.0.10` | everything to or from this IP |
| `ip.src == 192.168.0.10` | only what this IP sent |
| `tcp.port == 443` | traffic on port 443 |
| `!(arp or dns or icmp)` | removes the noise |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | connection attempts only (good for spotting port scans) |
| `tcp.flags.reset == 1` | reset connections |
| `tcp.analysis.retransmission` | retransmissions (bad network or blocking) |
| `http.request` | HTTP requests |
| `http.request.method == "POST"` | form submissions and uploads |
| `http.response.code >= 400` | HTTP errors |
| `dns` | DNS queries |
| `dns.qry.name contains "example"` | queries for a domain |
| `tls.handshake.extensions_server_name` | site name in HTTPS connections (SNI) |
| `frame contains "password"` | packets containing that text |
| `smb2` | SMB traffic |
| `kerberos` | Kerberos authentication |

## capture filters (before capturing, BPF syntax)

| filter | captures |
| --- | --- |
| `host 192.168.0.10` | only this IP |
| `net 10.0.0.0/8` | a whole network |
| `port 53` | DNS only |
| `tcp port 80 or tcp port 443` | web |
| `not port 22` | everything but SSH (useful when you are connected over SSH) |

## useful shortcuts

- **Statistics → Conversations**: who talked to whom, and how much
- **Statistics → Protocol Hierarchy**: which protocols dominate the capture
- **right-click → Follow → TCP Stream**: read the whole conversation
- **File → Export Objects → HTTP**: extract files transferred over HTTP
