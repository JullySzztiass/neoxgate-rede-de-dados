<div align="center">

# NeoxGate · Rede de Dados

<p align="center"><strong>Tutoria 2026 · SENAI × CTI</strong></p>

<p align="center">
  <img src="https://img.shields.io/static/v1?label=Firewall&message=seguranca&color=red&style=for-the-badge"/>
  <img src="https://img.shields.io/static/v1?label=VPN&message=anel%20redundante&color=blue&style=for-the-badge"/>
  <img src="https://img.shields.io/static/v1?label=Cloud&message=AWS&color=orange&style=for-the-badge&logo=amazonaws"/>
  <img src="https://img.shields.io/static/v1?label=IoT&message=Dispositivo%20Emulado&color=green&style=for-the-badge"/>
  <img src="https://img.shields.io/static/v1?label=Monitoramento&message=Zabbix&color=darkred&style=for-the-badge"/>
  <img src="https://img.shields.io/static/v1?label=License&message=MIT&color=green&style=for-the-badge"/>
  <img src="https://img.shields.io/static/v1?label=STATUS&message=EM%20DESENVOLVIMENTO&color=RED&style=for-the-badge"/>
</p>

</div>

---

## O que é este projeto

A CTI propôs reproduzir o ambiente de uma empresa real: uma **matriz** e uma **filial** ligadas por VPN, um banco de dados na **nuvem**, redes segmentadas por VLAN, **sensores IoT** que detectam movimento, luz e presença, além de monitoramento centralizado. A solução cobre aplicação, banco, infraestrutura, segurança e resiliência.

Este repositório é a documentação técnica da solução da equipe **NeoxGate**.

## Visão geral

```mermaid
flowchart LR
  subgraph F["Filial · 10.1.0.0/16"]
    FPC["PCs · DHCP"]
    FIOT["IoT3 · 10.1.10.10"]
  end
  subgraph M["Matriz · 10.0.0.0/16"]
    SRV["VLAN 3 · Servidores<br/>Windows .10 · Linux .20"]
    COL["VLAN 5 · Colaboradores"]
    TI["VLAN 8 · TI"]
    IOT["VLAN 10 · IoT"]
  end
  MEIO{{"Firewall do meio"}}
  AWS[("AWS · RDS MariaDB<br/>10.1.1.0/24")]
  F <-->|VPN| MEIO
  MEIO <-->|VPN| M
  M <-->|VPN| AWS
  F <-->|VPN| AWS
```

## Situação atual

| Área | Estado | Resumo |
|---|---|---|
| Servidor, ESXi e AD | ✅ Concluído | 3 VMs no ar, domínio `ad.neoxgate.lab`, RDP restrito à TI |
| Aplicação e banco na AWS | ✅ Concluído | Cadastro de clientes com login próprio, RDS MariaDB privado com TLS |
| Monitoramento | ✅ Concluído | Zabbix, Grafana, syslog central e alertas por e-mail |
| IoT | 🟡 Em andamento | Matriz e filial funcionando; falta subir a VM da filial |
| Rede e VPN | 🟡 Em andamento | VPN entre firewalls ativa; falta o firewall do meio e o anel |
| Filial | 🟡 Em andamento | VLANs, SSH e VPN prontos; falta a navegação pela matriz |

O detalhamento de cada requisito está em [**Requisitos e status**](docs/01-requisitos.md).

## Documentação

| # | Documento | Para quem quer saber |
|---|---|---|
| 1 | [Requisitos e status](docs/01-requisitos.md) | O que o briefing pede e onde estamos |
| 2 | [Topologia e endereçamento](docs/02-topologia-enderecamento.md) | VLANs, IPs, túneis VPN e quem acessa quem |
| 3 | [Servidores, ESXi e Active Directory](docs/03-servidores-ad.md) | Como o servidor físico e o domínio foram montados |
| 4 | [Aplicação e banco na AWS](docs/04-aplicacao-banco-aws.md) | Cadastro de clientes, login, RDS e acesso por VLAN |
| 5 | [Monitoramento e IoT](docs/05-monitoramento-iot.md) | Zabbix, Grafana, syslog, sensores e alarmes |
| 6 | [Rede e VPN](docs/06-rede-vpn.md) | Switch, firewalls FortiGate e o anel de túneis |
| 7 | [Segurança](docs/07-seguranca.md) | Controles aplicados e limitações conhecidas |

## Tecnologias

`VMware ESXi 8` · `Windows Server 2025` · `Debian 12` · `Active Directory` · `Apache + PHP` · `MariaDB` · `AWS RDS + CloudFormation` · `Mosquitto (MQTT)` · `rsyslog` · `Zabbix 7.0` · `Grafana` · `FortiGate` · `Cisco IOS`

## Equipe

**NeoxGate** · SENAI · Tutoria 2026

> Nenhuma senha, chave ou token é versionado neste repositório. Valores sensíveis aparecem como `<placeholder>`.
