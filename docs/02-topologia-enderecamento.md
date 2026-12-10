# 2. Topologia e endereçamento

[← Voltar ao README](../README.md)

## VLANs da matriz

| VLAN | Uso | Faixa | Endereçamento |
|---|---|---|---|
| 3 | Servidores | `10.0.3.0/24` | Fixo |
| 5 | Colaboradores | `10.0.5.0/24` | DHCP |
| 8 | TI | `10.0.8.0/24` | DHCP |
| 10 | IoT | `10.0.10.0/24` | Fixo |

Os gateways das VLANs ficam no firewall da matriz.

## Filial

| Rede | Faixa | Endereçamento |
|---|---|---|
| PCs | `10.1.5.0/24` | DHCP |
| IoT (VLAN 10) | `10.1.10.0/24` | Fixo |

## Máquinas

| Máquina | IP | Local |
|---|---|---|
| Windows Server (AD) | `10.0.3.10` | Matriz, VLAN 3 |
| Linux Server | `10.0.3.20` | Matriz, VLAN 3 |
| IoT1 | `10.0.10.10` | Matriz, VLAN 10 (VM no ESXi) |
| IoT2 | `10.0.10.20` | Matriz, VLAN 10 (VM no ESXi, segundo sensor) |
| IoT3 | `10.1.10.10` | Filial, VLAN 10 (VM no Workstation) |

## Nuvem

| Recurso | Valor |
|---|---|
| Região | `us-east-1` |
| VPC | `10.1.1.0/24` |
| Banco | RDS MariaDB 10.11 (`bd-clientes-maria`), privado, TLS obrigatório |

## Túneis VPN

| Túnel | Faixa | Pontas |
|---|---|---|
| VPN-FIL-MEIO (`VPN-FIL-MEIO`) | `172.31.0.8/30` | meio `.9`, filial `.10` |
| VPN-MTZ-MEIO (`VPN-MTZ-MEIO`) | `172.31.0.12/30` | meio `.13`, matriz `.14` |
| VPN-MTZ-NUVEM (`VPN-MTZ-NUVEM`) | `172.31.0.4/30` | matriz e nuvem |
| VPN-FIL-NUVEM (`VPN-FIL-NUVEM`) | `172.31.0.8/30` | filial e nuvem |
| Matriz ↔ Nuvem (AWS) | `169.254.10.0/30` e `169.254.10.4/30` | Faixas exigidas pela AWS |
| Filial ↔ Nuvem (AWS) | `169.254.11.0/30` e `169.254.11.4/30` | Faixas exigidas pela AWS |

Os três firewalls estão ligados à rede do laboratório chamada **rede da escola**, anteriormente referida como `lan2` ou **WAN**. Essa rede usa `172.16.31.0/24` e recebe os endereços dos firewalls por DHCP. Os túneis entre filial/meio e matriz/meio saem pela lan2/rede da escola. Os detalhes do anel estão em [Rede e VPN](06-rede-vpn.md).

## Quem acessa quem

| Origem | Destino | Permitido |
|---|---|---|
| VLAN 5 (colaboradores) | VLAN 3 (servidores) | Só aplicações: HTTP, HTTPS e ping |
| VLAN 8 (TI) | VLAN 3 | SSH, RDP, HTTP, HTTPS e ping |
| VLAN 8 (TI) | VLAN 5 e VLAN 10 | Tudo |
| VLAN 10 (IoT) | Servidor de monitoramento | Só os sensores (`10.0.10.10` e `10.0.10.20`) → `10.0.3.20`: ping, MQTT (1883/TCP) e syslog (514 UDP/TCP) |
| VLAN 3 | Aplicação `/clientes` | Bloqueado (403) |
| PCs da matriz | PCs da filial | Bloqueado nos dois sentidos |

Para ingressar máquinas no domínio, o firewall também libera as portas do AD (DNS, Kerberos, LDAP, SMB, RPC e tempo) até `10.0.3.10`.
