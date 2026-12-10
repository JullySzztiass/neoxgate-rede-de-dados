# 6. Rede e VPN

[← Voltar ao README](../README.md)

## Switch da matriz

Cisco **WS-C2960S-24TD-L** (`SW-MATRIZ`) com as VLANs 3, 5, 8 e 10.

| Porta | Função | Modo |
|---|---|---|
| Gi4/0/1 | Uplink do firewall | Trunk, VLANs 3, 5, 8 e 10 |
| Gi4/0/2 | Servidor ESXi | Trunk, VLAN 3 nativa, VLANs 3 e 10 |
| Gi4/0/3 | Colaboradores | Acesso, VLAN 5 |
| Gi4/0/4 | TI | Acesso, VLAN 8 |
| Gi4/0/5 | IoT físico | Acesso, VLAN 10 |

## Firewalls FortiGate

| Firewall | Papel | Situação |
|---|---|---|
| Matriz | Saída de internet, políticas entre VLANs e túneis | Operando |
| Filial | Trunk de VLANs, SSH e túnel com o meio | Operando |
| Meio | Firewall de trânsito dentro do anel VPN | Operando |

### Políticas da matriz

As políticas seguem o princípio de menor privilégio, com um objeto por VLAN. A matriz de acesso completa está em [Topologia](02-topologia-enderecamento.md#quem-acessa-quem).

Dois detalhes que valem registro:

- A política **IOT-para-SRVmonitor** liga cada sensor da matriz (IoT1 e IoT2, com regra própria) só ao `10.0.3.20`. O syslog exigiu criar dois serviços próprios (`SYSLOG-UDP-514` e `SYSLOG-TCP-514`), porque o serviço padrão cobre só UDP e o `RSYSLOG` não serve para syslog TCP.
- Nenhuma política liga os PCs da matriz aos da filial. Só servidores e IoT atravessam os túneis.

## Anel de VPN

O firewall do meio é descrito como um firewall somente de trânsito, localizado dentro do anel. Os túneis do anel são:

- `VPN-FIL-MEIO`: `172.31.0.8/30`, liga filial e meio;
- `VPN-MTZ-MEIO`: `172.31.0.12/30`, liga matriz e meio;
- `VPN-MTZ-NUVEM`: `172.31.0.4/30`, liga matriz e nuvem;
- `VPN-FIL-NUVEM`: `172.31.0.8/30`, liga filial e nuvem.

```mermaid
flowchart LR
  F["Filial"] -->|VPN-FIL-MEIO 172.31.0.8/30| M{{"Meio - trânsito"}}
  M -->|VPN-MTZ-MEIO 172.31.0.12/30| X["Matriz"]
  X -->|VPN-MTZ-NUVEM 172.31.0.4/30| N["Nuvem"]
  N -->|VPN-FIL-NUVEM 172.31.0.8/30| F
```

A navegação da filial sai pelo anel: `VPN-FIL-MEIO`, passa pelo meio e usa `VPN-MTZ-MEIO` até a matriz. A saída de internet da matriz ocorre pela **lan2 da matriz**, também chamada **rede da escola** — não pela antiga denominação WAN. Portanto, a filial atravessa o meio e sai pela lan2/rede da escola da matriz com NAT.

### Rede da escola / lan2

A lan2 da matriz, do meio e da filial é uma única rede física do laboratório: `172.16.31.0/24`. Ela foi renomeada de **WAN** para **rede da escola**, pois a interface vista no projeto é a lan2. Os firewalls recebem os endereços dessa rede por DHCP, e os túneis com o firewall do meio usam essa interface.

### Limitação do laboratório

O FortiGate-VM do meio aceitou só algoritmos fracos (`des-*` e `null-*`), então o túnel foi alinhado em `des-sha256` com DH 14. A causa provável é a licença de avaliação, ainda não confirmada com `get system status`. Em produção a configuração seria `aes256-sha256`, com a mesma topologia e políticas.

Na validação do túnel matriz–meio, o meio descartava o IKE com `no policy configured`. A hipótese principal era a ausência de política de firewall referenciando a interface do túnel. Se não resolver, as alternativas são testar `set pfs disable` ou trocar o meio por um pfSense.

### Endereços por DHCP

Os túneis apontam para `remote-gw` fixo, mas os IPs da lan2/rede da escola vêm de DHCP. Se um mudar, o túnel cai. A correção é pedir à CTI uma reserva de DHCP.

## Boas práticas de operação

- No FortiGate cada bloco `set … next … end` já grava na configuração em execução. Mesmo assim, faça **backup** (*Configuration > Backup*) antes de mudanças grandes.
- Comandos de diagnóstico mais usados: `diagnose vpn ike gateway list`, `diagnose sniffer packet` e `diagnose debug flow`.
