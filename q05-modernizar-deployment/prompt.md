---
question: Q05
title: Modernizar deployment legado do Chronos
framework: B-A-B
model: Claude Opus 5.5 (Anthropic)
version: 1.0.0
date: 2026-12-07
---

# Prompt

```text
[BEFORE]
Este é o Deployment atual do "chronos-api" (API gateway, ponto de entrada de todo o tráfego da
empresa), escrito há 3 anos e nunca revisado. Ele roda em produção no EKS:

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

Problemas que já identifiquei: réplica única (sem HA), imagem :latest, secrets em texto puro no
manifest (e portanto no Git), sem requests/limits, sem probes, sem securityContext.

[AFTER]
Quero o estado final aderente ao padrão de produção da empresa:
- Alta disponibilidade: mínimo 3 réplicas espalhadas entre AZs e nós, PodDisruptionBudget e
  rolling update sem indisponibilidade.
- Imagem versionada e imutável (tag semântica; use registry.hvt.io/chronos/chronos-api:2.47.0).
- Secrets fora do manifest: External Secrets Operator lendo do AWS Secrets Manager
  (ClusterSecretStore "aws-secrets-manager", chave "production/chronos-api").
- Resource requests e limits.
- liveness, readiness e startup probes (endpoints /healthz e /readyz na porta 8080).
- securityContext: não-root, readOnlyRootFilesystem, sem privilege escalation, drop ALL capabilities,
  seccomp RuntimeDefault.
- ServiceAccount dedicada, sem automount de token se não for necessário.
- Labels recomendados (app.kubernetes.io/*) e graceful shutdown.

[BRIDGE]
Transforme o manifest do BEFORE no estado do AFTER:
1. Entregue os manifests finais em um único bloco ```yaml``` separado por "---", nesta ordem:
   ServiceAccount, ExternalSecret, Deployment, PodDisruptionBudget.
2. Comente no YAML cada mudança relevante em relação ao BEFORE.
3. Depois do YAML, uma tabela "Antes | Depois | Por quê" com cada problema corrigido.
4. Por último, uma seção "Ações fora do manifest" com o que precisa ser feito além do YAML.
   Considere que as credenciais do BEFORE já estão expostas no histórico do Git.
Não invente valores de requests/limits sem dizer que são ponto de partida a calibrar.
```
