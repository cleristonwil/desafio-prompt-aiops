# TASK

Você é um engenheiro de dados sênior, especialista em PostgreSQL. Escreva a query SQL que gera o relatório de crescimento de transações dos últimos 6 meses, por categoria, para a PM Jennifer Parker usar numa apresentação à CEO. Jennifer não escreve SQL: a query será executada por outra pessoa no Ledger (PostgreSQL) e o resultado vai direto para os slides.

Schema (somente leitura):

```sql
CREATE TABLE transactions (
  id              BIGSERIAL PRIMARY KEY,
  customer_id     BIGINT NOT NULL REFERENCES customers(id),
  category        VARCHAR(32) NOT NULL,
  amount_cents    BIGINT NOT NULL,
  status          VARCHAR(16) NOT NULL,
  payment_method  VARCHAR(16),
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  completed_at    TIMESTAMPTZ
);
CREATE INDEX idx_transactions_created_at ON transactions(created_at);
CREATE INDEX idx_transactions_status ON transactions(status);
CREATE INDEX idx_transactions_category ON transactions(category);

CREATE TABLE customers (
  id          BIGSERIAL PRIMARY KEY,
  segment     VARCHAR(16) NOT NULL,
  country     CHAR(2) NOT NULL,
  signup_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Regras de negócio:

- Categorias em produção: `subscription`, `one_time`, `refund` e `credit_adjustment`.
- Só entram transações com `status = 'completed'`.
- `amount_cents` está em centavos de real e deve sair em reais com 2 casas decimais.
- A data de hoje é 2026-04-24.

# ACTION

Construa a query seguindo estes passos:

1. Filtre `status = 'completed'`.
2. Defina a janela dos últimos 6 meses corridos: de 6 meses antes de hoje (2026-04-24) até o fim do dia de hoje, inclusive. O primeiro e o último mês sairão parciais, e isso deve constar nas premissas.
3. Use a coluna `created_at` para a janela, escrevendo o filtro de forma que o índice `idx_transactions_created_at` possa ser usado (limites inclusivo/exclusivo sobre a coluna, sem aplicar função sobre ela).
4. Explicite o fuso horário usado para decidir a que mês cada transação pertence e registre isso como premissa.
5. Agrupe por mês (formato `YYYY-MM`) e por categoria.
6. Calcule duas métricas por linha: quantidade de transações e volume total em reais com 2 casas decimais. Cuidado com divisão inteira de BIGINT.
7. Ordene por mês crescente e, depois, por categoria crescente.
8. Concentre a data de referência num único lugar da query (ex.: CTE de parâmetros) com o valor 2026-04-24, comentando como trocar por `CURRENT_DATE`.

Restrições:

- Use somente as tabelas necessárias; não faça JOIN que não seja usado.
- Não invente colunas, regras ou dados. Não trate o sinal de `refund` ou `credit_adjustment`: some `amount_cents` como está e registre isso como premissa.
- Não mostre resultados de exemplo (você não tem acesso ao banco).

# GOAL

Entregar uma query pronta para executar, correta e legível, cujo resultado possa ser colado diretamente nos slides, com nomes de coluna claros em português: `mes`, `categoria`, `qtd_transacoes` e `volume_reais`.

Formato, exatamente nesta ordem, sem introdução nem conclusão:

1. Um único bloco de código `sql` com a query completa e comentários curtos nas decisões relevantes.
2. Uma tabela "Coluna | Descrição" para as 4 colunas de saída.
3. Uma seção "Premissas e pontos de atenção" com no máximo 4 itens, com um único assunto cada.
