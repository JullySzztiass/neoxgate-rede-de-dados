# 5. Monitoramento e IoT

[← Voltar ao README](../README.md)

## Fluxo dos dados

O sensor nunca fala direto com o Zabbix. Os dados seguem dois caminhos independentes até o servidor:

```mermaid
flowchart LR
  subgraph V10["VLAN 10 · IoT"]
    E["Emulador<br/>leituras a cada 5 s"]
    RS1["rsyslog do IoT"]
  end
  subgraph V3["VLAN 3 · SRV-LINUX"]
    MQ["Mosquitto<br/>1883/TCP"]
    BR["Ponte mqtt2zabbix"]
    RS2["rsyslog central<br/>514"]
    Z["Zabbix server"]
  end
  E -->|MQTT| MQ --> BR -->|10051| Z
  E -.->|linha ALARME| RS1 -->|syslog| RS2 --> Z
```

## Sensores e alarme

Cada sensor da matriz (IoT1 e IoT2) roda o seu próprio emulador (`/opt/iot/emulador.sh`) e segue o mesmo fluxo acima, com identificação própria.

O emulador reproduz o protótipo do ESP32, que foi validado no Wokwi com PIR, LDR e ultrassônico. O alarme sobe para `1` se houver **movimento**, **luz acima de 2000** ou **presença a menos de 30 cm**.

| Cenário | Efeito |
|---|---|
| `normal` | Tudo em repouso, `alarme = 0` |
| `movimento` | `pir = 1` e `alarme = 1` |
| `luz` | `ldr` alto e `alarme = 1` |
| `presenca` | Distância abaixo de 30 cm e `alarme = 1` |

As mensagens usam o tópico `sensores/<local>/leitura` com JSON (`local`, `pir`, `ldr`, `dist`, `alarme`). O Mosquitto não aceita acesso anônimo e tem dois usuários com permissões separadas: o sensor **só publica** e a ponte **só lê**.

## Zabbix 7.0

| Host | O que monitora |
|---|---|
| `SRV-LINUX` | Portas e serviços (syslog, MQTT, Apache), ponte e logs (alarmes, 403, erros do Apache, falhas de SSH) |
| `IOT-MATRIZ` | PIR, LDR, distância e alarme |
| `IOT-FILIAL` | Mesmos itens, para o alarme da filial |
| Host do IoT2 | Mesmos itens e triggers do `IOT-MATRIZ`, com host próprio |
| `SRV-WIN` | Agente 2 com o template *Windows by Zabbix agent* |

### Triggers

| Trigger | Condição |
|---|---|
| Alarme ativo | `alarme = 1` |
| Movimento, presença ou luz fora do expediente | Sensor ativo antes das 8h ou depois das 18h |
| Sensor sem dados | Nenhum valor de PIR em 2 minutos |
| Serviço parado | Syslog, Mosquitto, Apache ou ponte |
| Active Directory, RDP e força bruta | Eventos do `SRV-WIN` e falhas de login |

Os alertas são enviados por **e-mail** à equipe.

## Dashboards

| Ferramenta | Painéis |
|---|---|
| Zabbix | IoT, Infraestrutura e Active Directory |
| Grafana | Visão geral, Windows, Linux e IoT |

Um **portal "Rede de Dados"** reúne os links do Zabbix e do Grafana e um `resumo.php` que lê os hosts e os dashboards.

## Syslog central

O `rsyslog` do `SRV-LINUX` recebe os logs de todos os equipamentos e guarda um arquivo por host e programa em `/var/log/remoto/<host>/<programa>.log`, com rotação diária e 14 arquivos compactados.
