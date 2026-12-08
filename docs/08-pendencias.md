# 8. Pendências

[← Voltar ao README](../README.md)

## Rede

- [ ] Concluir o **firewall do meio** e validar os túneis `VPN-FIL-MEIO` e `VPN-MTZ-MEIO`
- [ ] Aplicar nas políticas do meio e da matriz as interfaces novas dos túneis
- [ ] Fechar o **anel** e testar a falha de um link
- [ ] **Navegação da filial** pelo firewall da matriz
- [ ] Reserva de DHCP para os firewalls junto à CTI
- [ ] Remover as placas temporárias de internet de `SRV-LINUX`, `SRV-WIN` e IoT

## Servidores

- [ ] Subir a **VM do IoT da filial** no Workstation. O erro vinha do `%20` no nome do disco do `.ovf`; o caminho recomendado é converter com `ovftool`
- [ ] Anexar o evento **4625** como evidência do teste de RDP
- [ ] **SSO e dupla autenticação** no acesso remoto ao Windows (diferencial do briefing)
- [ ] Monitorar switch e firewalls por **SNMP** no Zabbix
- [ ] Integrar o DNS do AD ao DNS dos usuários (hoje são duas zonas)
- [ ] Criar um serviço `systemd` para o emulador subir sozinho
- [ ] Testar a reinicialização de todas as VMs e do switch


## Nuvem

- [ ] **Remover o RDS PostgreSQL** criado por engano

## Antes da entrega

- [ ] Trocar todas as senhas de teste (MariaDB, Mosquitto, Zabbix, Grafana, SSH, contas das VMs e iDRAC)
- [ ] Revogar o token da API do Zabbix usado para criar os dashboards
- [ ] Tirar o IP de teste `172.16.32.37` da regra do Apache
- [ ] Restringir a interface do Zabbix e a porta 3000 do Grafana à VLAN 8
- [ ] Desligar o SSH do ESXi e do `SRV-WIN` se não forem mais usados
- [ ] Colocar senha nas linhas `vty` do switch Cisco
- [ ] Confirmar o mecanismo que limita a rede a equipamentos autorizados
- [ ] Gerar backup das configurações e anexar ao relatório
