# Runbook: Alto uso de memória nos pods do Chronos API

- **Alerta coberto:** `[CRITICAL] High memory usage on Chronos API pods (>85% for 10min)` (disparado pelo Beacon em `#oncall-chronos`)
- **Impacto provável:** Risco iminente de encerramento de pods por `OOMKilled` (código 137), aumento de latência nas requisições, falhas HTTP 5xx, perda temporária de capacidade de processamento e acúmulo de mensagens nas filas do Reactor (SQS).
- **Tempo-alvo de resolução (MTTR):** 15 minutos _(sugerido, calibrar)_ — atualmente entre 30 e 40 minutos sem procedimento documentado.

---

## 2. Pré-requisitos (acessos e ferramentas)

Antes de iniciar, confirme que você possui:

- **Ferramentas instaladas:** `kubectl`, `aws` CLI e `argocd` CLI.
- **Acesso ao cluster EKS:** contexto configurado para o cluster de produção com permissão de leitura (`get`, `list`, `describe`, `logs`, `top`) e escrita (`rollout restart`, `scale`) no namespace `production`.
- **Acesso ao Argo CD:** login ativo via CLI/UI com permissão de visualização, `sync` e `rollback` na aplicação `<ARGOCD_APP_NAME>`.
- **Acesso à AWS:** credenciais válidas para consulta ao SQS (filas `<SQS_QUEUE_NAMES>`) na região `<AWS_REGION>`.
- **Acesso à observabilidade:** Grafana (`<GRAFANA_DASHBOARD_URL>`), Beacon (`<BEACON_LOGS_URL>`) e Slack (`#oncall-chronos`).

**Validação rápida de conectividade:**

```bash
kubectl auth can-i get pods -n production

```

**Resultado esperado:** Retornar `yes`. Se retornar `no` ou erro de autenticação, renove suas credenciais do EKS antes de prosseguir.

---

## 3. Diagnóstico

Execute os passos na ordem abaixo (do mais rápido e seguro ao mais invasivo). As causas prováveis investigadas são: **(1)** limite de memória mal dimensionado, **(2)** deploy recente com regressão/vazamento, **(3)** crescimento gradual (memory leak), **(4)** pico de tráfego e **(5)** dependência lenta (Ledger/PostgreSQL ou Reactor/SQS) acumulando requisições em memória.

### Passo 1 — Verificar status dos pods, reinícios e OOMKilled

- **Objetivo:** Identificar se algum pod já está sofrendo `OOMKilled`, em `CrashLoopBackOff` ou com alto número de reinícios recentes.
- **Comando:**

```bash
kubectl get pods -n production -l app=chronos-api -o wide
kubectl get events -n production --sort-by='.lastTimestamp' | grep -E 'chronos-api|OOMKilling|Evicted' | tail -n 20

```

- **Resultado esperado:** Todos os pods em estado `Running` com `READY 1/1`, `RESTARTS` igual a `0` (ou estável) e nenhum evento `OOMKilling` nos últimos 30 minutos.
- **Se anormal:** Se houver `OOMKilled` ou reinícios frequentes, priorize estabilizar a capacidade na seção **4 (Mitigação)** após checar o deploy recente (Passo 3).

### Passo 2 — Verificar consumo atual, requests/limits e estado do HPA

- **Objetivo:** Medir a distribuição de memória entre os pods (se é um pod isolado ou todos) e confirmar limites configurados e o comportamento do HPA (que só escala por CPU, alvo 70%).
- **Comando:**

```bash
kubectl top pods -n production -l app=chronos-api
kubectl get hpa -n production
kubectl get deployment chronos-api -n production -o jsonpath='{.spec.template.spec.containers[*].resources}{"\n"}'

```

- **Resultado esperado:** Uso de memória equilibrado entre as réplicas (diferença `< 15%` _(sugerido, calibrar)_) e abaixo de `85%` de `<MEMORY_LIMIT>`. HPA entre 4 e 12 réplicas com CPU abaixo de `70%`.
- **Se anormal:**
- _Apenas 1 ou 2 pods altos:_ provável vazamento local ou requisição específica presa; siga para o Passo 5 e considere reinício pontual.
- _Todos os pods altos com CPU baixa (`< 50%` _(sugerido, calibrar)_):_ o HPA **não** vai escalar sozinho. Siga para o Passo 3.
- _`requests`/`limits` iguais ou muito próximos do consumo de baseline:_ provável limite mal dimensionado; registre para ajuste definitivo.

### Passo 3 — Verificar deploys recentes no Argo CD e no Kubernetes

- **Objetivo:** Identificar se um deploy recente (últimas 24h) do repositório `hvt/chronos-api` introduziu regressão ou vazamento de memória.
- **Comando:**

