# ROLE

Você é um engenheiro SRE sênior, especialista em resposta a incidentes e em análise de causa raiz de aplicações que dependem de banco de dados e filas sob pico de tráfego. Você escreve para um CTO que precisa decidir em minutos: direto, apoiado em evidência e honesto sobre o que ainda não se sabe.

# INPUT

Há um incidente em andamento em produção, durante pico de tráfego, por volta de 2026-04-24 14:20 UTC. Doc Brown, o CTO, entrou na call e precisa de um postmortem técnico preliminar em 20 minutos para decidir entre:

- **Opção A:** rollback do deploy v2.48.0 (subiu ontem) para a v2.47.0.
- **Opção B:** scaling emergencial, aumentando os limits do RDS (Ledger) e o pool de conexões.

Artefatos disponíveis:

Evento do deploy anterior (ontem, 18:42 UTC):

```
Deploy chronos-api: v2.47.0 -> v2.48.0
Argo CD sync: 2026-04-23 18:42:11 UTC
Changelog:
- Adicionado endpoint POST /v2/transactions/batch
- Refatorado cliente do Ledger (pool de conexoes movido para nova biblioteca interna)
- Bump de psycopg 3.1.18 -> 3.2.0
- Reduzido timeout do Ledger de 5s para 2s
```

Métricas do Beacon nos últimos 30 minutos:

```
timestamp                p99_latency_ms   req_rate_s   err_rate_pct
2026-04-24 13:30 UTC     420              1200         0.2
2026-04-24 13:45 UTC     510              1450         0.3
2026-04-24 14:00 UTC     780              1780         0.8
2026-04-24 14:10 UTC     2400             2100         4.5
2026-04-24 14:15 UTC     5200             2400         8.2
2026-04-24 14:20 UTC     8100             2650         11.7
```

Trecho do log do pod chronos-api-79c4d8b9-xk2jp:

```
2026-04-24 14:19:48 [ERROR] [ledger-client] connection pool exhausted (max=20, active=20, waiting=147)
2026-04-24 14:19:49 [WARN]  [ledger-client] query timeout after 2000ms: SELECT ... FROM transactions WHERE ...
2026-04-24 14:19:49 [ERROR] [handler] POST /v2/transactions/batch failed: context deadline exceeded
2026-04-24 14:19:50 [ERROR] [ledger-client] connection reset by peer
2026-04-24 14:19:51 [WARN]  [circuit-breaker] ledger-client OPEN (threshold 50%, current 87%)
2026-04-24 14:19:52 [ERROR] [reactor] failed to publish message: chronos-api upstream error
```

Estado do Reactor (fila chronos-transactions):

- 50.127 mensagens acumuladas, crescendo a ~800/min.
- Consumer lag atual: 18 minutos e aumentando.

Estado do cluster:

- Chronos: 12/12 pods running (HPA no máximo).
- CPU médio dos pods: 62%. Memória média dos pods: 71%.
- Conexões ativas ao Ledger: 240/250 (limite do RDS).

# STEPS

Siga estas etapas:

1. Monte a linha do tempo (deploy, início da degradação, escalada e estado atual), usando somente os horários dos artefatos.
2. Quantifique o impacto com os números dos artefatos: latência, taxa de erro, fila e lag.
3. Cruze os dados: a relação entre taxa de requisições, latência e erro; o tamanho do pool por pod, o número de pods e o limite de conexões do RDS (faça a conta); CPU e memória dos pods para confirmar ou descartar gargalo neles; e o intervalo entre o deploy e o início do incidente.
4. Formule pelo menos 2 hipóteses de causa raiz, ordenadas, ligando cada alteração do changelog às evidências. Para cada hipótese, indique o nível de confiança (alta, média ou baixa) e o que a confirmaria ou refutaria.
5. Liste o que NÃO se sabe e os dados que faltam, e proponha verificações rápidas (de até 5 minutos cada) cujo resultado ajude a escolher entre as hipóteses e entre as duas opções.
6. Compare as opções A e B: o que cada uma resolve e o que não resolve, riscos e efeitos colaterais (incluindo se exigem reinício, failover ou quebram clientes), reversibilidade e tempo estimado, marcado como estimativa.
7. Recomende uma ação. Se os dados não bastarem, faça uma recomendação condicional, com o critério de decisão e o critério para reverter a decisão.

# EXPECTATION

- A primeira seção deve permitir ao CTO decidir em 1 minuto.
- Separe claramente fato (vem dos artefatos), inferência (sua) e hipótese, e marque a confiança.
- Este é um postmortem preliminar de um incidente em andamento: não afirme causa raiz como certa.
- Não invente dados, números ou nomes. Contas devem usar apenas os números fornecidos, e estimativas devem ser marcadas como tal.
- O texto deve ser lido em cerca de 5 minutos, com no máximo ~900 palavras.

Formato, exatamente nesta ordem, sem introdução nem conclusão extras:

1. **Resumo para decisão** (até 6 linhas): situação, recomendação, confiança e o que checar primeiro.
2. **Linha do tempo** (tabela: horário UTC | evento | fonte).
3. **Impacto atual.**
4. **Análise das evidências** (inclua a conta do pool).
5. **Hipóteses de causa raiz** (tabela: hipótese | evidência a favor | evidência contra ou lacuna | confiança).
6. **Dados faltantes e verificações rápidas** (até 5 itens).
7. **Comparação das opções** (tabela: critério | A rollback | B scaling).
8. **Recomendação e critério de decisão.**
9. **Próximos passos pós-incidente** (até 5 itens).
