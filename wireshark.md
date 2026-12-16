# 🦈 wireshark

## filtros de exibição (barra verde, depois de capturar)

| filtro | mostra |
| --- | --- |
| `ip.addr == 192.168.0.10` | tudo de ou para esse IP |
| `ip.src == 192.168.0.10` | só o que saiu desse IP |
| `tcp.port == 443` | tráfego na porta 443 |
| `!(arp or dns or icmp)` | tira o ruído |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | só inícios de conexão (bom para achar port scan) |
| `tcp.flags.reset == 1` | conexões derrubadas |
| `tcp.analysis.retransmission` | retransmissões (rede ruim ou bloqueio) |
| `http.request` | requisições HTTP |
| `http.request.method == "POST"` | envios de formulário e uploads |
| `http.response.code >= 400` | erros HTTP |
| `dns` | consultas DNS |
| `dns.qry.name contains "exemplo"` | consultas para um domínio |
| `tls.handshake.extensions_server_name` | nome do site em conexões HTTPS (SNI) |
| `frame contains "password"` | pacotes com esse texto |
| `smb2` | tráfego SMB |
| `kerberos` | autenticação Kerberos |

## filtros de captura (antes de capturar, sintaxe BPF)

| filtro | captura |
| --- | --- |
| `host 192.168.0.10` | só esse IP |
| `net 10.0.0.0/8` | uma rede inteira |
| `port 53` | só DNS |
| `tcp port 80 or tcp port 443` | web |
| `not port 22` | tudo menos SSH (útil quando você está conectado por SSH) |

## atalhos úteis

- **Statistics → Conversations**: quem falou com quem e quanto
- **Statistics → Protocol Hierarchy**: quais protocolos dominam a captura
- **botão direito → Follow → TCP Stream**: lê a conversa inteira
- **File → Export Objects → HTTP**: extrai arquivos trafegados em HTTP
