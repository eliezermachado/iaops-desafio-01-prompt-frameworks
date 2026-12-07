---
question: Q06
title: Módulo Terraform S3 no padrão interno
framework: C-A-R-E
model: Claude Opus 5.5 (Anthropic)
version: 1.0.0
date: 2026-12-07
---

# Prompt

```text
[CONTEXT]
Na Hill Valley Tech, a área de segurança e compliance publicou o padrão interno de IaC que TODO
módulo Terraform novo deve seguir:
- Tags obrigatórias em todo recurso que suporte tags: Owner, CostCenter, Environment.
- Prefixo "hvt-" nos nomes de recursos.
- Todo bucket S3 com: encryption habilitada (SSE-S3 no mínimo), versioning ativo, block public
  access total e server access logging configurado.
- Variáveis de entrada em variables.tf, todas com description e type obrigatórios.
O módulo será consumido por todos os times da empresa via Terraform >= 1.5 e provider AWS >= 5.0.

[ACTION]
Crie um módulo Terraform reutilizável para buckets S3 aderente ao padrão:
1. Use os recursos separados do provider AWS v5 (aws_s3_bucket_versioning,
   aws_s3_bucket_server_side_encryption_configuration, aws_s3_bucket_public_access_block,
   aws_s3_bucket_logging, aws_s3_bucket_ownership_controls). Nada de argumentos depreciados
   dentro de aws_s3_bucket.
2. Nome do bucket montado pelo módulo com o prefixo hvt- (o consumidor passa só o sufixo).
3. Encryption SSE-S3 por default, com opção de SSE-KMS se uma KMS key for informada.
4. Bucket policy negando requisições sem TLS.
5. Validações nas variáveis (ex.: environment permitido, nome compatível com regras do S3).
6. As tags obrigatórias não podem ser sobrescritas por tags extras do consumidor.

[RESULT]
Entregue os arquivos, cada um em seu bloco ```hcl``` com o caminho como título:
versions.tf, variables.tf, main.tf, outputs.tf e examples/basic/main.tf (exemplo de uso consumindo
o módulo). Depois, uma checklist "Requisito do padrão → onde é atendido" e no máximo 3 bullets de
limitações conhecidas.

[EXAMPLE]
Siga exatamente o estilo do módulo de VPC que já existe na empresa (locals com common_tags, merge
de tags com Name, nomes com hvt-, variáveis com description e type):

variable "environment" {
  description = "Nome do ambiente (dev, staging, production)"
  type        = string
}

locals {
  common_tags = {
    Owner       = var.owner
    CostCenter  = var.cost_center
    Environment = var.environment
  }
}

resource "aws_vpc" "this" {
  cidr_block = var.cidr_block
  tags = merge(local.common_tags, {
    Name = "hvt-vpc-${var.environment}"
  })
}
```
