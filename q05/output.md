```yaml
# Pré-requisito: o Secret "chronos-api-secrets" (chaves DB_PASSWORD e JWT_SECRET)
# deve existir no namespace production antes do apply. Crie-o fora do Git
# (ex.: External Secrets, Sealed Secrets ou kubectl create secret).
apiVersion: apps/v1
kind: Deployment
metadata:
  name: chronos-api
  namespace: production
  labels:
    app: chronos-api
    app.kubernetes.io/name: chronos-api
    app.kubernetes.io/part-of: hill-valley-tech
spec:
  # spec.replicas foi removido de propósito: quem controla a escala é o HPA.
  # Se mantivesse o campo, cada "apply" sobrescreveria o valor definido pelo HPA.
  # Migração: antes do primeiro apply, rode
  #   kubectl -n production scale deploy/chronos-api --replicas=3
  # Isso evita que a remoção do campo derrube o Deployment para 1 réplica.
  revisionHistoryLimit: 5
  minReadySeconds: 10
  progressDeadlineSeconds: 300
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0        # nunca reduz a capacidade durante o rollout
  selector:
    matchLabels:
      app: chronos-api         # imutável: não alterar
  template:
    metadata:
      labels:
        app: chronos-api       # mesma label do selector
        app.kubernetes.io/name: chronos-api
        app.kubernetes.io/part-of: hill-valley-tech
    spec:
      automountServiceAccountToken: false   # a API não precisa falar com o kube-apiserver
      enableServiceLinks: false
      terminationGracePeriodSeconds: 45
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001       # UID não-root; validar se a imagem funciona com ele
        runAsGroup: 10001
        fsGroup: 10001
        seccompProfile:
          type: RuntimeDefault
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: DoNotSchedule      # zonas: restrição rígida
          labelSelector:
            matchLabels:
              app: chronos-api
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: ScheduleAnyway     # nós: preferência, para não travar o scale-up
          labelSelector:
            matchLabels:
              app: chronos-api
      containers:
        - name: api
          image: <REGISTRY>/chronos-api:<TAG>   # tag imutável e versionada; ideal fixar por digest
          imagePullPolicy: IfNotPresent
          ports:
            - name: http
              containerPort: 8080
          env:
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: chronos-api-secrets
                  key: DB_PASSWORD
            - name: JWT_SECRET
              valueFrom:
                secretKeyRef:
                  name: chronos-api-secrets
                  key: JWT_SECRET
          # Valores iniciais: A CALIBRAR com métricas reais (p95/p99 de uso).
          resources:
            requests:
              cpu: 250m
              memory: 256Mi
            limits:
              cpu: "1"
              memory: 512Mi
          # Caminho do endpoint de saúde não informado: tcpSocket na 8080.
          # Trocar por httpGet quando o endpoint for confirmado.
          startupProbe:
            tcpSocket:
              port: http
            periodSeconds: 2
            failureThreshold: 30     # até 60 s para iniciar
          readinessProbe:
            tcpSocket:
              port: http
            periodSeconds: 5
            timeoutSeconds: 2
            failureThreshold: 3
          livenessProbe:
            tcpSocket:
              port: http
            periodSeconds: 10
            timeoutSeconds: 2
            failureThreshold: 3
          lifecycle:
            preStop:
              sleep:
                seconds: 10          # deixa o endpoint sair do Service antes do SIGTERM (requer K8s >= 1.30)
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          volumeMounts:
            - name: tmp
              mountPath: /tmp        # área gravável, já que o root FS é somente leitura
      volumes:
        - name: tmp
          emptyDir:
            sizeLimit: 64Mi
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: chronos-api
  namespace: production
spec:
  maxUnavailable: 1                  # drain de nós remove um pod por vez
  unhealthyPodEvictionPolicy: AlwaysAllow   # pods não-Ready não travam o drain
  selector:
    matchLabels:
      app: chronos-api
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: chronos-api
  namespace: production
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: chronos-api
  minReplicas: 3                     # 3 permite cobrir 3 zonas e tolerar a perda de uma
  maxReplicas: 10                    # a calibrar
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70     # relativo ao request de CPU
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 0
      policies:
        - type: Pods
          value: 2
          periodSeconds: 60
    scaleDown:
      stabilizationWindowSeconds: 300   # evita oscilação ao reduzir
      policies:
        - type: Pods
          value: 1
          periodSeconds: 60
```

