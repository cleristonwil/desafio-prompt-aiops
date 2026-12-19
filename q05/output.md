```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: chronos-api
  namespace: production
  labels:
    app.kubernetes.io/name: chronos-api
    app.kubernetes.io/part-of: chronos
# A API não fala com o Kubernetes API server: sem token montado.
automountServiceAccountToken: false
---
# O Secret `chronos-api-secrets` (chaves DB_PASSWORD e JWT_SECRET) NÃO está neste
# arquivo. Crie-o fora do Git (External Secrets, Sealed Secrets, Vault CSI etc.)
# ANTES do deploy; sem ele os pods ficam em CreateContainerConfigError.
apiVersion: apps/v1
kind: Deployment
metadata:
  name: chronos-api
  namespace: production
  labels:
    app: chronos-api
    app.kubernetes.io/name: chronos-api
    app.kubernetes.io/component: api-gateway
    app.kubernetes.io/part-of: chronos
spec:
  # `replicas` OMITIDO de propósito: quem controla o número de réplicas é o HPA.
  # Se o manifest fixar replicas, cada `apply` desfaz o escalonamento do HPA.
  # MIGRAÇÃO: antes do primeiro apply, rode
  #   kubectl -n production apply edit-last-applied deployment/chronos-api
  # e remova a linha `replicas`. Sem isso, o apply reseta o Deployment para 1 réplica.
  revisionHistoryLimit: 5
  progressDeadlineSeconds: 600
  minReadySeconds: 10
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0   # nunca reduz capacidade durante o rollout
      maxSurge: 1
  selector:
    matchLabels:
      app: chronos-api    # IMUTÁVEL: não alterar
  template:
    metadata:
      labels:
        app: chronos-api  # precisa continuar casando com o selector
        app.kubernetes.io/name: chronos-api
        app.kubernetes.io/component: api-gateway
        app.kubernetes.io/part-of: chronos
    spec:
      serviceAccountName: chronos-api
      automountServiceAccountToken: false
      enableServiceLinks: false
      terminationGracePeriodSeconds: 30
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001    # a imagem deve funcionar com este UID
        runAsGroup: 10001
        fsGroup: 10001
        seccompProfile:
          type: RuntimeDefault
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: DoNotSchedule
          labelSelector:
            matchLabels:
              app: chronos-api
          matchLabelKeys:   # evita contar pods da revisão antiga no rollout (K8s >= 1.27)
            - pod-template-hash
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: DoNotSchedule
          labelSelector:
            matchLabels:
              app: chronos-api
          matchLabelKeys:
            - pod-template-hash
      containers:
        - name: api
          image: <REGISTRY>/chronos-api:<TAG>   # tag imutável; ideal: fixar também o digest
          imagePullPolicy: IfNotPresent
          ports:
            - name: http
              containerPort: 8080
              protocol: TCP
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
          # VALORES INICIAIS: a calibrar com métricas reais (p95/p99 de uso em produção).
          resources:
            requests:
              cpu: 250m
              memory: 256Mi
              ephemeral-storage: 64Mi
            limits:
              cpu: "1"
              memory: 512Mi
              ephemeral-storage: 128Mi
          # ATENÇÃO: o caminho do endpoint de saúde não foi informado, então as três
          # probes usam tcpSocket. Elas só provam que a porta aceita conexão: não
          # detectam deadlock, falha de dependência (DB) nem app "travada com porta aberta".
          # Troque por httpGet quando o endpoint real for confirmado.
          startupProbe:
            tcpSocket:
              port: http
            periodSeconds: 5
            failureThreshold: 30   # até 150 s para subir
            timeoutSeconds: 2
          readinessProbe:
            tcpSocket:
              port: http
            periodSeconds: 10
            timeoutSeconds: 2
            failureThreshold: 3
            successThreshold: 1
          livenessProbe:
            tcpSocket:
              port: http
            periodSeconds: 20
            timeoutSeconds: 2
            failureThreshold: 3
          lifecycle:
            preStop:
              sleep:
                seconds: 10   # deixa o endpoint sair do Service antes do SIGTERM (K8s >= 1.30)
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            runAsNonRoot: true
            capabilities:
              drop: ["ALL"]
            seccompProfile:
              type: RuntimeDefault
          volumeMounts:
            - name: tmp
              mountPath: /tmp   # único ponto gravável (root FS é somente leitura)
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
  labels:
    app.kubernetes.io/name: chronos-api
spec:
  maxUnavailable: 1                     # com HPA (min 3) sempre restam >= 2 pods durante drain
  unhealthyPodEvictionPolicy: AlwaysAllow   # pods não-Ready não travam o drain de nós
  selector:
    matchLabels:
      app: chronos-api
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: chronos-api
  namespace: production
  labels:
    app.kubernetes.io/name: chronos-api
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: chronos-api
  minReplicas: 3          # 3 réplicas: uma por zona e tolera a perda de uma
  maxReplicas: 10         # a calibrar com carga real e capacidade do cluster
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70   # relativo ao request de CPU (250m)
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 0
      policies:
        - type: Pods
          value: 2
          periodSeconds: 60
    scaleDown:
      stabilizationWindowSeconds: 300   # evita flapping
      policies:
        - type: Pods
          value: 1
          periodSeconds: 120
```

