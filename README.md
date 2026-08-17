# Home SOC Lab

Documentação do meu laboratório caseiro de Blue Team / SOC, construído como parte do meu roadmap de transição de carreira para Segurança da Informação (Analista SOC N1).

## 🎯 Objetivo

Simular um ambiente corporativo simplificado para praticar detecção de ataques, análise de logs e resposta a incidentes usando ferramentas reais de mercado.

## 🏗️ Arquitetura

O lab é composto por 4 máquinas virtuais rodando no VMware Workstation, em rede Bridged:

| VM | Função | SO | IP |
|---|---|---|---|
| **Wazuh Manager** | SIEM — coleta e correlação de logs | Ubuntu 26.04 LTS | 192.168.100.157 |
| **windows-dc** | Domain Controller (Active Directory) | Windows Server 2022 | 192.168.100.160 |
| **Windows 10 Client** | Endpoint monitorado (agente Wazuh) | Windows 10 | *a definir* |
| **Kali Linux** | Máquina atacante | Kali Linux | *a definir* |

```
┌─────────────────┐
│  Wazuh Manager   │ ◄── coleta logs de todos os endpoints
│  192.168.100.157 │
└────────┬─────────┘
         │
   ┌─────┴──────┬──────────────┐
   │             │              │
┌──▼───────┐ ┌──▼────────┐ ┌───▼──────┐
│windows-dc│ │ Windows 10│ │   Kali   │
│   (AD)   │ │  Client   │ │(atacante)│
└──────────┘ └───────────┘ └──────────┘
```

## 📋 Roadmap do Lab

- [x] Instalação do Ubuntu 26.04 LTS para o Wazuh Manager
- [x] Setup inicial do Windows Server 2022 (windows-dc)
- [x] Primeiro teste com Atomic Red Team (T1087.001 - Account Discovery)
- [ ] Habilitar Advanced Audit Policy / Event ID 4688 no Windows
- [ ] Validar detecção do T1087.001 no Wazuh após auditoria habilitada
- [ ] Promover windows-dc a Domain Controller (Active Directory)
- [ ] Subir VM Kali Linux
- [ ] Primeiro ataque cruzado real (Kali → DC → Wazuh)
- [ ] Documentar regras de detecção customizadas

## 📁 Estrutura do repositório

```
home-soc-lab/
├── 01-wazuh-setup/        # Instalação e configuração do Wazuh Manager
├── 02-event-auditing/     # Configuração de auditoria do Windows (Event IDs)
├── 03-active-directory/   # Promoção a DC, configuração do AD
├── 04-kali-attacks/       # Scripts e técnicas usadas nos ataques simulados
└── 05-detections/         # Relatórios de detecção (um por técnica MITRE testada)
```

## 🧰 Ferramentas utilizadas

- **Wazuh** — SIEM / XDR open-source
- **Atomic Red Team** — simulação de técnicas MITRE ATT&CK
- **VMware Workstation** — virtualização
- **Active Directory (Windows Server 2022)** — ambiente de domínio

## 📖 Sobre mim

Estudante de Tecnólogo em Segurança da Informação (UNIASSELVI), em transição de carreira de desenvolvimento web para Blue Team / SOC. Este repositório documenta minha jornada prática de aprendizado.

📫 Contato: [LinkedIn](https://linkedin.com/in/enzo-calbo-88841b286)
