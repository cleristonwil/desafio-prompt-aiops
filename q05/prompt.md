# BEFORE

Você é um engenheiro de plataforma sênior, especialista em Kubernetes em produção. Este é o estado atual do Deployment do Chronos (API gateway da Hill Valley Tech), escrito há três anos e nunca revisado:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: chronos-api
  namespace: production
spec:
  replicas: 1
  selector:
    matchLabels:
      app: chronos-api
  template:
    metadata:
      labels:
        app: chronos-api
    spec:
      containers:
        - name: api
          image: chronos-api:latest
          ports:
            - containerPort: 8080
          env:
            - name: DB_PASSWORD
              value: "P@ssw0rd2023!"
            - name: JWT_SECRET
              value: "hvt-jwt-prod-secret"
```

Problemas conhecidos: réplica única (ponto único de falha), imagem `latest` (deploy não reproduzível), segredos em texto puro no manifest, sem requests/limits, sem probes, sem `securityContext`. Há outros problemas além desses, e você deve identificá-los.

# AFTER

O estado desejado é um conjunto de manifests pronto para produção que atenda a:

- Alta disponibilidade: ao menos 2 réplicas, distribuídas entre nós e zonas, rolling update sem indisponibilidade e proteção contra remoção simultânea de pods (PodDisruptionBudget).
- Imagem versionada, nunca `latest`.
- Secrets fora do manifest: as duas variáveis (`DB_PASSWORD` e `JWT_SECRET`) vêm de um Secret referenciado, e nenhum valor real aparece no output.
- Resource requests e limits.
- Liveness, readiness e startup probes.
- `securityContext` endurecido: não-root, sem escalada de privilégio, capabilities removidas, root filesystem somente leitura, seccomp RuntimeDefault.
- As demais práticas de produção que são padrão de mercado, que você deve aplicar e listar.

# BRIDGE

Faça a transformação seguindo estes passos:

1. Diagnostique o manifest e liste todos os problemas, incluindo os que não foram citados.
2. Para cada problema, defina a correção correspondente.
3. Produza os manifests (Deployment, PodDisruptionBudget e HorizontalPodAutoscaler), tratando corretamente a interação entre o HPA e `spec.replicas`.
4. Compare o antes e o depois.

Restrições:

- `spec.selector.matchLabels` é imutável em Deployments existentes: mantenha `app: chronos-api` no selector. Labels novas só nos metadados do template.
- Não invente dados: use placeholders `<REGISTRY>` e `<TAG>` na imagem, e nomes de Secret e de chaves explícitos.
- O caminho do endpoint de saúde não foi informado. Não invente `/health`: use `tcpSocket` na porta 8080 e registre isso como ponto de atenção.
- Valores de CPU e memória são ponto de partida e devem ser sinalizados como "a calibrar com métricas reais".
- Não repita as senhas do manifest original em nenhuma parte da resposta.

Formato, exatamente nesta ordem, sem introdução nem conclusão:

1. Um único bloco de código `yaml` com os manifests (separados por `---`) e comentários curtos nas decisões relevantes.
2. Uma tabela "Antes | Depois | Por quê".
3. Uma seção "Pontos de atenção" com no máximo 4 itens, com um único assunto cada. Um deles deve tratar das credenciais que estavam expostas no manifest original.
