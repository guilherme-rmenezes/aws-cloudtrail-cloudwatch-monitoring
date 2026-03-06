# AWS Monitoring & Alerting com CloudTrail e CloudWatch

Este projeto demonstra como configurar monitoramento, auditoria e alertas em uma conta AWS utilizando CloudTrail, CloudWatch, EventBridge e SNS.

## Objetivo

Entender como implementar uma estratégia de observabilidade e resposta a incidentes na AWS usando:

* **AWS CloudTrail** para auditoria e registro de chamadas de API.
* **Amazon CloudWatch Logs** para armazenamento e consulta de logs.
* **Amazon CloudWatch Metrics e Alarms** para detecção de comportamentos anômalos.
* **Amazon EventBridge** para resposta automatizada a eventos específicos.
* **Amazon SNS** para notificações por e-mail em tempo real.
* **CloudWatch Logs Insights** para consultas analíticas nos logs.

## Ambiente

O laboratório continha:

* 1 instância Amazon EC2 associada a um grupo de segurança
* 1 trilha do AWS CloudTrail integrada ao CloudWatch Logs
* 1 tópico do Amazon SNS com inscrição de e-mail
* 1 regra do Amazon EventBridge para monitorar grupos de segurança
* 1 filtro de métrica e 1 alarme do CloudWatch para tentativas falhas de login
* 1 usuário IAM de teste para simular atividade suspeita

## Arquitetura e fluxo de eventos

### Arquitetura ao final da Tarefa 3 — Monitoramento de grupos de segurança

O diagrama abaixo mostra o fluxo onde modificações em grupos de segurança do EC2 são capturadas pelo CloudTrail, processadas pelo EventBridge e notificadas via SNS.

[![Arquitetura Tarefa 3](img/end-task-3.png)](img/end-task-3.png)

### Arquitetura ao final da Tarefa 5 — Detecção de falhas de login

O diagrama abaixo mostra o fluxo completo onde tentativas falhas de login são registradas pelo CloudTrail, filtradas pelo CloudWatch Metrics e disparam um alarme que notifica via SNS. O CloudWatch Logs Insights permite consultar os eventos diretamente.

[![Arquitetura Tarefa 5](img/end-task-5.png)](img/end-task-5.png)

## Evidências de Configuração

### Histórico de eventos do CloudTrail — AuthorizeSecurityGroupIngress

Evento registrado após a modificação de regra de entrada no grupo de segurança da instância EC2.

[![Event History](img/event-history.png)](img/event-history.png)

### Alarme do CloudWatch — FailedLogins

Notificação por e-mail recebida após o alarme `FailedLogins` entrar em estado `ALARM`, com threshold de 3 tentativas falhas em 5 minutos.

[![Alarm Email](img/alarm.png)](img/alarm.png)

### CloudWatch Logs Insights — Consulta de falhas de login

Resultado da query analítica mostrando o IP de origem, motivo do erro, região e ARN do usuário que gerou as falhas de autenticação.

[![Logs Insights](img/insights.png)](img/insights.png)

## Testes realizados

### Monitoramento de grupo de segurança (EventBridge)

Adição de regra de entrada SSH (porta 22) no grupo de segurança `LabSecurityGroup`.
Evento `AuthorizeSecurityGroupIngress` registrado no CloudTrail → regra do EventBridge invocada → notificação publicada no tópico SNS → e-mail recebido.

### Detecção de falhas de login (CloudWatch Alarm)

Três tentativas de login com senha incorreta como usuário IAM `test`.
Evento `ConsoleLogin` com `errorMessage: Failed authentication` registrado → filtro de métrica `ConsoleLoginErrors` computado → alarme `FailedLogins` disparado → notificação publicada no SNS → e-mail recebido.

## Principais aprendizados

* O CloudTrail registra todas as chamadas de API e eventos de gerenciamento por padrão nos últimos 90 dias; para retenção estendida e integração com outros serviços, é necessário configurar uma trilha com S3 e CloudWatch Logs
* O EventBridge permite resposta automatizada a eventos em tempo real, sem necessidade de polling
* Filtros de métrica do CloudWatch transformam dados de log não estruturados em métricas acionáveis
* Alarmes do CloudWatch permitem definir thresholds e notificar equipes automaticamente via SNS
* O CloudWatch Logs Insights oferece uma linguagem de query poderosa para análise forense e investigação de incidentes
* Deny explícito em políticas IAM sempre prevalece sobre allow

## Tecnologias utilizadas

* AWS CloudTrail
* Amazon CloudWatch (Logs, Metrics, Alarms, Logs Insights)
* Amazon EventBridge
* Amazon SNS
* AWS IAM
* Amazon EC2 / Security Groups
