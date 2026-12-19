# Q04 - Relatório mensal de transações do Ledger

## Modelo

Claude Sonnet 5.5 (Anthropic), executado via Claude Code (`claude -p`).
Escolhido por escrever SQL correto e por seguir restrições e formato de saída explícitos.

## Justificativa (framework T-A-G)

- **Task:** o prompt define a tarefa (query PostgreSQL para o relatório de crescimento), o consumidor final (Jennifer, que não escreve SQL), o schema completo e as regras de negócio. O modelo usou só `transactions` e ignorou `customers`, como a restrição "sem JOIN não usado" pedia.
- **Action:** os 8 passos numerados viraram decisões visíveis na query: filtro `completed`, janela de 6 meses com limites inclusivo e exclusivo sobre `created_at`, fuso explícito, agrupamento por `YYYY-MM` e categoria, `/ 100.0` contra divisão inteira, ordenação e data de referência parametrizada com a dica de `CURRENT_DATE`.
- **Goal:** o objetivo (resultado pronto para os slides) e as colunas em português (`mes`, `categoria`, `qtd_transacoes`, `volume_reais`) foram seguidos, junto com o formato em 3 blocos e as premissas com um assunto cada.

## O que não ficou bom

- Adicionou `category IN (...)`, que não foi pedido. Uma categoria nova seria descartada sem aviso.
- O uso do índice `idx_transactions_created_at` foi afirmado, mas não foi verificado com `EXPLAIN`.
- Duas CTEs para um relatório simples deixam a query mais longa do que o necessário.
- O fuso (America/Sao_Paulo) foi escolha do modelo, e o sinal de `refund` e `credit_adjustment` ficou como dúvida aberta.

## O que faria diferente

- Acrescentar ao prompt: "não filtre por categoria; inclua todas as que existirem".
- Informar o fuso horário oficial da empresa e a convenção de sinal dos valores de `refund` e `credit_adjustment`.
- Pedir uma sugestão de `EXPLAIN` para validar o uso do índice e preferir uma estrutura com uma única CTE.
- Testar a query com dados de exemplo num Postgres local antes de entregar.
