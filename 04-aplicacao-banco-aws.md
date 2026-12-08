# 4. Aplicação e banco na AWS

[← Voltar ao README](../README.md)

## Aplicação de cadastro de clientes

Roda no Apache e PHP do `SRV-LINUX`, em `/clientes`. O objetivo é didático: cadastrar clientes em um banco de dados, com ênfase em **quem acessa e como**.

### Autenticação

| Controle | Implementação |
|---|---|
| Login próprio | Senhas com `bcrypt` |
| Proteção de formulários | Token CSRF |
| Força bruta | Bloqueio por tentativas |
| Sessão | Com expiração |
| Login pelo AD | Modelo pronto, desligado |

### Controle de acesso por rede

O arquivo `appclientes.conf` do Apache usa `Require ip` para aceitar só as **VLANs 5 e 8**. A VLAN 3 recebe `403 Forbidden`, como o briefing pede. O teste foi feito a partir do `SRV-WIN`.

## Banco de dados na nuvem

| Item | Valor |
|---|---|
| Serviço | Amazon RDS, MariaDB 10.11 |
| Identificador | `bd-clientes-maria` (`us-east-1`) |
| Criação | CloudFormation |
| Acesso | Privado, sem endereço público |
| Transporte | TLS obrigatório |
| Endereço na VPC | `10.1.1.102:3306` |

### Caminho dos dados

```mermaid
flowchart LR
  U["Colaborador<br/>VLAN 5 ou 8"] -->|HTTPS| A["Apache + PHP<br/>10.0.3.20"]
  A -->|"VPN · TLS · 3306"| R[("RDS MariaDB<br/>10.1.1.102")]
```

### Migração

A VPN até a nuvem foi comprovada, os dados foram copiados do banco local e o `config.php` passou a apontar para o RDS. O arquivo anterior ficou guardado como backup, fora do repositório.

> **Atenção:** um primeiro RDS em PostgreSQL foi criado por engano e ainda existe. Deve ser removido para evitar custo e superfície de ataque.
