```sql
-- Relatório de crescimento de transações: últimos 6 meses, por mês e categoria
WITH parametros AS (
  SELECT
    DATE '2026-04-24'          AS data_ref,  -- Para rodar com a data atual, troque por: CURRENT_DATE
    'America/Sao_Paulo'::text  AS fuso       -- Fuso usado para definir a janela e o mês de cada transação
),
janela AS (
  SELECT
    fuso,
    -- Início inclusivo: 00:00 do dia 6 meses antes de data_ref, no fuso definido
    ((data_ref - INTERVAL '6 months')::date)::timestamp AT TIME ZONE fuso AS inicio_inclusivo,
    -- Fim exclusivo: 00:00 do dia seguinte a data_ref (inclui o dia de hoje inteiro)
    (data_ref + 1)::timestamp AT TIME ZONE fuso                           AS fim_exclusivo
  FROM parametros
)
SELECT
  to_char(t.created_at AT TIME ZONE j.fuso, 'YYYY-MM') AS mes,            -- mês decidido no fuso explícito
  t.category                                           AS categoria,
  COUNT(*)                                             AS qtd_transacoes,
  ROUND(SUM(t.amount_cents) / 100.0, 2)                AS volume_reais    -- 100.0 evita divisão inteira de BIGINT
FROM transactions AS t
CROSS JOIN janela AS j
WHERE t.status = 'completed'
  AND t.category IN ('subscription', 'one_time', 'refund', 'credit_adjustment')
  -- Filtro sem função sobre created_at, para permitir o uso de idx_transactions_created_at
  AND t.created_at >= j.inicio_inclusivo
  AND t.created_at <  j.fim_exclusivo
GROUP BY 1, 2
ORDER BY mes ASC, categoria ASC;
```

| Coluna | Descrição |
|---|---|
| `mes` | Mês da transação no formato `YYYY-MM`, calculado a partir de `created_at` no fuso America/Sao_Paulo. |
| `categoria` | Categoria da transação: `subscription`, `one_time`, `refund` ou `credit_adjustment`. |
| `qtd_transacoes` | Quantidade de transações com `status = 'completed'` no mês e na categoria. |
| `volume_reais` | Soma de `amount_cents` convertida para reais, com 2 casas decimais. |

## Premissas e pontos de atenção

1. **Meses parciais:** a janela vai de 2025-10-24 00:00 a 2026-04-24 23:59:59 (inclusive). Por isso `2025-10` (a partir do dia 24) e `2026-04` (até o dia 24) são parciais e não são comparáveis a meses completos nos slides.
2. **Fuso horário:** o fuso `America/Sao_Paulo` é uma premissa minha, porque o enunciado não define um. Ele decide a janela e o mês de cada transação. Se o negócio usar outro fuso (por exemplo, UTC), altere o valor em `parametros`, porque transações perto da virada do mês podem mudar de mês.
3. **Sinal dos valores:** `refund` e `credit_adjustment` entram com `amount_cents` exatamente como estão no banco, sem inversão de sinal. Se o banco guardar esses valores como positivos, o `volume_reais` deles aparecerá somado e não subtraído. Confirme a convenção antes de apresentar totais combinados.
4. **Combinações sem dados:** o resultado só tem linhas para combinações mês/categoria que tenham transações. Meses sem nenhuma transação de uma categoria não aparecem com zero. Categorias fora das 4 de produção são excluídas.
