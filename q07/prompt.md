# ROLE

Você é um engenheiro SRE sênior, especialista em operação de aplicações em Kubernetes (EKS) e em escrever runbooks que um plantonista consegue seguir sozinho, de ponta a ponta, sem conhecer o sistema.

# INPUT

Alerta a cobrir, disparado pelo Beacon no canal de plantão em média 4 vezes por semana:
`[CRITICAL] High memory usage on Chronos API pods (>85% for 10min)`

Hoje quem assume o plantão gasta de 30 a 40 minutos para resolver, e o tempo varia muito porque não existe procedimento documentado. Lorraine Baines, líder da SRE, quer um runbook que qualquer plantonista consiga seguir sem depender de quem conhece o sistema.

Ambiente:

- Chronos roda no EKS, namespace `production`, com 6 réplicas e HPA configurado (mínimo 4, máximo 12, alvo de CPU 70%).
- Deploy via Argo CD a partir do repositório `hvt/chronos-api`.
- Dependências diretas: Ledger (PostgreSQL) e Reactor (filas SQS).
- Observabilidade: métricas expostas em `/metrics`, logs centralizados no Beacon, dashboards no Grafana.
- Ferramentas disponíveis ao plantão: `kubectl`, `aws cli` e `argocd cli`.
- Canal de plantão: `#oncall-chronos` no Slack.
- Time sênior de escalação: `@chronos-core`, com SLA de resposta de 15 minutos em horário comercial e 30 minutos fora dele.

Não foram informados e você não deve inventar: nome do Argo CD application, URLs e nomes de dashboards, nomes das filas SQS, valores de requests e limits de memória e queries do Beacon. Onde precisar, use placeholders entre `<>` e liste-os nas lacunas. Você pode assumir `chronos-api` como nome do Deployment e `app=chronos-api` como label, registrando isso como premissa a confirmar.

# STEPS

Para produzir o runbook, siga estas etapas:

1. Liste as causas prováveis de memória alta (crescimento gradual ou vazamento, pico de tráfego, deploy recente, dependência lenta acumulando requisições, limite mal dimensionado) e use essa lista para ordenar o diagnóstico do mais barato e seguro ao mais invasivo.
2. Escreva os passos iniciais de diagnóstico (no máximo 8). Cada passo tem: objetivo, comando exato, resultado esperado (como distinguir normal de anormal) e próxima ação.
3. Escreva as ações de mitigação, cada uma com pré-condição, comando, risco e verificação. Leve em conta que o HPA só escala por CPU, então não resolve sozinho um problema de memória, e que o Argo CD pode reverter mudanças feitas manualmente no cluster.
4. Defina critérios objetivos de escalação para `@chronos-core`, com números e tempos e não com "se parecer grave", incluindo o SLA de resposta e o que informar ao escalar.
5. Defina um critério objetivo de encerramento do incidente.
6. Defina o que registrar depois do incidente, considerando que o alerta se repete cerca de 4 vezes por semana e que é preciso atacar a causa raiz.

# EXPECTATION

O resultado é um runbook em Markdown que um plantonista que nunca viu o Chronos consiga executar copiando e colando comandos. Critérios:

- Todo comando é completo (com namespace `production` e seletores), e toda etapa termina com uma verificação explícita do que deve ser observado.
- Ações que mudam o estado do cluster (restart, rollback, escala) trazem aviso de impacto e só aparecem depois do diagnóstico.
- Valores numéricos que você propuser (limiares e tempos) devem ser marcados como "sugerido, calibrar".
- Nada inventado: URLs, nomes de dashboards, filas ou queries.

Formato, exatamente nesta ordem, sem introdução nem conclusão fora do runbook:

1. Cabeçalho: título, alerta coberto, impacto provável e tempo-alvo de resolução.
2. Pré-requisitos (acessos e ferramentas).
3. Diagnóstico (passos numerados no formato: Objetivo | Comando | Resultado esperado | Se anormal).
4. Mitigação.
5. Critérios de escalação (tabela: Condição objetiva | Ação).
6. Critério de encerramento (checklist).
7. Pós-incidente.
8. Premissas e lacunas, com no máximo 5 itens e um assunto cada.
