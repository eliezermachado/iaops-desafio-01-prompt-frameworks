# Q05: Modernizar deployment legado · B-A-B

- **Prompt:** [prompt.md](prompt.md)
- **Output:** [output.md](output.md)

## Modelo

**Claude Opus 5.5 (Anthropic):** a tarefa exige conhecer K8s, PSS e ESO e também perceber efeitos
colaterais operacionais (selector imutável, credencial vazada). Escolhi o modelo com melhor
raciocínio de mudança em produção.

## Justificativa (B-A-B)

- **Before:** o manifest original colado na íntegra, com os problemas que já identifiquei. O modelo
  parte do estado real, não de um deployment genérico.
- **After:** o estado-alvo descrito como requisitos do padrão da empresa (HA, imagem versionada,
  ESO + Secrets Manager, probes, securityContext, SA dedicada), com os nomes concretos do ambiente.
- **Bridge:** como transformar um no outro: a ordem dos manifests, comentários de diff no YAML, a
  tabela Antes/Depois e as ações fora do YAML. É a Bridge que leva o modelo a tratar a rotação da
  credencial vazada.

## Avaliação do output

- ✅ Apontou que mudar o `selector` exige recriar o Deployment, armadilha que quebraria o `kubectl apply`.
- ✅ Tratou as credenciais do Git como comprometidas e pediu rotação, não só remoção do YAML.
- ⚠️ O que eu faria diferente: pedir também `Service` e `HPA` no mesmo pacote. Ficaram de fora porque
  o After não os mencionou. Lição: o B-A-B só entrega o que está descrito no After.
