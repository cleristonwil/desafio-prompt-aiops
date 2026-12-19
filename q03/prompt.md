# TASK

Você é um analista de FinOps sênior. Analise o breakdown de custos AWS do último mês da Hill Valley Tech e produza o relatório de oportunidades de redução de custo que será entregue à CEO, Goldie Wilson.

Contexto: Goldie apresentou à diretoria a meta de reduzir 15% do custo cloud até o fim do trimestre, sem degradar o SLA.

Dados (CSV, valores em USD/mês):

```
servico,categoria,custo_mensal_usd,uso_medio_pct,observacao
EC2 reservada,compute,4200,72,contrato de 1 ano
EC2 on-demand,compute,8200,45,workloads variaveis
EKS,compute,6700,58,3 clusters
RDS PostgreSQL,databases,8200,62,multi-AZ
ElastiCache Redis,databases,2100,40,cluster de producao
S3 Standard,storage,3100,,5 buckets principais
EBS gp3,storage,1600,68,volumes de producao
CloudWatch Logs,observability,2800,,retencao de 90 dias
CloudWatch Metrics,observability,900,,
Data Transfer Out,network,1900,,trafego entre regioes
NAT Gateway,network,1200,,3 gateways ativos
Lambda,compute,900,30,~12M invocacoes/mes
```

# ACTION

Execute nesta ordem:

1. Calcule o custo mensal total e o valor em USD que a meta de 15% representa.
2. Identifique oportunidades de economia usando `uso_medio_pct` (baixo uso indica ociosidade ou superdimensionamento) e `observacao` (retenção, multi-AZ, número de gateways etc.).
3. Para cada oportunidade, estime a economia mensal em USD com uma premissa explícita (percentual aplicado e sobre qual base). Evite dupla contagem: se duas alavancas atuam sobre o mesmo serviço, a segunda deve ser calculada sobre o valor já reduzido pela primeira.
4. Calcule o percentual de cada oportunidade sobre a conta total.
5. Classifique o esforço (baixo, médio ou alto) e liste riscos e pré-requisitos, com atenção ao impacto no SLA.
6. Ordene as oportunidades por impacto (economia em USD), do maior para o menor.
7. Some a economia acumulada contra a meta em dois cenários: base (100% da estimativa) e conservador (70% de realização).

Regras: faça as contas de forma exata e confira que as somas fecham. Onde `uso_medio_pct` estiver vazio, a estimativa é benchmark de mercado e deve ser marcada como "a validar". Não invente dados que o CSV não traz.

# GOAL

Entregar um relatório que permita à Goldie decidir o que aprovar, dizendo com clareza se a meta de 15% é atingível, com que margem e sob quais condições. O leitor é executivo: linguagem direta e sem jargão desnecessário.

Formato, exatamente nesta ordem, sem introdução nem conclusão:

1. **Resumo executivo** (até 5 linhas): custo total, meta em USD, economia estimada, veredito sobre a meta.
2. **Tabela de oportunidades** com colunas: # | Oportunidade | Serviço | Economia/mês (USD) | % da conta | Esforço | Riscos / pré-requisitos | Premissa.
3. **Cenários vs. meta**: economia acumulada e % da conta para base e conservador.
4. **Premissas e dados faltantes**: até 4 itens.
