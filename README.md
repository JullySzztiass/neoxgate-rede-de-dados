<div align="center">

# NeoxGate · Rede de Dados

<p align="center"><strong>Tutoria 2026 · SENAI × CTI</strong></p>

<p align="center">
  <img src="https://img.shields.io/static/v1?label=Firewall&message=seguranca&color=red&style=for-the-badge"/>
  <img src="https://img.shields.io/static/v1?label=VPN&message=anel%20redundante&color=blue&style=for-the-badge"/>
  <img src="https://img.shields.io/static/v1?label=Cloud&message=AWS&color=orange&style=for-the-badge&logo=amazonaws"/>
  <img src="https://img.shields.io/static/v1?label=IoT&message=Dispositivo%20Emulado&color=green&style=for-the-badge"/>
  <img src="https://img.shields.io/static/v1?label=Monitoramento&message=Zabbiz&color=darkred&style=for-the-badge"/>
  <img src="https://img.shields.io/static/v1?label=License&message=MIT&color=green&style=for-the-badge"/>
  <img src="https://img.shields.io/static/v1?label=STATUS&message=EM%20DESENVOLVIMENTO&color=RED&style=for-the-badge"/>
</p>

</div>

---

## O que é este projeto

A CTI propôs reproduzir o ambiente de uma empresa real: uma **matriz** e uma **filial** ligadas por VPN, um banco de dados na **nuvem**, redes segmentadas por VLAN, **sensores IoT** que detectam movimento, luminosidade e distância, e monitoramento centralizado.

Este repositório é a documentação técnica da solução da equipe **NeoxGate**.

## Arquitetura

<p align="center">
  <img src="./docs/img/ctitopologia.png" alt="Topologia inicial do projeto, definida pela CTI" width="100%" />
  <br><sub>Topologia solicitada pela CTI</sub>
</p>

<p align="center">
  <img src="./docs/img/ee88a100-cc3b-4115-994e-ae10935c639e.webp" alt="Diagrama Final neoxGate" width="100%" />
  <br><sub>Diagrama Final neoxGate (referência inicial; o ambiente implantado segue os documentos abaixo)</sub>
</p>

## Situação atual

| Área | Estado | Resumo |
|---|---|---|
| Servidor, ESXi e AD | ✅ Concluído | 3 VMs no ar, domínio `ad.neoxgate.lab`, RDP restrito à TI |
| Aplicação e banco na AWS | ✅ Concluído | Cadastro de clientes com login próprio, RDS MariaDB privado com TLS |
| Monitoramento | ✅ Concluído | Zabbix, Grafana, syslog central e alertas por e-mail |
| IoT | ✅ Concluído | Matriz e filial funcionando |
| Rede e VPN | ✅ Concluído | Anel com filial, meio em trânsito e matriz ativo |
| Filial e Matriz | ✅ Concluído | VLANs, SSH e VPN prontos |

O detalhamento de cada requisito está em [**Requisitos e status**](docs/01-requisitos.md).

## Documentação

| # | Documento | Para quem quer saber |
|---|---|---|
| 1 | [Requisitos e status](docs/01-requisitos.md) | O que o briefing pede e onde estamos |
| 2 | [Endereçamento](docs/02-topologia-enderecamento.md) | VLANs, IPs, túneis VPN e quem acessa quem |
| 3 | [Servidores, ESXi e Active Directory](docs/03-servidores-ad.md) | Como o servidor físico e o domínio foram montados |
| 4 | [Aplicação e banco na AWS](docs/04-aplicacao-banco-aws.md) | Cadastro de clientes, login, RDS e acesso por VLAN |
| 5 | [Monitoramento e IoT](docs/05-monitoramento-iot.md) | Zabbix, Grafana, syslog, sensores e alarmes |
| 6 | [Rede e VPN](docs/06-rede-vpn.md) | Switch, firewalls FortiGate e o anel de túneis |
| 7 | [Segurança](docs/07-seguranca.md) | Controles aplicados e limitações conhecidas |

## Tecnologias

`VMware ESXi 8` · `Windows Server 2025` · `Debian 12` · `Active Directory` · `Apache + PHP` · `MariaDB` · `AWS RDS + CloudFormation` · `Mosquitto (MQTT)` · `rsyslog` · `Zabbix 7.0` · `FortiGate` · `FortiGate VM` · `Cisco 2960` · `VPN IPsec`

## Desenvolvedores/Contribuintes :octocat:

<table align="center">
  <tr>
    <td align="center" valign="top" width="110">
      <a href="https://github.com/JullySzztiass"><img src="https://github.com/JullySzztiass.png" width="80" height="80" alt="Jully Ferrari"/></a><br />
      <sub><b>Jully Ferrari</b></sub><br />
      <sub>Documentação</sub><br />
      <a href="https://github.com/JullySzztiass"><sub>GitHub</sub></a><br />
      <a href="https://www.linkedin.com/in/jullyzzsitas/"><sub>LinkedIn</sub></a>
    </td>
    <td align="center" valign="top" width="110">
      <a href="https://github.com/Dedenyee"><img src="https://github.com/Dedenyee.png" width="80" height="80" alt="Vinícius"/></a><br />
      <sub><b>Vinícius</b></sub><br />
      <sub>Servidor</sub><br />
      <a href="https://github.com/Dedenyee"><sub>GitHub</sub></a><br />
      <a href="https://www.linkedin.com/in/vin%C3%ADcius-christovam/"><sub>LinkedIn</sub></a>
    </td>
    <td align="center" valign="top" width="110">
      <a href="https://github.com/isabellyyvitoria"><img src="https://github.com/isabellyyvitoria.png" width="80" height="80" alt="Isabelly"/></a><br />
      <sub><b>Isabelly</b></sub><br />
      <sub>Firewall</sub><br />
      <a href="https://github.com/isabellyyvitoria"><sub>GitHub</sub></a><br />
      <a href="https://www.linkedin.com/in/isabellysvantos/"><sub>LinkedIn</sub></a>
    </td>
  </tr>
</table>

<table align="center">
  <tr>
    <td align="center" valign="top" width="110">
      <a href="https://github.com/gluane"><img src="https://github.com/gluane.png" width="80" height="80" alt="Luane"/></a><br />
      <sub><b>Luane</b></sub><br />
      <sub>Firewall</sub><br />
      <a href="https://github.com/gluane"><sub>GitHub</sub></a><br />
      <a href="https://www.linkedin.com/in/luane-gon%C3%A7alves-669bb9288/"><sub>LinkedIn</sub></a>
    </td>
    <td align="center" valign="top" width="110">
      <a href="https://github.com/kaua-brito"><img src="https://github.com/kaua-brito.png" width="80" height="80" alt="Kaua Brito"/></a><br />
      <sub><b>Kaua Brito</b></sub><br />
      <sub>Switch &amp; IoT</sub><br />
      <a href="https://github.com/kaua-brito"><sub>GitHub</sub></a><br />
      <a href="https://www.linkedin.com/in/kaua-de-oliveira-brito-37a4b53b9/"><sub>LinkedIn</sub></a>
    </td>
  </tr>
</table>

## Licença

Distribuído sob a [licença MIT](LICENSE).

Copyright :copyright: 2026 · Projeto Rede de Dados (SENAI e CTI)

> Referência: [Preparação pré-projeto](https://miro.com/app/board/uXjVHhTdmiQ=/?share_link_id=182961988823)
