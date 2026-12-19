# Q07 - Runbook para alerta recorrente

## Modelo

Gemini Hélio, nível de raciocínio médio (Google).
Escolhido por já ter sido usado na Q3 como segundo provider e por lidar bem com documentos procedurais longos e estruturados.

## Justificativa (framework R-I-S-E)

- **Role:** "SRE sênior que escreve runbooks para quem nunca viu o sistema" levou a um texto com comandos copiáveis, resultado esperado e ação seguinte em cada passo.
- **Input:** o alerta, o ambiente completo e a lista do que NÃO foi informado fizeram o modelo usar placeholders (`<ARGOCD_APP_NAME>`, `<GRAFANA_DASHBOARD_URL>`, `<SQS_QUEUE_NAMES>`) e listá-los como lacunas, sem inventar URLs, filas ou queries.
- **Steps:** as 6 etapas viraram a estrutura do runbook: causas prováveis que ordenam 7 passos de diagnóstico do mais seguro ao mais invasivo, mitigações com pré-condição, comando, risco e verificação, critérios de escalação, critério de encerramento e pós-incidente. As interações do ambiente pedidas no prompt (HPA só por CPU, Argo CD revertendo mudanças manuais) apareceram nos avisos.
- **Expectation:** os critérios e o formato de 8 seções produziram um documento na ordem pedida, com limiares marcados "sugerido, calibrar", avisos de impacto antes das mitigações e critérios de escalação objetivos com o SLA de 15/30 minutos.

## O que não ficou bom

- Passo 7 usa `kubectl exec -l`, que não é suportado, e assume `curl` na imagem.
- A mitigação de rollback não menciona que o `argocd app rollback` exige desativar o auto-sync nem que é preciso reverter o commit no repositório.
- O comando do SQS não passa `--region` e o placeholder fala em nomes quando o comando precisa de URLs.
- Citou `pprof` (Go) sem a linguagem ter sido informada; o Passo 4 não tem comando.

## O que faria diferente

- Pedir que o modelo use apenas flags e comandos que existam nas versões estáveis, sem depender de binários não garantidos na imagem, e que explicite pré-condições do `argocd app rollback`.
- Informar a linguagem do Chronos e diferenciar "nome da fila" de "URL da fila" no Input.
- Pedir escalação paralela mais cedo, alinhada ao SLA de resposta do time sênior.
- Validar os comandos contra a documentação oficial antes de publicar o runbook.
