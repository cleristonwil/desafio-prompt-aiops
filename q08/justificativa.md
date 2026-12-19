# Q08 - Postmortem técnico de incidente em produção

## Modelo

Claude Opus 5.5 (Anthropic), executado via Claude Code (`claude -p`).
Escolhido por ser um modelo de maior capacidade que o Sonnet 5.5 usado nas demais questões, o que combina com um raciocínio analítico sobre dados incompletos, onde o risco é concluir cedo demais.

## Framework escolhido: R-I-S-E

O cenário reúne (1) muitos artefatos de evidência, (2) um raciocínio que precisa seguir uma ordem (linha do tempo, correlação, hipóteses, opções, recomendação) e (3) um padrão de qualidade rigoroso (decisão em 20 minutos, sem afirmar causa raiz certa num incidente em andamento).

- **Role:** SRE sênior de resposta a incidentes escrevendo para um CTO. Define postura (direta, baseada em evidência, honesta sobre incerteza).
- **Input:** a decisão (rollback vs. scaling) e todos os artefatos (deploy, métricas, log, fila, cluster), separados das instruções.
- **Steps:** 7 etapas em ordem: linha do tempo, impacto, correlações (incluindo a conta do pool), hipóteses com confiança, dados faltantes, comparação das opções e recomendação condicional.
- **Expectation:** decisão em 1 minuto, fato separado de inferência, sem invenção, limite de ~900 palavras e formato de 9 seções.

## Comparação com outros frameworks

| Framework                   | O que se ganharia                                                                                                                                                                                | O que se perderia                                                                                                                                                                                        |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **R-I-S-E** (escolhido)     | Slot próprio para a evidência (Input), ordem de raciocínio garantida (Steps) e barra de qualidade explícita (Expectation). Reduz o risco de culpar o deploy só porque foi o evento mais visível. | Não tem uma frase de "objetivo" separada (a decisão fica no Input e no Expectation) nem espaço para exemplo. O prompt fica mais longo.                                                                   |
| **C-A-R-E**                 | Context descreve bem a urgência. Result foca a entrega. O Example ancora o formato com um template de postmortem.                                                                                | Se a empresa não fornece um exemplo, o "E" fica vazio ou inventado. Action é um bloco único e não dita a ordem analítica, o que favorece uma narrativa genérica que culpa o deploy.                      |
| **T-A-G**                   | Curto e rápido de escrever sob pressão de 20 minutos. O Goal expressa bem a decisão rollback vs. scaling.                                                                                        | Sem Role: perde a postura de SRE e de honestidade sobre incerteza. Sem lugar para a evidência (os dados se misturam à Task). Critérios de qualidade (confiança, fato vs. inferência) não têm onde morar. |
| R-T-F e B-A-B (descartados) | R-T-F é o mais simples. B-A-B serve para transformar um artefato (como na Q5).                                                                                                                   | R-T-F não controla o raciocínio, só o formato, e favorece conclusão precoce. B-A-B não se encaixa: aqui não há um estado "antes" a transformar num "depois".                                             |

## O que não ficou bom

- Excedeu o limite de palavras: ~1.070 contra ~900 pedidos.
- Não explorou a interação entre o HPA e as conexões: cada pod adicional soma 20 conexões, então o scale-out por CPU pode ter levado o Ledger a 240/250. Também não comentou que o HPA está no máximo com CPU em 62%, abaixo do alvo.
- Recomendou "regra no HPA" para pods × pool ≤ max_connections, mas o HPA não aplica essa regra (o correto seria limitar o maxReplicas).
- Não detalhou como executar o rollback com segurança no Argo CD.

## O que faria diferente

- Reduzir o limite de palavras no prompt ou pedir cortes explícitos (por exemplo, no máximo 4 linhas por hipótese).
- Pedir no passo 3 que o modelo analise a interação entre os componentes (HPA, pool, limite do RDS e fila), e não só cada um isolado.
- Incluir no Input o histórico de capacidade (a v2.47 já atendeu esse pico?) e as métricas do RDS, que eram as maiores lacunas.
- Pedir os passos operacionais do rollback na recomendação.
- Rodar o mesmo prompt em outro provider para comparar a recomendação.
