# Q05 - Modernizar deployment legado

## Modelo

Claude Sonnet 5.5 (Anthropic), executado via Claude Code (`claude -p`).
Escolhido por ser consistente em YAML de Kubernetes e por seguir restrições explícitas (selector imutável, sem inventar endpoint, sem repetir segredos).

## Justificativa (framework B-A-B)

- **Before:** o prompt traz o manifest original e os problemas conhecidos, e pede que o modelo descubra os demais. Ele identificou itens além dos citados: sem estratégia de rollout, sem PDB, token da ServiceAccount montado sem necessidade, service links, ausência de labels padrão.
- **After:** a lista de requisitos (alta disponibilidade, imagem versionada, secrets externos, requests/limits, 3 probes, securityContext endurecido) virou o conjunto Deployment + PDB + HPA. Ele usou `secretKeyRef`, `emptyDir` em `/tmp` por causa do filesystem somente leitura e `maxUnavailable: 0`. O `kubeconform -strict` validou os 3 recursos.
- **Bridge:** os passos (diagnosticar, mapear, produzir, comparar) e as restrições conduziram a transformação: selector `app: chronos-api` preservado, placeholders `<REGISTRY>`/`<TAG>`, probes `tcpSocket` sem inventar `/health`, nenhuma senha repetida no output e ponto de atenção sobre rotação das credenciais.

## O que não funcionou

- **Tentativa 1 (arquivo `output-tentativa-1-prompt-truncado.md`):** o `prompt.md` foi colado cortado no meio do item de formato. O modelo avisou que o enunciado terminou no meio de uma frase e, sem as instruções finais, entregou tabelas diferentes das pedidas e 8 pontos de atenção em vez de 4. A causa foi uma falha minha de cópia, e o diagnóstico veio do próprio modelo.
- **Tentativa 2 (final):** formato correto, mas o passo de migração do `replicas` está errado: `kubectl scale` antes do apply não impede que o campo removido volte ao padrão de 1 réplica. O correto é `kubectl apply edit-last-applied`, que a tentativa 1 trouxe corretamente. Há também uma inconsistência na tabela (mínimo de 3 réplicas versus "2 a 10") e a alta disponibilidade passou a depender do HPA e do metrics-server sem aviso.

## O que faria diferente

- Conferir o final de cada `prompt.md` antes de rodar (`tail`), para não repetir o truncamento.
- Pedir que todo comando `kubectl` citado venha com a explicação do que acontece com a anotação `last-applied`, e revisar esses comandos manualmente.
- Pedir explicitamente um ponto de atenção sobre a dependência do HPA e do metrics-server.
- Informar a versão alvo do Kubernetes, para o modelo decidir sobre `preStop.sleep` e `matchLabelKeys` em vez de apenas comentar.
