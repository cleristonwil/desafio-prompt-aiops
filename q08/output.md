## 1. Resumo para decisão

**Situação [F]:** p99 de 8.100 ms e erro de 11,7% às 14:20. O pool do Ledger está esgotado (20/20 ativas, 147 em espera), o circuit breaker está aberto e há 50.127 mensagens na fila.
**Recomendação [I]:** **Opção A (rollback)**, desde que as checagens 1 a 3 da seção 6 não a vetem. A opção B, com o RDS como está, não fecha a conta: 12 pods × 20 = 240 de 250 conexões.
**Confiança:** média. A causa raiz não está confirmada.
**Checar primeiro (≤5 min):** se a v2.48.0 tem migração de schema ou clientes usando `/v2/transactions/batch`; CPU e sessões do RDS; estados no `pg_stat_activity`.

## 2. Linha do tempo

| Horário UTC | Evento | Fonte |
|---|---|---|
| 04-23 18:42:11 | Deploy v2.47.0 → v2.48.0 | Argo CD |
| 04-24 13:30 | Base: p99 420 ms, 1.200 req/s, 0,2% de erro | Beacon |
| 13:45 | Leve alta: 510 ms, 1.450 req/s, 0,3% | Beacon |
| 14:00 | Começa a degradação: 780 ms, 0,8% | Beacon |
| 14:10 | Escalada: 2.400 ms, 4,5% | Beacon |
| 14:15 | 5.200 ms, 8,2% | Beacon |
| 14:19:48 | Pool esgotado (20/20, 147 em espera) | log do pod |
| 14:19:49–50 | Timeout de 2000 ms, falha do batch, connection reset | log do pod |
| 14:19:51 | Circuit breaker OPEN (87%) | log do pod |
| 14:20 | 8.100 ms, 2.650 req/s, 11,7% | Beacon |

## 3. Impacto atual

- **[F]** O p99 está 19× acima da base (420 → 8.100 ms) e o erro subiu de 0,2% para 11,7%.
- **[I]** 11,7% de 2.650 req/s dá cerca de 310 req/s falhando.
- **[F]** Fila `chronos-transactions`: 50.127 mensagens, crescendo cerca de 800/min. O lag é de 18 min e sobe.
- **[F]** O HPA está no máximo (12/12). Não há folga para escalar horizontalmente.

## 4. Análise das evidências

- **Conta do pool [F→I]:** 20 conexões/pod × 12 pods = **240**. É exatamente o número de conexões ativas no RDS (240/250). Sobram 10.
  - Subir o pool sem subir o limite do RDS estoura o limite. Exemplo: 12 × 30 = 360 > 250.
  - Mais pods não ajudam pelo mesmo motivo.
- **Carga × latência [I]:** o tráfego subiu 2,2× (1.200 → 2.650), mas a latência subiu 19× e o erro 58×. Essa resposta não linear indica saturação de um recurso compartilhado, não falta de capacidade proporcional.
- **Pods [F→I]:** CPU de 62% e memória de 71%. O gargalo não está nos pods. Eles estão esperando conexão.
- **Intervalo [F→I]:** cerca de 19h20 entre o deploy e o início da degradação. Não é falha imediata do deploy. É compatível com um defeito que só aparece sob carga de pico ou com um vazamento acumulado. Também é compatível com carga orgânica pura.
- **Banco [lacuna]:** o `query timeout` em um SELECT e o `connection reset by peer` podem indicar um RDS lento ou cancelamentos do lado do cliente. Sem métricas do RDS não dá para separar as duas coisas.

## 5. Hipóteses de causa raiz