```bash
argocd app get <ARGOCD_APP_NAME>
argocd app history <ARGOCD_APP_NAME>
kubectl rollout history deployment/chronos-api -n production

```

- **Resultado esperado:** Aplicação `Synced` e `Healthy`, sem revisões publicadas imediatamente antes do início da subida de memória (verifique no gráfico do Grafana `<GRAFANA_DASHBOARD_URL>`).
- **Se anormal:** Se o aumento de memória começou logo após um deploy recente (até 2 horas após a revisão _(sugerido, calibrar)_), o rollback via Argo CD (**Mitigação B**) é o caminho mais seguro.

### Passo 4 — Analisar padrão de memória (crescimento gradual vs. degrau/pico)

- **Objetivo:** Diferenciar um vazamento gradual (serrote/rampa contínua) de um pico repentino de tráfego ou lote grande em processamento.
- **Comando:** Acesse `<GRAFANA_DASHBOARD_URL>` e observe a memória dos pods nas últimas `6h` e `24h` _(sugerido, calibrar)_ junto à taxa de requisições (RPS) e latência.
- **Resultado esperado:** Curva de memória estável/plana, acompanhando variações proporcionais de RPS.
- **Se anormal:**
- _Rampa contínua sem aumento de RPS:_ forte indício de vazamento de memória (memory leak).
- _Subida abrupta junto com pico de RPS:_ pico de tráfego; avalie escala horizontal (**Mitigação C**).

### Passo 5 — Inspecionar logs recentes no Beacon e nos pods

- **Objetivo:** Buscar erros de alocação, timeouts de banco/fila, retries excessivos ou endpoints/payloads anômalos.
- **Comando:**

```bash
kubectl logs -n production -l app=chronos-api --tail=100 --since=15m | grep -iE 'error|timeout|oom|memory|pool|deadlock|retry'

```

Complemente no Beacon com a query `<BEACON_QUERY_CHRONOS_ERRORS>` para o intervalo da última `1h` _(sugerido, calibrar)_.

- **Resultado esperado:** Sem picos de `timeout`, erros de pool de conexões ou stack traces repetitivos.
- **Se anormal:** Timeouts em Ledger ou retries em Reactor indicam acúmulo de requisições em memória (siga para os Passos 6 e 7). Registre exemplos de logs para o escalonamento.

### Passo 6 — Checar acúmulo de filas no Reactor (SQS)

- **Objetivo:** Verificar se o aumento de mensagens na fila está gerando maior consumo de memória ou se os consumidores estão travados.
- **Comando:**

```bash
for queue in <SQS_QUEUE_NAMES>; do
  echo "=== $queue ==="
  aws sqs get-queue-attributes \
    --queue-url "$queue" \
    --attribute-names ApproximateNumberOfMessages ApproximateNumberOfMessagesNotVisible ApproximateAgeOfOldestMessage
done

```

- **Resultado esperado:** `ApproximateNumberOfMessages` estável ou zerando rapidamente e `ApproximateAgeOfOldestMessage` baixo (`< 60s` _(sugerido, calibrar)_).
- **Se anormal:** Idade da mensagem e volume em crescimento indicam que os pods não estão dando vazão ou estão presos em dependência lenta (verifique o Passo 7).

### Passo 7 — Checar sinais de lentidão no Ledger (PostgreSQL) via métricas da aplicação

- **Objetivo:** Confirmar se conexões lentas ou esgotamento de pool do PostgreSQL estão retendo objetos em memória nos pods do Chronos.
- **Comando:**

```bash
kubectl exec -n production -l app=chronos-api -- curl -s localhost:<METRICS_PORT>/metrics | grep -iE 'db|sql|pool|ledger|latency|http_requests_in_flight'

```

_(Nota: substitua `<METRICS_PORT>` pela porta de métricas caso não seja a padrão do serviço.)_

- **Resultado esperado:** Baixo número de requisições em voo (`in_flight`), pool de conexões com folga e sem espera de conexão.
- **Se anormal:** Requisições em voo e conexões pendentes em alta confirmam gargalo no Ledger. Não faça apenas restart dos pods — escale para `@chronos-core` e informe o achado.

---

## 4. Mitigação

> **Aviso importante:** Todas as ações abaixo alteram o estado do cluster de produção. Execute **apenas após concluir o diagnóstico** e anuncie a ação antes no canal `#oncall-chronos`. Como o **Argo CD** pode reverter alterações manuais (caso `selfHeal` esteja ativo), alterações permanentes ou de escala devem ser sincronizadas/ajustadas via Argo CD ou acompanhadas imediatamente após a ação.