| Antes | Depois | Por quê |
|---|---|---|
| `replicas: 1` | Mínimo de 3 réplicas, gerenciadas pelo HPA (2 a 10 conforme a carga) | Remove o ponto único de falha e permite uma réplica por zona. |
| `spec.replicas` fixo | Campo removido do Deployment | O HPA é o dono da escala. Com o campo fixo, cada `apply` desfaria o escalonamento. |
| Sem `strategy` explícita | `RollingUpdate` com `maxSurge: 1` e `maxUnavailable: 0`, mais `minReadySeconds` | O rollout não reduz a capacidade e só avança com pods Ready. |
| Sem distribuição | `topologySpreadConstraints` por zona (rígida) e por nó (preferencial) | Uma falha de nó ou de zona não derruba todas as réplicas. |
| Sem PDB | PDB com `maxUnavailable: 1` e `AlwaysAllow` para pods não saudáveis | Impede que drains e upgrades de nós removam pods simultaneamente. |
| `image: chronos-api:latest` | `<REGISTRY>/chronos-api:<TAG>` com `IfNotPresent` | O deploy fica reproduzível e o rollback é determinístico. A origem da imagem passa a ser explícita. |
| Senha e JWT em texto puro no manifest | `secretKeyRef` para o Secret `chronos-api-secrets` (chaves `DB_PASSWORD` e `JWT_SECRET`) | Nenhum valor sensível fica no Git. O Secret passa a ter ciclo de vida e RBAC próprios. |
| Sem requests/limits | Requests e limits de CPU e memória (valores iniciais) | O scheduler tem base para alocar pods. Um vizinho ruidoso não esgota o nó. O HPA por CPU exige requests. |
| Sem probes | Startup, readiness e liveness via `tcpSocket` na 8080 | Tráfego só chega a pods prontos. Pods travados são reiniciados. A startup probe protege a inicialização lenta. |
| Sem `securityContext` | `runAsNonRoot`, `allowPrivilegeEscalation: false`, `drop: ALL`, root FS somente leitura e seccomp `RuntimeDefault` | Reduz a superfície de ataque e o impacto de uma eventual exploração. |
| Sem volume gravável | `emptyDir` em `/tmp` | Compensa o root FS somente leitura. |
| Token da ServiceAccount montado | `automountServiceAccountToken: false` | A API não usa o kube-apiserver, então remove uma credencial desnecessária dentro do pod. |
| Variáveis de service links injetadas | `enableServiceLinks: false` | Evita poluir o ambiente e vazar informação sobre outros Services. |
| Encerramento abrupto | `preStop` com sleep de 10 s e `terminationGracePeriodSeconds: 45` | Dá tempo para o pod sair dos endpoints antes de receber SIGTERM, evitando erros 5xx em deploys. |
| Sem labels recomendadas | `app.kubernetes.io/*` somente no template e nos metadados | Melhora a observabilidade e o inventário. O selector imutável permanece intacto. |
| Sem histórico controlado | `revisionHistoryLimit: 5` e `progressDeadlineSeconds: 300` | Limita a quantidade de ReplicaSets antigos e sinaliza rollouts travados. |

## Pontos de atenção

1. **Credenciais expostas:** os valores que estavam no manifest original devem ser considerados comprometidos. Rotacione a senha do banco e o segredo do JWT antes de qualquer outra ação. A rotação do JWT invalida os tokens emitidos. Depois, crie o Secret por um canal fora do Git e remova os valores do histórico do repositório (por exemplo, com `git filter-repo`).
2. **Endpoint de saúde:** as probes usam `tcpSocket` porque o caminho não foi informado. Isso só confirma que a porta aceita conexões, e não que a aplicação e suas dependências estão saudáveis. Em especial, a liveness TCP não detecta deadlocks. Troque por `httpGet` assim que o endpoint for confirmado.
3. **Calibração de recursos:** CPU, memória, o alvo de 70% do HPA e o máximo de 10 réplicas são pontos de partida. Calibre-os com métricas reais, como p95/p99 de uso e throttling. Um limite de memória baixo causa OOMKill, e um alto desperdiça capacidade.
4. **Compatibilidade com o hardening:** valide em homologação se a imagem roda com UID 10001, root FS somente leitura e todas as capabilities removidas. Se a aplicação gravar em outros caminhos além de `/tmp`, adicione `emptyDir` para eles. Ajuste o UID conforme o usuário real da imagem.
