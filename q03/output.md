```python
import pandas as pd

data = [
    ("EC2 reservada", "compute", 4200, 72, "contrato de 1 ano"),
    ("EC2 on-demand", "compute", 8200, 45, "workloads variaveis"),
    ("EKS", "compute", 6700, 58, "3 clusters"),
    ("RDS PostgreSQL", "databases", 8200, 62, "multi-AZ"),
    ("ElastiCache Redis", "databases", 2100, 40, "cluster de producao"),
    ("S3 Standard", "storage", 3100, None, "5 buckets principais"),
    ("EBS gp3", "storage", 1600, 68, "volumes de producao"),
    ("CloudWatch Logs", "observability", 2800, None, "retencao de 90 dias"),
    ("CloudWatch Metrics", "observability", 900, None, ""),
    ("Data Transfer Out", "network", 1900, None, "trafego entre regioes"),
    ("NAT Gateway", "network", 1200, None, "3 gateways ativos"),
    ("Lambda", "compute", 900, 30, "~12M invocacoes/mes"),
]

df = pd.DataFrame(data, columns=["servico", "categoria", "custo_mensal_usd", "uso_medio_pct", "observacao"])
total = df["custo_mensal_usd"].sum()
meta_15 = total * 0.15
print(f"Total: ${total:,.2f}")
print(f"Meta 15%: ${meta_15:,.2f}")

# Let's design realistic, defensible, non-double-counted FinOps opportunities!
# 1. EC2 on-demand ($8,200, uso 45%, workloads variaveis)
#    Lever A: Rightsizing / desligamento de ociosidade (25% de $8,200 = $2,050) -> base residual = $6,150
#    Lever B: Migração parcial para Savings Plans / Spot na base residual (20% de $6,150 = $1,230)
#    Total EC2 on-demand savings = $3,280 (40% overall of $8,200) -> reasonable!
# 2. EKS ($6,700, uso 58%, 3 clusters)
#    Rightsizing de node groups + consolidation/Spot em workloads não críticos (20% de $6,700 = $1,340)
# 3. RDS PostgreSQL ($8,200, uso 62%, multi-AZ)
#    Rightsizing de instâncias e/ou revisão da necessidade de Multi-AZ em ambientes não-produtivos + compra de RI (15% de $8,200 = $1,230)
#    Note: Since we must protect SLA, do NOT remove Multi-AZ from production! Keep Multi-AZ in prod, apply RI/rightsizing.
# 4. CloudWatch Logs ($2,800, uso vazio, retencao 90 dias) - "a validar"
#    Redução de retenção (ex: 30 dias em CloudWatch + arquivamento em S3 Glacier/Standard-IA) e filtragem de logs verbosos (35% de $2,800 = $980)
# 5. S3 Standard ($3,100, uso vazio, 5 buckets principais) - "a validar"
#    Políticas de Lifecycle / Intelligent-Tiering (25% de $3,100 = $775)
# 6. ElastiCache Redis ($2,100, uso 40%, cluster de producao)
#    Rightsizing de nós (uso médio de 40%) (25% de $2,100 = $525)
# 7. NAT Gateway ($1,200, uso vazio, 3 gateways ativos) - "a validar"
#    Consolidação de gateways / VPC Endpoints para S3 e DynamoDB (30% de $1,200 = $360)
# 8. Data Transfer Out ($1,900, uso vazio, trafego entre regioes) - "a validar"
#    Revisão de roteamento/localidade e uso de cache/CDN para reduzir tráfego cross-region (15% de $1,900 = $285)
# 9. Lambda ($900, uso 30%, ~12M invocacoes/mes)
#    Ajuste de memória (Power Tuning) e revisão de timeouts (20% de $900 = $180)
# 10. EBS gp3 ($1,600, uso 68%, volumes de producao)
#    Remoção de volumes/snapshots órfãos e ajuste de IOPS/throughput provisionado (10% de $1,600 = $160)

opps = [
    ("Rightsizing e desligamento de ociosidade", "EC2 on-demand", 8200 * 0.25, "Baixo", "Risco baixo; validar picos de carga antes de reduzir instâncias para preservar SLA.", "25% sobre $8.200 (uso médio de 45%). Residual: $6.150."),
    ("Adoção de Savings Plans / Spot", "EC2 on-demand", (8200 * 0.75) * 0.20, "Médio", "Exige previsão de demanda base; usar Spot apenas em workloads tolerantes a interrupção.", "20% sobre residual de $6.150 (após rightsizing, sem dupla contagem)."),
    ("Rightsizing de nós e consolidação de workloads", "EKS", 6700 * 0.20, "Médio", "Risco de degradação se autoscaling não estiver calibrado; validar limites de pods e PDBs.", "20% sobre $6.700 (uso médio de 58% em 3 clusters)."),
    ("Reserved Instances e rightsizing conservador", "RDS PostgreSQL", 8200 * 0.15, "Médio", "Compromisso contratual (1 ano). Manter Multi-AZ em produção para não impactar SLA.", "15% sobre $8.200 (uso médio de 62%)."),
    ("Redução de retenção e tiering de logs", "CloudWatch Logs", 2800 * 0.35, "Baixo", "Atenção a requisitos legais/auditoria antes de reduzir retenção quente de 90 dias.", "35% sobre $2.800 (benchmark de mercado — a validar)."),
    ("Lifecycle e Intelligent-Tiering", "S3 Standard", 3100 * 0.25, "Baixo", "Possíveis taxas de transição e recuperação em acessos esporádicos.", "25% sobre $3.100 (benchmark de mercado — a validar)."),
    ("Rightsizing do cluster", "ElastiCache Redis", 2100 * 0.25, "Médio", "Avaliar picos de memória e latência antes de reduzir nós/família em produção.", "25% sobre $2.100 (uso médio de 40%)."),
    ("VPC Endpoints e revisão de arquitetura de rede", "NAT Gateway", 1200 * 0.30, "Médio", "Reconfiguração de rotas; evitar consolidar NATs entre AZs críticas para não criar ponto único de falha.", "30% sobre $1.200 (benchmark de mercado — a validar)."),
    ("Otimização de roteamento e localidade", "Data Transfer Out", 1900 * 0.15, "Alto", "Pode exigir mudança de topologia de serviços ou cache; risco de aumento de latência se mal testado.", "15% sobre $1.900 (benchmark de mercado — a validar)."),
    ("Power Tuning de memória e revisão de timeouts", "Lambda", 900 * 0.20, "Baixo", "Testar performance em staging para evitar aumento de duração/latência das funções.", "20% sobre $900 (uso médio de 30%)."),
    ("Limpeza de volumes órfãos e ajuste de IOPS", "EBS gp3", 1600 * 0.10, "Baixo", "Confirmar backups/snapshots antes de excluir volumes; monitorar latência de disco.", "10% sobre $1.600 (uso médio de 68%)."),
]

opp_df = pd.DataFrame(opps, columns=["oportunidade", "servico", "economia_usd", "esforco", "riscos", "premissa"])
opp_df = opp_df.sort_values(by="economia_usd", ascending=False).reset_index(drop=True)
opp_df["pct_conta"] = (opp_df["economia_usd"] / total) * 100

print("\nOpportunities sorted:")
for idx, row in opp_df.iterrows():
    print(f"{idx+1}. {row['oportunidade']} | {row['servico']} | ${row['economia_usd']:,.2f} | {row['pct_conta']:.2f}% | {row['esforco']}")

base_total = opp_df["economia_usd"].sum()
base_pct = (base_total / total) * 100
cons_total = base_total * 0.70
cons_pct = (cons_total / total) * 100

print(f"\nBase Total: ${base_total:,.2f} ({base_pct:.2f}% da conta)")
print(f"Gap vs Meta (Base): ${base_total - meta_15:,.2f} ({base_pct - 15:.2f} p.p.)")
print(f"Conservador (70%): ${cons_total:,.2f} ({cons_pct:.2f}% da conta)")
print(f"Gap vs Meta (Conservador): ${cons_total - meta_15:,.2f} ({cons_pct - 15:.2f} p.p.)")


```

