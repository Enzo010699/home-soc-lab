# Relatório de Detecção — T1087.001 (Account Discovery)

**Ambiente:** Home SOC Lab
**Data:** 17/08/2026
**Analista:** Enzo Calbo
**Técnica MITRE ATT&CK:** T1087.001 — Account Discovery: Local Account

---

## 1. Objetivo

Validar se o ambiente de monitoramento (Wazuh) é capaz de detectar atividade de reconhecimento de contas locais, simulada por meio do framework Atomic Red Team, e identificar a causa de uma detecção ausente registrada em teste anterior.

## 2. Ambiente de teste

| Componente | Detalhe |
|---|---|
| Wazuh Manager | Ubuntu Server, 192.168.100.157 |
| Endpoint monitorado | Windows Server 2022 ("windows-dc"), 192.168.100.160 |
| Rede | VMware Workstation, modo Bridged |
| Ferramenta de simulação | Atomic Red Team (Invoke-AtomicTest) |
| Stack de monitoramento | Wazuh Manager, Wazuh Indexer, Wazuh Dashboard |

## 3. Contexto do problema

Em teste anterior, a execução do T1087.001 no endpoint Windows não gerou nenhum alerta visível no Wazuh. A hipótese inicial era de que o Windows Event Log não estava auditando criação de processos (Event ID 4688), já que essa auditoria não vem habilitada por padrão no Windows.

## 4. Ações realizadas

### 4.1 Habilitação de auditoria de processos

A Advanced Audit Policy do windows-dc foi ajustada para habilitar o registro do Event ID 4688 (criação de processo). A geração do evento foi confirmada localmente via Event Viewer antes de prosseguir.

### 4.2 Validação de conectividade do agente

Foi confirmado, via `agent_control -l` no Wazuh Manager, que o agente Windows (`windows-dc`) estava com status **Active**, descartando problema de conectividade entre agente e manager.

### 4.3 Diagnóstico de coleta de log

Para isolar se o problema estava na coleta ou na geração de alerta, foi temporariamente habilitado o `logall` (arquivamento de todo log recebido, independentemente de gerar alerta) no `ossec.conf` do Manager, seguido de reinício do serviço `wazuh-manager`.

Durante o diagnóstico, foi identificado um travamento no serviço `WazuhSvc` no endpoint Windows, contornado por meio de parada e reinício manual (`net stop` / `net start`), já que o cmdlet `Restart-Service` do PowerShell não conseguiu concluir a operação.

### 4.4 Confirmação da chegada de log no Wazuh

Após o reinício do agente, a execução do teste T1087.001 foi repetida. A checagem no `archives.log` do Manager confirmou a chegada de eventos referentes à execução do teste.

### 4.5 Análise via Wazuh Dashboard

O acesso ao Wazuh Dashboard foi restabelecido (credenciais recuperadas a partir do arquivo `wazuh-install-files.tar`, gerado na instalação original). A busca em Discover, filtrando por `agent.name: "windows-dc"`, retornou os eventos do teste, incluindo:

- `data.win.eventdata.newProcessName`: `C:\Windows\System32\net1.exe`
- `data.win.eventdata.parentProcessName`: `C:\Windows\System32\net.exe`
- `data.win.eventdata.commandLine`: `net1 localgroup` / `net1 user`

## 5. Causa raiz identificada

O evento é corretamente gerado pelo Windows, coletado pelo agente e recebido pelo Wazuh Manager. A ausência de alerta visível não decorre de falha de configuração de auditoria ou de conectividade — ambas foram validadas como funcionais.

A causa raiz é a ausência de uma regra de detecção específica para o padrão observado. O evento é processado pela regra genérica de criação de processo:

| Campo | Valor |
|---|---|
| rule.id | 67027 |
| rule.description | A process was created. |
| rule.level | 3 |

O nível 3 corresponde a severidade baixa/informativa na escala do Wazuh, insuficiente para gerar alerta destacado ou notificação. Não existe, na configuração atual, uma regra customizada que correlacione o par `parentProcessName: net.exe` + `commandLine` contendo `localgroup` ou `user` como possível atividade de reconhecimento de contas (T1087.001).

## 6. Conclusão

O pipeline de detecção está operacional de ponta a ponta:

```
Atomic Red Team → Windows Event Log → Wazuh Agent → Wazuh Manager → Wazuh Indexer → Wazuh Dashboard
```

A limitação identificada está na camada de regras de detecção, não na coleta ou na infraestrutura. Trata-se de um cenário representativo de ambientes reais, nos quais a auditoria padrão de fornecedores de SIEM cobre eventos genéricos, mas não sinais específicos de táticas do MITRE ATT&CK — cabendo ao analista de detecção desenvolver regras customizadas (use cases) para fechar essa lacuna.

## 7. Próximos passos

1. Criar regra customizada em `local_rules.xml` no Wazuh Manager, elevando o nível de severidade quando `parentProcessName` contiver `net.exe` e `commandLine` contiver `localgroup` ou `user`, com descrição referenciando T1087.001.
2. Reexecutar o teste Atomic Red Team e validar a geração do alerta com o novo nível de severidade no Dashboard.
3. Promover o windows-dc a Domain Controller (Active Directory).
4. Adicionar uma VM Kali Linux ao ambiente para simulação de cenário de ataque cruzado (Kali ataca → DC registra → Wazuh detecta com a regra customizada → análise).
