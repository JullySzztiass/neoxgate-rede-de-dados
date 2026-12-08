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
| Matriz | Saída de internet, políticas entre VLANs, túneis | Operando |
| Filial | Trunk de VLANs, SSH, túnel com a matriz | Operando |
| Meio | Intermedia os túneis entre filial e matriz | Pendente |

### Políticas da matriz

As políticas seguem o princípio de menor privilégio, com um objeto por VLAN. A matriz de acesso completa está em [Topologia](02-topologia-enderecamento.md#quem-acessa-quem).

Dois detalhes que valem registro:

- A política **IOT-para-SRVmonitor** liga cada sensor da matriz (IoT1 e IoT2, com regra própria) só ao `10.0.3.20`. O syslog exigiu criar dois serviços próprios (`SYSLOG-UDP-514` e `SYSLOG-TCP-514`), porque o serviço padrão cobre só UDP e o `RSH` não serve para syslog TCP.
- Nenhuma política liga os PCs da matriz aos da filial. Só servidores e IoT atravessam os túneis.

## Anel de VPN

O diagrama do projeto mostra duas VPNs passando pelo firewall do meio, então o túnel direto montado no início foi substituído por dois túneis:

```mermaid
flowchart LR
  F["Filial"] -->|VPN-FIL-MEIO| M{{"Meio"}}
  M -->|VPN-MTZ-MEIO| X["Matriz"]
  X -->|VPN AWS| N["Nuvem"]
  N -->|VPN AWS| F
```

O anel fecha em **filial → meio → matriz → nuvem → filial**. Se um link cair, o tráfego segue pelo caminho restante. A navegação da filial atravessa o meio e sai pela WAN da matriz com NAT.

### Limitação do laboratório

O FortiGate-VM do meio aceitou só algoritmos fracos (`des-*` e `null-*`), então o túnel foi alinhado em `des-sha256` com DH 14. A causa provável é a licença de avaliação, ainda não confirmada com `get system status`. Em produção a configuração seria `aes256-sha256`, com a mesma topologia e as mesmas políticas.

Na validação do túnel matriz–meio, o meio descartava o IKE com `no policy configured`. A hipótese principal era a ausência de política de firewall referenciando a interface do túnel. Se não resolver, as alternativas são testar `set pfs disable` ou trocar o meio por um pfSense.

### Endereços por DHCP

Os túneis apontam para `remote-gw` fixo, mas os IPs vêm de DHCP. Se um mudar, o túnel cai. A correção é pedir à CTI uma reserva de DHCP.

## Boas práticas de operação

- No FortiGate cada bloco `set … next … end` já grava na configuração em execução. Mesmo assim, faça **backup** (*Configuration > Backup*) antes de mudanças grandes.
- Comandos de diagnóstico mais usados: `diagnose vpn ike gateway list`, `diagnose sniffer packet` e `diagnose debug flow`.
