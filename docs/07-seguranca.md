# 7. Segurança

[← Voltar ao README](../README.md)

## Controles aplicados

| Camada | Controle |
|---|---|
| Rede | Segmentação por VLAN e firewall com política mínima entre elas |
| Rede | Equipamentos autorizados identificados e controlados na matriz e na filial |
| Rede | IoT isolado na VLAN 10, alcançando só o necessário para o monitoramento |
| Rede | Isolamento entre PCs da matriz e da filial |
| Transporte | VPN IPsec entre matriz, filial e nuvem; TLS obrigatório no RDS |
| Dados | Banco privado na AWS, sem endereço público |
| Identidade | Active Directory com grupos; RDP restrito a `GG-TI` |
| Identidade | SSO e dupla autenticação implementados e em funcionamento |
| Aplicação | `bcrypt`, CSRF, bloqueio por tentativas e sessão com expiração |
| Aplicação | Acesso só das VLANs 5 e 8 |
| MQTT | Sem acesso anônimo; sensor só publica e ponte só lê |
| Credenciais | Segredos em arquivos com permissão restrita, fora dos scripts |
| Detecção | Triggers de força bruta, RDP, falhas de SSH e acessos 403 |

## Limitações conhecidas

Estes pontos precisam constar na entrega por transparência:

| Limitação | Impacto | Mitigação |
|---|---|---|
| Criptografia DES no túnel do meio | Mais fraca que o padrão | Restrita ao laboratório; em produção, `aes256-sha256` |
| Senha do MQTT visível em `ps` | Exposição local no servidor | Acesso ao servidor restrito à TI |
| RAID 0 no servidor | Falha de disco perde todas as VMs | Manter cópias das VMs fora do servidor |
| Console do ESXi e GRUB das VMs | Controle total sobre as VMs | Restringir o acesso ao ESXi e à iDRAC |

## Checklist de entrega

| Item | Situação |
|---|---|
| Senhas administrativas trocadas | ✅ Concluído |
| Token revogado | ✅ Concluído |
| SSH desligado onde não é necessário | ✅ Concluído |
| IP de teste removido | ✅ Concluído |
| Nenhuma senha, token ou configuração sensível versionada | ✅ Concluído |

## Higiene de credenciais

Nenhuma senha, token ou `running-config` é versionado. O `.gitignore` já bloqueia os padrões mais comuns. O `show running-config` do Cisco nunca deve ser publicado, porque contém o hash do enable secret.