| # | Hipótese | A favor | Contra ou lacuna | Confiança |
|---|---|---|---|---|
| H1 | **Timeout de 2s + retries** cancelam queries lentas sob pico, e os retries amplificam a ocupação do pool | Log mostra `timeout after 2000ms`; degradação começa só no pico | Não se sabe se há retry nem qual era a latência das queries na v2.47 | Média |
| H2 | **Nova lib de pool / psycopg 3.2.0** não devolve conexões (vazamento ou `idle in transaction`) ou mudou o tamanho efetivo do pool | Pool esgotado com CPU baixa; intervalo longo compatível com acúmulo | Tamanho do pool na v2.47 desconhecido; falta o `pg_stat_activity` | Média |
| H3 | **Endpoint batch** segura conexões por mais tempo e monopoliza o pool | Batch aparece falhando no log | Participação do batch no tráfego é desconhecida | Média-baixa |
| H4 | **Capacidade orgânica do RDS**, sem relação com o deploy | Tráfego 2,2× maior | Sem métricas do RDS; não se sabe se a v2.47 já aguentou 2.650 req/s | Baixa-média |

## 6. Dados faltantes e verificações rápidas

1. **Bloqueadores do rollback:** a v2.48.0 tem migração de schema? Algum cliente já usa `/v2/transactions/batch`? Isso decide se A é viável.
2. **RDS (CloudWatch/Performance Insights):** CPU, sessões ativas, top queries e locks. Se o RDS estiver saturado, H4 ganha peso. Se estiver ocioso, H1/H2 ganham.
3. **`pg_stat_activity` agrupado por `state`:** muitas conexões `idle` ou `idle in transaction` sustentam H2.
4. **Diff de configuração v2.47 × v2.48:** pool max e política de retry. Testa H1 e H2.
5. **Histórico:** a v2.47 já atendeu cerca de 2.650 req/s? Qual a participação do batch nas requisições e nas conexões? Testa H3 e H4.

## 7. Comparação das opções

| Critério | A: rollback | B: scaling |
|---|---|---|
| Resolve | H1, H2 e H3 de uma vez (reverte as 4 mudanças) | Só H4, e só se o RDS também subir |
| Não resolve | H4 (capacidade real) | Vazamento ou retries (H1/H2): apenas adia o esgotamento |
| Riscos | Quebra clientes do batch; risco de incompatibilidade se houver migração | Mais conexões num banco saturado piora a contenção; pool > limite causa recusa de conexão |
| Reinício / failover | Rolling restart dos pods: as conexões caem, mas sem failover | Pool: restart dos pods. `max_connections` costuma ser parâmetro estático no RDS (exige reboot). Trocar a classe da instância exige reboot e, se Multi-AZ, failover |
| Reversibilidade | Alta: re-sync da v2.48.0 | Média: voltar exige outro reboot |
| Tempo (estimativa) | ~5–10 min | ~15–30 min, com indisponibilidade breve do banco |

## 8. Recomendação e critério de decisão

- **Fazer A se** não houver migração nem cliente dependente do batch (checagem 1) **e** o RDS não estiver saturado ou houver sinal de conexões presas (checagens 2 e 3).
- **Se as checagens forem inconclusivas, ainda assim A**: é mais rápida, reversível e cobre três das quatro hipóteses.
- **Preferir B (escalar a instância RDS, não só o pool) se** o RDS estiver saturado com queries legítimas **e** a v2.47 nunca tiver atendido essa carga.
- **Se o rollback estiver vetado:** avaliar desligar só o endpoint batch, se houver como fazer isso.
- **Critério para reverter a decisão:** 10–15 min após o rollback (estimativa), conferir se o erro volta para menos de 1% e o p99 para menos de 1 s (patamar de 13:30–14:00). Se não voltar e o RDS seguir saturado, seguir para B (instância maior) e reduzir carga.
- **Depois de estabilizar:** monitorar a drenagem da fila (lag caindo).

## 9. Próximos passos pós-incidente

1. Confirmar a causa raiz com os dados das verificações da seção 6 e publicar o postmortem final.
2. Tornar a fórmula pods × pool ≤ `max_connections` (com folga) uma regra no HPA e no deploy, com alerta.
3. Fazer teste de carga em nível de pico antes de releases que mexam no cliente de banco, no timeout ou no driver.
4. Separar o deploy de mudanças de infraestrutura (lib de pool, driver, timeout) do deploy de features.
5. Criar feature flag por endpoint e métricas de pool (ativas, em espera, tempo de checkout) no Beacon.
