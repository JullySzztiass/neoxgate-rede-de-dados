# 1. Requisitos e status

[← Voltar ao README](../README.md)

O briefing da CTI pede um ambiente corporativo completo, cobrindo nuvem, roteamento, resiliência, segurança, IoT, desenvolvimento e monitoramento. A tabela cruza cada requisito com o estado atual.

**Legenda:** ✅ atendido · 🟡 parcial · ⬜ pendente · ❔ sem registro, a confirmar

## Matriz

| Requisito | Status | Observação |
|---|---|---|
| Firewall com controle de navegação e acesso à nuvem | ✅ | Políticas por VLAN no FortiGate ([detalhes](06-rede-vpn.md)) |
| Só equipamentos autorizados acessam a rede | ❔ | Sem registro do mecanismo adotado |
| Acesso remoto com SSO e dupla autenticação | 🟡 | RDP liberado só ao grupo `GG-TI`; falta o SSO e o 2º fator |
| VPN firewall ↔ nuvem (banco de dados) | ✅ | Comprovada com acesso a `10.1.1.102:3306` |
| VPN matriz ↔ filial | ✅ | O caminho usa `VPN-MTZ-MEIO` e `VPN-FIL-MEIO`, com o firewall do meio em trânsito |
| PCs da matriz não acessam PCs da filial | ✅ | Nenhuma política liga as duas redes de PCs |
| VLAN 3 (servidores), 5 (colaboradores), 8 (TI) | ✅ | Regras de acesso entre elas em [Topologia](02-topologia-enderecamento.md) |

## Filial

| Requisito | Status | Observação |
|---|---|---|
| Escritório pequeno, 5 pessoas | ✅ | VLANs em trunk e SSH no switch |
| Firewall com controle de navegação e nuvem | 🟡 | Firewall operando; caminhos VPN em uso via o meio |
| Navegação pela matriz, não pela filial | ✅ | Tráfego de navegação: filial → meio → matriz → lan2/rede da escola |

## Ambos os escritórios (IoT)

| Requisito | Status | Observação |
|---|---|---|
| Sensores de movimento, luz e distância | 🟡 | Protótipo ESP32 simulado no Wokwi; emulador em produção |
| Alarme na matriz e na filial | ✅ | Host `IOT-FILIAL` e alarme na filial no Zabbix |
| Sensores isolados na VLAN 10 | ✅ | Matriz `10.0.10.0/24`, filial `10.1.10.0/24` |

## Rede VPN

| Requisito | Status | Observação |
|---|---|---|
| Anel matriz ↔ filial ↔ nuvem com redundância | 🟡 | Túneis e firewall do meio definidos; falta validar a falha de um link |

## Aplicação

| Requisito | Status | Observação |
|---|---|---|
| Servidor de aplicação na matriz | ✅ | Apache e PHP no `SRV-LINUX` |
| Banco de dados na nuvem | ✅ | RDS MariaDB na AWS |
| Cadastro de clientes | ✅ | Com login próprio e controle por VLAN |
| Sensores monitorados e logs gerenciados | ✅ | Zabbix, Grafana e syslog central |