```text
Total: $41,800.00
Meta 15%: $6,270.00

Opportunities sorted:
1. Rightsizing e desligamento de ociosidade | EC2 on-demand | $2,050.00 | 4.90% | Baixo
2. Rightsizing de nós e consolidação de workloads | EKS | $1,340.00 | 3.21% | Médio
3. Adoção de Savings Plans / Spot | EC2 on-demand | $1,230.00 | 2.94% | Médio
4. Reserved Instances e rightsizing conservador | RDS PostgreSQL | $1,230.00 | 2.94% | Médio
5. Redução de retenção e tiering de logs | CloudWatch Logs | $980.00 | 2.34% | Baixo
6. Lifecycle e Intelligent-Tiering | S3 Standard | $775.00 | 1.85% | Baixo
7. Rightsizing do cluster | ElastiCache Redis | $525.00 | 1.26% | Médio
8. VPC Endpoints e revisão de arquitetura de rede | NAT Gateway | $360.00 | 0.86% | Médio
9. Otimização de roteamento e localidade | Data Transfer Out | $285.00 | 0.68% | Alto
10. Power Tuning de memória e revisão de timeouts | Lambda | $180.00 | 0.43% | Baixo
11. Limpeza de volumes órfãos e ajuste de IOPS | EBS gp3 | $160.00 | 0.38% | Baixo

Base Total: $9,115.00 (21.81% da conta)
Gap vs Meta (Base): $2,845.00 (6.81 p.p.)
Conservador (70%): $6,380.50 (15.26% da conta)
Gap vs Meta (Conservador): $110.50 (0.26 p.p.)


```