2. **Diagnóstico e correção**

| # | Problema | Correção aplicada |
|---|---|---|
| 1 | Réplica única (SPOF) | HPA com mínimo de 3 réplicas. |
| 2 | Imagem `latest`, sem registry explícito | `<REGISTRY>/chronos-api:<TAG>`, `imagePullPolicy: IfNotPresent`. |
| 3 | Segredos em texto puro no manifest e no histórico do Git | `secretKeyRef` para `chronos-api-secrets` (chaves `DB_PASSWORD`, `JWT_SECRET`). |
| 4 | Sem requests/limits | CPU, memória e ephemeral-storage definidos (valores iniciais). |
| 5 | Sem probes | Startup, readiness e liveness via `tcpSocket`. |
| 6 | Sem `securityContext` | Não-root, sem escalada de privilégio, `drop ALL`, root FS somente leitura, seccomp `RuntimeDefault`. |
| 7 | Sem estratégia de rollout explícita | `maxUnavailable: 0`, `maxSurge: 1`, `minReadySeconds`, `progressDeadlineSeconds`. |
| 8 | Sem distribuição entre nós e zonas | `topologySpreadConstraints` por zona e por hostname. |
| 9 | Sem proteção contra drain e remoções simultâneas | PodDisruptionBudget com `maxUnavailable: 1`. |
| 10 | Sem autoscaling | HPA v2 com CPU e `behavior` anti-flapping. |
| 11 | Conflito HPA e `replicas` | `replicas` removido do Deployment, com passo de migração documentado. |
| 12 | Encerramento abrupto (perda de requisições em voo) | `preStop` com sleep e `terminationGracePeriodSeconds: 30`. |
| 13 | Token da ServiceAccount `default` montado sem necessidade | ServiceAccount dedicada, `automountServiceAccountToken: false`. |
| 14 | Variáveis de ambiente de Services injetadas | `enableServiceLinks: false`. |
| 15 | Sem labels padronizadas | Labels `app.kubernetes.io/*` nos metadados e no template, sem tocar no selector. |
| 16 | Sem histórico de rollback controlado | `revisionHistoryLimit: 5`. |
| 17 | Porta sem nome | `name: http`, reutilizado nas probes. |
| 18 | Root FS somente leitura quebraria a escrita em `/tmp` | `emptyDir` com `sizeLimit` montado em `/tmp`. |

**Antes e depois**

| Aspecto | Antes | Depois |
|---|---|---|
| Réplicas | 1 fixa | 3 a 10 via HPA |
| Imagem | `chronos-api:latest` | `<REGISTRY>/chronos-api:<TAG>` |
| Credenciais | Texto puro no YAML | Referência a Secret externo |
| Recursos | Nenhum | Requests e limits |
| Saúde | Nenhuma probe | 3 probes (TCP) |
| Segurança do container | Root, FS gravável, capabilities padrão | Endurecido (restricted) |
| Disponibilidade | Qualquer drain ou rollout derruba o serviço | Spread por zona e nó, PDB, rollout sem indisponibilidade |
| Encerramento | SIGTERM imediato | `preStop` mais grace period |

**Pontos de atenção**
- **Rotacione as credenciais originais.** Elas estão no histórico do Git e em qualquer `kubectl get deployment -o yaml` anterior. Trocar a referência não as torna seguras.
- **Endpoint de saúde:** as probes TCP são um paliativo. Informe o caminho real para migrar para `httpGet`, com readiness separada de liveness.
- **CPU e memória:** os valores são pontos de partida e precisam ser calibrados com métricas reais. O mesmo vale para o `maxReplicas` e para o alvo de 70% do HPA. O HPA exige metrics-server e usa o request de CPU como base.
- **Pré-requisitos de versão:** `matchLabelKeys` pede K8s 1.27 ou superior, `preStop.sleep` pede 1.30 ou superior, e `unhealthyPodEvictionPolicy` pede 1.26 ou superior (estável em 1.31). Se o cluster for mais antigo, remova esses campos.
- **UID 10001:** é uma escolha minha, não um dado fornecido. Confirme que a imagem roda sem root e que não grava fora de `/tmp`.
- **Topologia:** `DoNotSchedule` em zona e nó exige capacidade em pelo menos 3 zonas. Se o cluster tiver menos, use `ScheduleAnyway` na zona.
- **Fora do escopo deste conjunto:** NetworkPolicy, Pod Security Admission no namespace `production` e o manifest do Service.
- **Formato:** o enunciado terminou em "1. Um único bloco de código yaml com os manifests (separados por ---) e". Assumi que o item 2 era o diagnóstico, as correções e a comparação.