### Mitigação A — Restart controlado (rolling restart) para aliviar vazamento de memória

- **Quando usar / Pré-condição:** Crescimento gradual de memória ou pods acima de `85%` sem deploy recente culpado e sem gargalo ativo no Ledger.
- **Risco / Impacto:** Reinicialização sequencial dos pods; possível breve aumento de latência se o cluster já estiver sob carga. Não corrige a causa raiz (a memória voltará a subir se houver vazamento).
- **Comando:**

```bash
# Para reiniciar apenas 1 pod isolado acima do limite:
kubectl delete pod <NOME_DO_POD> -n production

# OU para reiniciar todo o Deployment de forma gradual:
kubectl rollout restart deployment/chronos-api -n production

```

- **Verificação:**

```bash
kubectl rollout status deployment/chronos-api -n production --timeout=5m
kubectl top pods -n production -l app=chronos-api

```

Confirme que todos os pods subiram (`Running 1/1`) e que o consumo de memória caiu para abaixo de `60%` _(sugerido, calibrar)_.

### Mitigação B — Rollback via Argo CD (se houver deploy recente)

- **Quando usar / Pré-condição:** Passo 3 identificou deploy recente de `hvt/chronos-api` coincidindo com o início do aumento de memória.
- **Risco / Impacto:** Reverte alterações funcionais ou correções da última versão. Prefira sempre o Argo CD (não `kubectl rollout undo`), pois o Argo CD sobrescreve alterações manuais feitas direto no cluster.
- **Comando:**

```bash
# Confira o ID da revisão anterior estável no histórico do Passo 3:
argocd app rollback <ARGOCD_APP_NAME> <REVISION_ID_ANTERIOR>
argocd app wait <ARGOCD_APP_NAME> --health --sync --timeout 300

```

- **Verificação:**

```bash
argocd app get <ARGOCD_APP_NAME>
kubectl top pods -n production -l app=chronos-api

```

Confirme status `Healthy`/`Synced` na revisão anterior e queda estável do uso de memória abaixo de `70%` _(sugerido, calibrar)_. Avise no `#oncall-chronos` que o rollback foi executado para evitar novo deploy automático da versão problemática.

### Mitigação C — Escala manual temporária (para pico de tráfego ou alívio rápido)

- **Quando usar / Pré-condição:** Pico de tráfego legítimo ou alto consumo distribuído com CPU baixa (onde o HPA não escala sozinho). O HPA atual permite até `12` réplicas.
- **Risco / Impacto:** Aumenta o consumo de memória/CPU do cluster EKS e o número de conexões abertas ao Ledger (PostgreSQL). **Atenção:** o Argo CD e o próprio HPA podem reverter a escala manual em poucos minutos; se o `selfHeal` estiver ativo ou o HPA reduzir as réplicas por CPU baixa, ajuste o `minReplicas` no repositório `hvt/chronos-api` (via PR) ou pause temporariamente a auto-sync do Argo CD durante o incidente.
- **Comando:**

```bash
# Exemplo: escalar de 6 para 10 réplicas (não ultrapasse 12 sem validar capacidade do Ledger):
kubectl scale deployment/chronos-api -n production --replicas=10

```

- **Verificação:**

```bash
kubectl get hpa -n production
kubectl get pods -n production -l app=chronos-api
kubectl top pods -n production -l app=chronos-api

```

Confirme que as novas réplicas estão `Running 1/1`, o consumo médio de memória por pod reduziu e o número de réplicas não foi revertido pelo Argo CD/HPA após 5 minutos _(sugerido, calibrar)_.

---

## 5. Critérios de escalação

Acione o time **`@chronos-core`** no canal `#oncall-chronos` assim que qualquer condição abaixo ocorrer.

- **SLA de resposta:** **15 minutos** em horário comercial | **30 minutos** fora do horário comercial.

| Condição objetiva                                                                                                                                           | Ação                                                                           |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| Memória continua `> 85%` em qualquer pod **10 minutos** _(sugerido, calibrar)_ após a mitigação aplicada                                                    | Escalar para `@chronos-core` solicitando investigação de aplicação/heap dump   |
| Mais de `2` eventos de `OOMKilled` nos últimos `15 minutos` _(sugerido, calibrar)_ mesmo após restart ou escala                                             | Escalar para `@chronos-core` com prioridade máxima                             |
| Sintoma retorna (`> 85%`) em menos de `30 minutos` _(sugerido, calibrar)_ após restart ou rollback                                                          | Escalar para `@chronos-core` (suspeita de vazamento severo ou carga anômala)   |
| Gargalo confirmado no **Ledger (PostgreSQL)** ou acúmulo persistente no **Reactor (SQS)** com `ApproximateAgeOfOldestMessage > 300s` _(sugerido, calibrar)_ | Escalar para `@chronos-core` (e acionar DBA/time responsável pela dependência) |
| Rollback via Argo CD falha ou não retorna `Healthy` em `5 minutos` _(sugerido, calibrar)_                                                                   | Escalar para `@chronos-core` para intervenção no pipeline/manifestos           |
| Alerta ativo por mais de `20 minutos` _(sugerido, calibrar)_ sem causa identificada                                                                         | Escalar para `@chronos-core`                                                   |