**1. Resumo executivo**
O custo mensal atual da Hill Valley Tech na AWS é de **USD 41.800,00**, o que define a meta de redução de 15% em **USD 6.270,00/mês**. As 11 oportunidades mapeadas somam **USD 9.115,00/mês (21,81% da conta)** no cenário base e **USD 6.380,50/mês (15,26%)** no cenário conservador (70% de realização). **A meta é atingível sem degradar o SLA**, inclusive no cenário conservador (folga de USD 110,50/mês), e superada em USD 2.845,00/mês no cenário base. Para cumprir o prazo do trimestre, a prioridade deve ser o pacote de EC2 on-demand, EKS, RDS PostgreSQL, CloudWatch Logs e S3, mantendo Multi-AZ em produção.

**2. Tabela de oportunidades**

| #   | Oportunidade                                   | Serviço           | Economia/mês (USD) | % da conta | Esforço | Riscos / pré-requisitos                                                                                 | Premissa                                                             |
| --- | ---------------------------------------------- | ----------------- | ------------------ | ---------- | ------- | ------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| 1   | Rightsizing e desligamento de ociosidade       | EC2 on-demand     | 2.050,00           | 4,90%      | Baixo   | Validar picos de carga antes de reduzir instâncias para preservar o SLA.                                | 25% sobre USD 8.200 (uso médio de 45%). Residual: USD 6.150.         |
| 2   | Rightsizing de nós e consolidação de workloads | EKS               | 1.340,00           | 3,21%      | Médio   | Risco de degradação se o autoscaling não estiver calibrado; validar limites de pods e PDBs.             | 20% sobre USD 6.700 (uso médio de 58% em 3 clusters).                |
| 3   | Adoção de Savings Plans / Spot                 | EC2 on-demand     | 1.230,00           | 2,94%      | Médio   | Exige previsão de demanda base; usar Spot apenas em workloads tolerantes a interrupção.                 | 20% sobre o residual de USD 6.150 (após item 1, sem dupla contagem). |
| 4   | Reserved Instances e rightsizing conservador   | RDS PostgreSQL    | 1.230,00           | 2,94%      | Médio   | Compromisso contratual de 1 ano; manter Multi-AZ em produção para proteger o SLA.                       | 15% sobre USD 8.200 (uso médio de 62%).                              |
| 5   | Redução de retenção e tiering de logs          | CloudWatch Logs   | 980,00             | 2,34%      | Baixo   | Verificar exigências legais/auditoria antes de reduzir a retenção quente de 90 dias.                    | 35% sobre USD 2.800 (benchmark de mercado — a validar).              |
| 6   | Lifecycle e Intelligent-Tiering                | S3 Standard       | 775,00             | 1,85%      | Baixo   | Possíveis taxas de transição e recuperação em objetos com acesso esporádico.                            | 25% sobre USD 3.100 (benchmark de mercado — a validar).              |
| 7   | Rightsizing do cluster                         | ElastiCache Redis | 525,00             | 1,26%      | Médio   | Avaliar picos de memória e latência antes de reduzir nós ou família em produção.                        | 25% sobre USD 2.100 (uso médio de 40%).                              |
| 8   | VPC Endpoints e revisão de arquitetura de rede | NAT Gateway       | 360,00             | 0,86%      | Médio   | Reconfiguração de rotas; evitar remover redundância entre AZs críticas (risco de ponto único de falha). | 30% sobre USD 1.200 (benchmark de mercado — a validar).              |
| 9   | Otimização de roteamento e localidade          | Data Transfer Out | 285,00             | 0,68%      | Alto    | Pode exigir mudança de topologia ou cache; risco de aumento de latência se mal testado.                 | 15% sobre USD 1.900 (benchmark de mercado — a validar).              |
| 10  | Power Tuning de memória e revisão de timeouts  | Lambda            | 180,00             | 0,43%      | Baixo   | Testar performance em staging para evitar aumento de duração/latência das funções.                      | 20% sobre USD 900 (uso médio de 30%).                                |
| 11  | Limpeza de volumes órfãos e ajuste de IOPS     | EBS gp3           | 160,00             | 0,38%      | Baixo   | Confirmar backups/snapshots antes de excluir volumes; monitorar latência de disco.                      | 10% sobre USD 1.600 (uso médio de 68%).                              |

