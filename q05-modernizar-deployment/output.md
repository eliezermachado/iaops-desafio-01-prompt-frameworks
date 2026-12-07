# Output: Claude Opus 5.5

## 1. Manifests

```yaml
# ServiceAccount dedicada (antes: default SA do namespace)
apiVersion: v1
kind: ServiceAccount
metadata:
  name: chronos-api
  namespace: production
  labels:
    app.kubernetes.io/name: chronos-api
    app.kubernetes.io/component: api-gateway
    app.kubernetes.io/part-of: chronos
automountServiceAccountToken: false
---
# Secrets saem do manifest: ESO sincroniza do AWS Secrets Manager para um Secret nativo
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: chronos-api
  namespace: production
  labels:
    app.kubernetes.io/name: chronos-api
spec:
  refreshInterval: 1h
  secretStoreRef:
    kind: ClusterSecretStore
    name: aws-secrets-manager
  target:
    name: chronos-api-secrets
    creationPolicy: Owner
  data:
    - secretKey: DB_PASSWORD
      remoteRef:
        key: production/chronos-api
        property: DB_PASSWORD
    - secretKey: JWT_SECRET
      remoteRef:
        key: production/chronos-api
        property: JWT_SECRET
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: chronos-api
  namespace: production
  labels:
    app.kubernetes.io/name: chronos-api
    app.kubernetes.io/component: api-gateway
    app.kubernetes.io/part-of: chronos
    app.kubernetes.io/version: "2.47.0"
spec:
  replicas: 3                     # antes: 1 (SPOF). Se houver HPA, ele passa a controlar
  revisionHistoryLimit: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0           # nunca reduz a capacidade durante o deploy
      maxSurge: 1
  selector:
    matchLabels:
      app.kubernetes.io/name: chronos-api   # ATENÇÃO: selector é imutável (ver ações)
  template:
    metadata:
      labels:
        app.kubernetes.io/name: chronos-api
        app.kubernetes.io/component: api-gateway
        app.kubernetes.io/part-of: chronos
        app.kubernetes.io/version: "2.47.0"
    spec:
      serviceAccountName: chronos-api
      automountServiceAccountToken: false
      terminationGracePeriodSeconds: 40
      securityContext:            # nível de pod
        runAsNonRoot: true
        runAsUser: 10001
        runAsGroup: 10001
        fsGroup: 10001
        seccompProfile:
          type: RuntimeDefault
      topologySpreadConstraints:  # espalha entre AZs e entre nós
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: DoNotSchedule
          labelSelector:
            matchLabels:
              app.kubernetes.io/name: chronos-api
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels:
              app.kubernetes.io/name: chronos-api
      containers:
        - name: api
          image: registry.hvt.io/chronos/chronos-api:2.47.0   # antes: chronos-api:latest
          imagePullPolicy: IfNotPresent
          ports:
            - name: http
              containerPort: 8080
              protocol: TCP
          envFrom:
            - secretRef:
                name: chronos-api-secrets   # antes: senha e JWT em texto puro
          resources:              # ponto de partida, calibrar com métricas reais (VPA em modo recommend)
            requests:
              cpu: 250m
              memory: 512Mi
            limits:
              memory: 512Mi       # sem limit de CPU para evitar throttling; memória limitada para OOM previsível
          startupProbe:
            httpGet: { path: /healthz, port: http }
            periodSeconds: 5
            failureThreshold: 24  # até 120s para subir
          livenessProbe:
            httpGet: { path: /healthz, port: http }
            periodSeconds: 10
            timeoutSeconds: 2
            failureThreshold: 3
          readinessProbe:
            httpGet: { path: /readyz, port: http }
            periodSeconds: 5
            timeoutSeconds: 2
            failureThreshold: 3
          lifecycle:
            preStop:              # dá tempo do endpoint sair do Service antes do SIGTERM
              exec:
                command: ["sh", "-c", "sleep 10"]
          securityContext:        # nível de container
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          volumeMounts:
            - name: tmp
              mountPath: /tmp     # readOnlyRootFilesystem exige um /tmp gravável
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
  minAvailable: 2                 # drain de nó / upgrade de cluster nunca derruba mais de 1 pod
  selector:
    matchLabels:
      app.kubernetes.io/name: chronos-api
```

## 2. Antes × Depois

| Antes | Depois | Por quê |
|---|---|---|
| `replicas: 1` | 3 réplicas + topology spread por AZ e nó + PDB `minAvailable: 2` | Elimina o SPOF do gateway e sobrevive à perda de uma AZ e a drains |
| `image: chronos-api:latest` | `registry.hvt.io/chronos/chronos-api:2.47.0` | Deploy reprodutível, rollback determinístico, auditoria |
| Secrets em `env.value` | ExternalSecret → Secret → `envFrom` | Segredo fora do Git, rotação centralizada no Secrets Manager |
| Sem resources | requests de CPU/memória + limit de memória | Scheduling previsível, QoS e proteção contra noisy neighbor |
| Sem probes | startup, liveness e readiness | Tráfego só para pods prontos e restart automático em travamento |
| Roda como root | Não-root, FS read-only, drop ALL, seccomp | Aderente ao Pod Security Standard `restricted` |
| SA default com token montado | SA dedicada, sem automount | Menor privilégio na API do K8s |
| Sem strategy explícita | `maxUnavailable: 0`, `maxSurge: 1` + preStop | Deploy sem perder capacidade nem requests em voo |
| Label `app` | `app.kubernetes.io/*` | Padrão recomendado e compatível com ferramentas |

## 3. Ações fora do manifest

1. **Rotacionar as credenciais imediatamente.** `P@ssw0rd2023!` e `hvt-jwt-prod-secret` estão no
   histórico do Git e devem ser tratadas como comprometidas. Trocar a senha do banco e o JWT secret
   invalida os tokens emitidos, então é preciso planejar a janela.
2. **Cadastrar o segredo** em `production/chronos-api` no Secrets Manager e garantir que o ESO tenha
   permissão IAM (IRSA) de leitura só nessa chave.
3. **Selector imutável:** a troca de `app` para `app.kubernetes.io/name` no `selector` exige recriar o
   Deployment. Em produção, a opção mais segura é subir `chronos-api-v2` em paralelo, mover o Service e
   remover o antigo. Ou manter o selector antigo nesta mudança.
4. **Aplicação:** confirmar que `/healthz` e `/readyz` existem, que o app só grava em `/tmp` e que
   trata SIGTERM. Senão as probes e o FS read-only derrubam o pod.
5. **Limpar o histórico** (git filter-repo) é opcional depois da rotação: o que importa é que a
   credencial vazada deixou de valer.
