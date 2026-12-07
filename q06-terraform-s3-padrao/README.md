# Q06: Módulo Terraform S3 no padrão interno · C-A-R-E

- **Prompt:** [prompt.md](prompt.md)
- **Output:** [output.md](output.md)

## Modelo

**Claude Opus 5.5 (Anthropic):** gera HCL atualizado para o provider AWS v5 (recursos S3 separados).
Modelos com dados de treino antigos costumam usar os blocos depreciados dentro de `aws_s3_bucket`.

## Justificativa (C-A-R-E)

- **Context:** o padrão interno de IaC do Strickland, os 4 requisitos, quem consome o módulo e as
  versões de Terraform e provider.
- **Action:** 6 instruções de construção (recursos v5 separados, prefixo, SSE-S3/KMS, TLS-only,
  validações, precedência das tags obrigatórias).
- **Result:** a lista exata de arquivos, cada um em bloco próprio, mais a checklist "requisito →
  onde é atendido" e as limitações.
- **Example:** o módulo de VPC existente, colado literalmente. É ele que faz o output usar
  `local.common_tags`, `merge(..., { Name = ... })` e o padrão de descrição das variáveis.

## Avaliação do output

- ✅ O estilo do Example foi seguido à risca (locals, merge, `this`, descrições em português).
- ✅ Inverteu a ordem do `merge` para as tags obrigatórias não serem sobrescritas. Detalhe sutil, pedido na Action.
- ⚠️ Não validei com `terraform validate` nesta v1. **Pendência:** rodar
  `terraform init && terraform validate` em `examples/basic` antes da entrega final.
