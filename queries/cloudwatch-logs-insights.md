# CloudWatch Logs Insights — Queries utilizadas

Este arquivo contém as queries utilizadas no laboratório para consultar logs do CloudTrail via CloudWatch Logs Insights.

---

## Query 1 — Tentativas falhas de login no Console AWS

Filtra eventos de `ConsoleLogin` com falha de autenticação e agrupa por IP de origem, motivo do erro, região e identidade IAM.

**Log group:** `CloudTrailLogGroup`

```
filter eventSource="signin.amazonaws.com"
    and eventName="ConsoleLogin"
    and responseElements.ConsoleLogin="Failure"
| stats count(*) as Total_Count
    by sourceIPAddress as Source_IP,
       errorMessage as Reason,
       awsRegion as AWS_Region,
       userIdentity.arn as IAM_Arn
```

**Campos retornados:**

| Campo | Descrição |
|---|---|
| `Source_IP` | IP de origem da tentativa de login |
| `Reason` | Mensagem de erro retornada pela AWS |
| `AWS_Region` | Região onde o evento ocorreu |
| `IAM_Arn` | ARN do usuário IAM que tentou autenticar |
| `Total_Count` | Total de tentativas falhas agrupadas |

**Resultado esperado:** registros com `Reason = "Failed authentication"` agrupados por IP de origem, evidenciando o usuário e a origem das tentativas.

---

## Como executar no console AWS

1. Acesse o console do **Amazon CloudWatch**
2. No painel de navegação, selecione **Logs Insights**
3. Em **Select log group(s)**, selecione `CloudTrailLogGroup`
4. Cole a query no campo de consulta
5. Selecione o intervalo de tempo desejado (ex: última 1 hora)
6. Clique em **Run query**