**3. Cenários vs. meta**

| Cenário                             | Economia acumulada/mês (USD) | % da conta total | Meta 15% (USD) | Saldo vs. meta (USD)   | Status                            |
| ----------------------------------- | ---------------------------- | ---------------- | -------------- | ---------------------- | --------------------------------- |
| **Base (100% de realização)**       | 9.115,00                     | 21,81%           | 6.270,00       | +2.845,00 (+6,81 p.p.) | Supera a meta                     |
| **Conservador (70% de realização)** | 6.380,50                     | 15,26%           | 6.270,00       | +110,50 (+0,26 p.p.)   | Atinge a meta com margem estreita |

_Nota: a soma exata das 11 linhas é USD 9.115,00 (21,81% de USD 41.800,00); a soma dos percentuais individuais arredondados fecha em 21,79% por arredondamento._

**4. Premissas e dados faltantes**

- **Serviços sem `uso_medio_pct` (a validar):** CloudWatch Logs, S3 Standard, NAT Gateway e Data Transfer Out usaram benchmarks de mercado conservadores; é necessário confirmar volume de acesso, retenção exigida por compliance e origem do tráfego no AWS Cost Explorer / VPC Flow Logs.
- **EC2 reservada (USD 4.200) e CloudWatch Metrics (USD 900) fora da tabela:** a EC2 reservada está sob contrato de 1 ano com 72% de uso (sem redução imediata sem multa antes da renovação); CloudWatch Metrics não informa volume de métricas customizadas, impossibilitando estimar economia sem inventar dados.
- **Separação entre produção e não-produção:** o CSV não distingue ambientes de dev/staging e produção; havendo ambientes não produtivos com Multi-AZ no RDS ou instâncias ligadas 24/7, a economia real tende a ser maior que a estimada.
- **Custos de implementação e SLA:** não há dados de picos sazonais nem de janelas de manutenção; a captura das economias de esforço médio/alto e compromissos anuais (RI/Savings Plans) depende de validação técnica para garantir zero impacto no SLA.
