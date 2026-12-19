# Desafio de Engenharia de Prompt - Hill Valley Tech

Entrega do desafio de Prompt Engineering da pós em AIOps: 8 cenários, cada um com prompt, modelo, output e justificativa.

## Organização do repositório

Cada questão tem uma pasta `qNN/` com:

- `prompt.md`: o texto exato do prompt, sem comentários.
- `output.md`: a resposta real do modelo.
- `justificativa.md`: modelo usado e motivo, componentes do framework no prompt, o que não funcionou e o que faria diferente.

Decisão: manter o prompt em arquivo próprio, separado do output, permite versionar o prompt como artefato (histórico no git) e reexecutá-lo com o script `run-question.sh`, que roda o prompt no Claude Code, grava o output e faz o commit. Tentativas ruins foram mantidas (ex.: `q05/output-tentativa-1-prompt-truncado.md`).

## Resumo

| Q   | Cenário                              | Framework           | Modelo                          |
| --- | ------------------------------------ | ------------------- | ------------------------------- |
| 01  | Dockerfile do Lift                   | R-T-F               | Claude Sonnet 5.5 (Claude Code) |
| 02  | Script de backup do Ledger           | R-T-F               | Claude Sonnet 5.5 (Claude Code) |
| 03  | Relatório de redução de custos cloud | T-A-G               | Gemini Hélio                    |
| 04  | Query SQL do relatório mensal        | T-A-G               | Claude Sonnet 5.5 (Claude Code) |
| 05  | Modernização do deployment legado    | B-A-B               | Claude Sonnet 5.5 (Claude Code) |
| 06  | Módulo Terraform S3                  | C-A-R-E             | Claude Sonnet 5.5 (Claude Code) |
| 07  | Runbook de alerta recorrente         | R-I-S-E             | Gemini Hélio                    |
| 08  | Postmortem técnico de incidente      | R-I-S-E (escolhido) | Claude Opus 5.5 (Claude Code)   |

Providers utilizados: Anthropic e Google.

## Validações feitas

Q2: shellcheck sem avisos. Q5: kubeconform sem erros. Q6: terraform fmt e validate no módulo e no exemplo.
