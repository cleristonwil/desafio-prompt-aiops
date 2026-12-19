# Q03 - Relatório de redução de custos cloud

## Modelo

Gemini Hélio, nível de raciocínio médio (Google).
Escolhido como segundo provider do desafio, por lidar bem com análise numérica estruturada a partir de dados tabulares.

## Justificativa (framework T-A-G)

- **Task:** o prompt define a tarefa (relatório de FinOps para a CEO), a meta (15% sem degradar SLA) e traz o CSV completo. O modelo trabalhou sobre os dados reais: total de US$ 41.800 e meta de US$ 6.270.
- **Action:** os 7 passos numerados foram seguidos em ordem. O modelo evitou dupla contagem no EC2 (Savings Plans sobre o residual de US$ 6.150), ordenou por impacto e calculou os dois cenários. A regra "marcar a validar" foi aplicada às 4 linhas sem uso médio.
- **Goal:** o objetivo (permitir à Goldie decidir) e o formato em 4 seções geraram resumo executivo, tabela com as colunas pedidas, cenários e premissas. Conferi as contas: soma de US$ 9.115 (21,81%) e conservador de US$ 6.380,50 (15,26%) fecham.

## O que não ficou bom

- O output começou com o código Python e o console, contra a instrução "sem introdução nem conclusão".
- O resumo diz que a meta é atingível mesmo no cenário conservador, mas a folga é de apenas US$ 110 (0,26 p.p.), sem ênfase nessa fragilidade.
- Rightsizing de EC2 on-demand foi classificado como esforço "Baixo", mas exige validação de picos de carga.
- Savings Plans e Spot foram agrupados num só item, apesar de riscos diferentes.
- Não tratou que compromissos (RI e Savings Plans) só geram economia depois da compra.

## O que faria diferente

- Adicionar "Não exiba código nem cálculos intermediários; entregue apenas o relatório".
- Exigir que o veredito do resumo cite a margem do cenário conservador.
- Dar faixas de referência de economia por serviço, para o resultado depender menos das premissas do modelo.
- Pedir Savings Plans e Spot em itens separados e esclarecer como classificar o esforço.
