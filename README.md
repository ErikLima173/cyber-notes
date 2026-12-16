<h1 align="center">📓 cyber-notes</h1>

<p align="center">
  caderno de estudos de um futuro blue teamer (=^･ω･^=)<br />
  colas rápidas de redes, linux, windows e MITRE ATT&CK para consultar no dia a dia de um SOC
</p>

<p align="center">
  <img src="https://img.shields.io/badge/foco-blue_team_%2F_SOC-0D0D0D?style=for-the-badge&logoColor=E63946" alt="foco: blue team / SOC" />
  <img src="https://img.shields.io/badge/idioma-pt--BR-0D0D0D?style=for-the-badge" alt="pt-BR" />
  <img src="https://img.shields.io/badge/status-em_evolu%C3%A7%C3%A3o-E63946?style=for-the-badge" alt="em evolução" />
</p>

## 📚 índice

| arquivo | o que tem |
| --- | --- |
| [🌐 redes](redes.md) | camadas, handshake TCP, portas que mais aparecem em alerta, faixas privadas, tipos de registro DNS |
| [🐧 linux](linux.md) | onde ficam os logs e comandos para investigar um servidor |
| [🪟 eventos do windows](windows-eventos.md) | Event IDs mais importantes, tipos de logon e eventos do Sysmon |
| [🎯 MITRE ATT&CK](mitre-attack.md) | as 14 táticas em ordem e técnicas que mais aparecem em SOC |
| [🦈 wireshark](wireshark.md) | filtros de exibição e de captura prontos |
| [🚨 triagem de alertas](triagem-de-alertas.md) | roteiro de triagem e modelo de relatório de incidente |
| [🔗 recursos](recursos.md) | onde praticar e documentação oficial |

## 🐾 como uso

Escrevo as colas enquanto estudo e volto nelas quando preciso lembrar de algo rápido. Quando um assunto cresce, ele ganha um arquivo próprio.

A ferramenta [log-hunter](https://github.com/ErikLima173/log-hunter) põe em prática parte destas notas: ela lê o `auth.log` e mapeia os ataques para o MITRE ATT&CK.

> ⚠️ Conteúdo para estudo e defesa. Só teste técnicas em ambientes seus ou com autorização por escrito.
