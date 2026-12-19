# Q01 - Dockerfile para o Lift

## Modelo

Claude Sonnet 5.5 (Anthropic), executado via Claude Code (`claude -p`).
Escolhido por ser forte em código de infraestrutura e por seguir bem restrições explícitas e formato de saída estruturado.

## Justificativa (framework R-T-F)

- **Role:** "engenheiro DevOps/SRE sênior em hardening de imagens para Kubernetes" levou o modelo a usar multi-stage, usuário não-root com UID numérico e a sugerir `securityContext` e `emptyDir` para o `/tmp` do gunicorn, sem eu pedir cada item.
- **Task:** o contexto completo (porta, dependências, comando do gunicorn, variáveis) e as restrições negativas (sem segredos na imagem, sem tests/, sem endpoints inventados) fizeram o modelo evitar `ENV`/`ARG` para segredos e não criar `HEALTHCHECK` com `/health`.
- **Format:** a ordem fixa (Dockerfile, .dockerignore, 8 práticas, até 3 premissas, sem introdução) foi seguida à risca e deixou o output pronto para revisar.

## O que faria diferente

- O item 3 das premissas ficou denso, juntando três assuntos (securityContext, /tmp e probes). Pediria "cada item com um único assunto".
- O modelo afirmou que Flask, requests e gunicorn têm CVEs, mas não citou fonte. Pediria para não afirmar CVEs sem referência e validaria com `pip-audit`.
- Fixaria no prompt a versão do Python e pediria a base por digest.
