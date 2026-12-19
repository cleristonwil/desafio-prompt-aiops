# Q06 - Módulo Terraform S3 no padrão interno

## Modelo

Claude Sonnet 5.5 (Anthropic), executado via Claude Code (`claude -p`).
Escolhido por gerar HCL consistente e por seguir restrições explícitas (recursos separados do provider 5+, sem argumentos inexistentes, formato de saída em vários arquivos).

## Justificativa (framework C-A-R-E)

- **Context:** o padrão de Strickland (tags, prefixo `hvt-`, requisitos do S3, variáveis com `description` e `type`), o fato de o módulo ser consumido por todos os times e a menção ao módulo de VPC de referência. O modelo transformou cada requisito em código e numa linha da tabela de conformidade.
- **Action:** o papel (engenheiro de plataforma sênior) e os 7 passos geraram a estrutura de 5 arquivos, recursos separados para versioning, criptografia, block public access e logging, validações de `environment` e do nome base, outputs documentados e o exemplo. As restrições evitaram recursos extras e o argumento `tags` nos recursos auxiliares.
- **Result:** o formato (árvore, `# arquivo:` em cada bloco, tabela de conformidade, até 4 premissas) permitiu extrair os arquivos por script e validar. `terraform fmt -check` passou e `terraform validate` passou no módulo e no exemplo, com provider aws 6.75.0.
- **Example:** o trecho de VPC foi imitado: descrições em português, `type` sempre declarado, recurso principal `this`, `locals.common_tags`, `merge` com `Name` e prefixo `hvt-`.

## O que não ficou bom

- As tags adicionais vêm depois das obrigatórias no `merge`, então um consumidor pode sobrescrever `Owner`, `CostCenter` ou `Environment`, contornando o padrão.
- O `validate` foi feito só com o provider 6.75.0. O mínimo declarado (5.0) não foi testado.
- O próprio modelo avisou que não executou `fmt` nem `validate`, então a validação teve que ser feita fora do prompt.
- Não houve análise de segurança com `checkov` ou `tfsec`.

## O que faria diferente

- Acrescentar ao prompt: "as tags obrigatórias não podem ser sobrescritas por tags adicionais".
- Pedir também um README curto do módulo e a validação com a versão mínima do provider.
- Rodar `checkov`/`tfsec` sobre o módulo antes de publicá-lo para os times.
