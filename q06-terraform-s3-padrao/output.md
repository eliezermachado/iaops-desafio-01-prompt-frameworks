# Output: Claude Opus 5.5

## `versions.tf`

```hcl
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = ">= 5.0"
    }
  }
}
```

## `variables.tf`

```hcl
variable "name" {
  description = "Sufixo do bucket. O nome final será hvt-<name>-<environment>"
  type        = string

  validation {
    condition     = can(regex("^[a-z0-9][a-z0-9-]{1,40}[a-z0-9]$", var.name))
    error_message = "name deve ter 3-42 caracteres: minúsculas, números e hífen, sem hífen nas pontas."
  }
}

variable "environment" {
  description = "Nome do ambiente (dev, staging, production)"
  type        = string

  validation {
    condition     = contains(["dev", "staging", "production"], var.environment)
    error_message = "environment deve ser dev, staging ou production."
  }
}

variable "owner" {
  description = "Time ou pessoa responsável pelo recurso (tag Owner)"
  type        = string
}

variable "cost_center" {
  description = "Centro de custo para rateio (tag CostCenter)"
  type        = string
}

variable "logging_target_bucket" {
  description = "Nome do bucket que recebe os server access logs deste bucket"
  type        = string
}

variable "kms_key_arn" {
  description = "ARN de uma KMS key para SSE-KMS. Se null, usa SSE-S3 (AES256)"
  type        = string
  default     = null
}

variable "force_destroy" {
  description = "Permite destruir o bucket mesmo com objetos (use só em dev)"
  type        = bool
  default     = false
}

variable "extra_tags" {
  description = "Tags adicionais. Não sobrescrevem Owner, CostCenter, Environment nem Name"
  type        = map(string)
  default     = {}
}
```

## `main.tf`

```hcl
locals {
  bucket_name = "hvt-${var.name}-${var.environment}"

  common_tags = {
    Owner       = var.owner
    CostCenter  = var.cost_center
    Environment = var.environment
  }

  # extra_tags primeiro: as obrigatórias vencem no merge
  tags = merge(var.extra_tags, local.common_tags, {
    Name = local.bucket_name
  })

  use_kms = var.kms_key_arn != null
}

resource "aws_s3_bucket" "this" {
  bucket        = local.bucket_name
  force_destroy = var.force_destroy
  tags          = local.tags
}

resource "aws_s3_bucket_ownership_controls" "this" {
  bucket = aws_s3_bucket.this.id

  rule {
    object_ownership = "BucketOwnerEnforced"
  }
}

resource "aws_s3_bucket_public_access_block" "this" {
  bucket = aws_s3_bucket.this.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_versioning" "this" {
  bucket = aws_s3_bucket.this.id

  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "this" {
  bucket = aws_s3_bucket.this.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm     = local.use_kms ? "aws:kms" : "AES256"
      kms_master_key_id = local.use_kms ? var.kms_key_arn : null
    }
    bucket_key_enabled = local.use_kms
  }
}

resource "aws_s3_bucket_logging" "this" {
  bucket        = aws_s3_bucket.this.id
  target_bucket = var.logging_target_bucket
  target_prefix = "${local.bucket_name}/"
}

data "aws_iam_policy_document" "tls_only" {
  statement {
    sid     = "DenyInsecureTransport"
    effect  = "Deny"
    actions = ["s3:*"]

    principals {
      type        = "*"
      identifiers = ["*"]
    }

    resources = [
      aws_s3_bucket.this.arn,
      "${aws_s3_bucket.this.arn}/*",
    ]

    condition {
      test     = "Bool"
      variable = "aws:SecureTransport"
      values   = ["false"]
    }
  }
}

resource "aws_s3_bucket_policy" "this" {
  bucket = aws_s3_bucket.this.id
  policy = data.aws_iam_policy_document.tls_only.json

  # A policy só é aplicada depois do block public access, evitando erro de ordem
  depends_on = [aws_s3_bucket_public_access_block.this]
}
```

## `outputs.tf`

```hcl
output "bucket_id" {
  description = "Nome (ID) do bucket criado"
  value       = aws_s3_bucket.this.id
}

output "bucket_arn" {
  description = "ARN do bucket criado"
  value       = aws_s3_bucket.this.arn
}

output "bucket_regional_domain_name" {
  description = "Domain name regional do bucket"
  value       = aws_s3_bucket.this.bucket_regional_domain_name
}
```

## `examples/basic/main.tf`

```hcl
provider "aws" {
  region = "us-east-1"
}

module "ledger_exports" {
  source = "../../"

  name                  = "ledger-exports"
  environment           = "production"
  owner                 = "sre"
  cost_center           = "cc-1020"
  logging_target_bucket = "hvt-access-logs-production"

  extra_tags = {
    DataClassification = "confidential"
  }
}

output "bucket" {
  value = module.ledger_exports.bucket_id # hvt-ledger-exports-production
}
```

## Checklist do padrão

| Requisito do padrão | Onde é atendido |
|---|---|
| Tags Owner, CostCenter, Environment | `local.common_tags` aplicado em `aws_s3_bucket.this`; `merge` garante precedência |
| Prefixo `hvt-` | `local.bucket_name = "hvt-${var.name}-${var.environment}"` |
| Encryption (SSE-S3 mínimo) | `aws_s3_bucket_server_side_encryption_configuration`, AES256 default ou KMS |
| Versioning ativo | `aws_s3_bucket_versioning` com `Enabled` |
| Block public access total | `aws_s3_bucket_public_access_block` com as 4 flags `true` |
| Logging configurado | `aws_s3_bucket_logging` (variável obrigatória, sem default) |
| Variáveis com description e type | Todas as 8 variáveis em `variables.tf` |

## Limitações conhecidas

- Os recursos auxiliares do S3 (versioning, logging etc.) **não suportam tags** na AWS. A tag
  obrigatória fica no `aws_s3_bucket`, que é o recurso faturável.
- O bucket de destino dos logs precisa existir e ter policy permitindo `logging.s3.amazonaws.com`.
  O módulo não o cria, para evitar dependência circular.
- Sem lifecycle rules. Retenção e transição de classe ficam para um parâmetro numa v2.