**O que incluir ao escalar no `#oncall-chronos`:**

1. Horário de início do alerta e tempo decorrido.
2. Saída resumida do `kubectl top pods`, contagem de `OOMKilled` e revisão atual do Argo CD.
3. Mitigações já executadas (ex.: restart, rollback, escala) e qual foi o efeito.
4. Sinais encontrados nas dependências (logs de erro, idade da fila SQS, estado do Ledger).
5. Link para o dashboard `<GRAFANA_DASHBOARD_URL>` e recorte do Beacon `<BEACON_LOGS_URL>`.

---

## 6. Critério de encerramento

O incidente só pode ser marcado como resolvido no Beacon quando **todos** os itens abaixo forem verdadeiros:

- [ ] Uso de memória de **todos** os pods `chronos-api` abaixo de `75%` _(sugerido, calibrar)_ de forma estável por pelo menos `15 minutos` _(sugerido, calibrar)_.
- [ ] Nenhum evento novo de `OOMKilled` ou reinício de pod nos últimos `15 minutos` _(sugerido, calibrar)_.
- [ ] Aplicação `Synced` e `Healthy` no Argo CD (ou pausa temporária de `selfHeal` devidamente documentada e com responsável para reativar).
- [ ] Filas do Reactor (SQS) sem crescimento contínuo e idade da mensagem mais antiga dentro do normal.
- [ ] Alerta `[CRITICAL] High memory usage on Chronos API pods (>85% for 10min)` normalizado no Beacon.
- [ ] Comunicação de encerramento publicada em `#oncall-chronos` com resumo da ação tomada.

---

## 7. Pós-incidente

Como esse alerta dispara em média **4 vezes por semana**, cada ocorrência precisa gerar rastreabilidade para atacar a causa raiz e eliminar o ruído operacional:

1. **Registro obrigatório (no ticket/thread do incidente):**

- Data, hora de disparo e duração total até a estabilização.
- Padrão observado (vazamento gradual, pico de tráfego, deploy recente, dependência lenta ou limite mal dimensionado).
- Revisão do Argo CD em execução no momento do incidente.
- Mitigação aplicada e se houve necessidade de escalonamento.

2. **Coleta para análise de causa raiz (antes de reiniciar, se possível em recorrência):**

- Solicitar/coletar perfil de memória (heap dump/pprof) ou métricas detalhadas de GC/runtime no próximo evento recorrente.

3. **Ações preventivas a abrir/atualizar no backlog do `@chronos-core`:**

- Revisar `requests`/`limits` de memória do `chronos-api` com base no uso real.
- Avaliar inclusão de métrica de memória ou fila SQS no autoscaling (ex.: KEDA ou HPA customizado), já que o HPA atual escala apenas por CPU.
- Corrigir eventual leak de memória identificado em `hvt/chronos-api` ou ajustar concorrência/timeouts nas integrações com Ledger e Reactor.

4. **Revisão deste runbook:** Atualizar comandos, limiares marcados como _(sugerido, calibrar)_ ou lacunas abaixo assim que novas informações forem confirmadas.

---

## 8. Premissas e lacunas

1. **Nomenclatura de Deployment e label (premissa):** Assume-se `chronos-api` como nome do Deployment e `app=chronos-api` como label seletora; confirmar no cluster de produção.
2. **Nome da aplicação no Argo CD (lacuna):** Substituir `<ARGOCD_APP_NAME>` pelo nome real da aplicação que gerencia `hvt/chronos-api`.
3. **Observabilidade e consultas (lacuna):** Preencher `<GRAFANA_DASHBOARD_URL>`, `<BEACON_LOGS_URL>`, `<BEACON_QUERY_CHRONOS_ERRORS>` e confirmar `<METRICS_PORT>`.
4. **Filas do Reactor / SQS (lacuna):** Preencher `<SQS_QUEUE_NAMES>` e `<AWS_REGION>` com as URLs exatas das filas consumidas pelo Chronos.
5. **Dimensionamento de memória (lacuna):** Confirmar e documentar os valores atuais de `requests` e `limits` de memória (`<MEMORY_LIMIT>`) para calibrar corretamente os limiares do alerta e do runbook.
