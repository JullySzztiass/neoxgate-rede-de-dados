# 3. Servidores, ESXi e Active Directory

[← Voltar ao README](../README.md)

## Servidor físico

Um **Dell PowerEdge T440** com **VMware ESXi 8.0 U3e** hospeda as quatro VMs da matriz: dois servidores e dois sensores IoT, todos ligados ao mesmo switch virtual. A instalação foi feita pela iDRAC, com a ISO montada como mídia virtual.

| Item | Valor |
|---|---|
| Processador | 8 CPUs, Intel Xeon Bronze 3106 (1,70 GHz) |
| Memória | 15,56 GB |
| Armazenamento | `datastore1`, 150,75 GB em RAID 0 |

### Rede do ESXi

| Placa | vSwitch | Destino |
|---|---|---|
| `vmnic0` | `vSwitch0` | Rede da escola: gerência do ESXi e internet temporária das VMs |
| `vmnic1` | `vSwitch-lab` | Trunk do switch Cisco da matriz |

O `vSwitch-lab` tem dois port groups, e cada grupo de VMs fica no seu:

| Port group | VLAN | VMs |
|---|---|---|
| **Vlan3-SRV** | 3 (nativa, sem tag) | `SRV-WIN` e `SRV-LINUX` |
| **Vlan10-iot** | 10 (com tag) | `IoT1` e `IoT2` |

```mermaid
flowchart TB
  subgraph ESXi["Dell T440 · ESXi 8.0 U3e"]
    subgraph VS["vSwitch-lab"]
      subgraph PG3["Vlan3-SRV"]
        W["SRV-WIN"]
        L["SRV-LINUX"]
      end
      subgraph PG10["Vlan10-iot"]
        I1["IoT1"]
        I2["IoT2"]
      end
    end
  end
  VS ==>|"vmnic1 · trunk"| SW["Switch Cisco · Gi4/0/2"]
```

## Máquinas virtuais

| VM | Sistema | Recursos | Função |
|---|---|---|---|
| SRV-WIN | Windows Server 2025 | 2 vCPU, 6 GB, 90 GB Thin | Active Directory e DNS do domínio |
| SRV-LINUX | Debian 12 | 2 GB | Aplicação, banco local de apoio, MQTT, syslog e Zabbix |
| IoT1 | Debian 12 | 2 vCPU, 2 GB, 8 GB | Emulador do sensor |
| IoT2 | Debian 12 | Sem registro | Segundo sensor da matriz, na mesma VLAN do IoT1, com a mesma configuração e identidade própria |

**Migração Thick → Thin.** O disco do Windows foi exportado e importado com `ovftool`, porque o export pelo navegador estourava o tempo. A operação liberou cerca de 65 GB, e a integridade foi validada por hash SHA256 contra o manifesto.

## Active Directory

O domínio **`ad.neoxgate.lab`** (NetBIOS `NEOXGATE`) tem um único controlador, o `SRV-WIN`, que também roda o DNS da zona.

| Item | Situação |
|---|---|
| Saúde do domínio | `dcdiag` limpo em conectividade, serviços, NetLogon e FSMO |
| SYSVOL e NETLOGON | Compartilhados |
| Estrutura | OUs `TI` e `Colaboradores`, grupos `GG-TI` e `GG-Colaboradores` |
| Linux no domínio | `SRV-LINUX` ingressado com `realm join` e `sssd` |
| RDP | Liberado só ao grupo `GG-TI` |

**Teste do RDP.** Um usuário da TI abriu a sessão e um usuário comum foi recusado. Falta anexar o evento **4625** do log de segurança como evidência.

**Detalhe operacional.** O `/etc/resolv.conf` do Linux precisa apontar para `10.0.3.10`, porque a placa de internet temporária o reescreve a cada reinício. Pelo mesmo motivo, essa placa fica desativada no Windows: o controlador registraria o IP dela no DNS e os clientes das outras VLANs receberiam o endereço errado.
