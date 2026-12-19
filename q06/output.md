```text
.
├── modules/
│   └── s3-bucket/
│       ├── main.tf
│       ├── variables.tf
│       ├── outputs.tf
│       └── versions.tf
└── examples/
    └── basic/
        └── main.tf
```

```hcl
# arquivo: modules/s3-bucket/versions.tf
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

```hcl
# arquivo: modules/s3-bucket/variables.tf
variable "bucket_name_base" {
  description = "Nome base do bucket (minúsculas, números e hífen). O nome final será hvt-<nome base>-<environment>"
  type        = string

  validation {
    condition     = can(regex("^[a-z0-9]([a-z0-9-]*[a-z0-9])?$", var.bucket_name_base))
    error_message = "O nome base deve conter apenas letras minúsculas, números e hífen, sem iniciar ou terminar com hífen."
  }

  validation {
    condition     = length(var.bucket_name_base) <= 48
    error_message = "O nome base deve ter no máximo 48 caracteres para que o nome final respeite o limite de 63 do S3."
  }
}

variable "environment" {
  description = "Nome do ambiente (dev, staging, production)"
  type        = string

  validation {
    condition     = contains(["dev", "staging", "production"], var.environment)
    error_message = "O ambiente deve ser dev, staging ou production."
  }
}

variable "owner" {
  description = "Time ou pessoa responsável pelo bucket (tag Owner)"
  type        = string
}

variable "cost_center" {
  description = "Centro de custo associado ao bucket (tag CostCenter)"
  type        = string
}

variable "logging_target_bucket" {
  description = "Nome do bucket de destino dos logs de acesso (deve existir e estar na mesma região)"
  type        = string
}

variable "kms_key_arn" {
  description = "ARN da chave KMS para criptografia. Se informado, usa SSE-KMS; se nulo, usa SSE-S3"
  type        = string
  default     = null

  validation {
    condition     = var.kms_key_arn == null || can(regex("^arn:aws[a-z-]*:kms:", var.kms_key_arn))
    error_message = "O valor deve ser um ARN válido de chave KMS."
  }
}

variable "force_destroy" {
  description = "Permite destruir o bucket mesmo com objetos dentro dele"
  type        = bool
  default     = false
}

variable "additional_tags" {
  description = "Tags adicionais mescladas às tags obrigatórias do padrão"
  type        = map(string)
  default     = {}
}
```

```hcl
# arquivo: modules/s3-bucket/main.tf
locals {
  bucket_name = "hvt-${var.bucket_name_base}-${var.environment}"
  use_kms     = var.kms_key_arn != null

  common_tags = {
    Owner       = var.owner
    CostCenter  = var.cost_center
    Environment = var.environment
  }
}

resource "aws_s3_bucket" "this" {
  bucket        = local.bucket_name
  force_destroy = var.force_destroy

  tags = merge(local.common_tags, var.additional_tags, {
    Name = local.bucket_name
  })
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
      kms_master_key_id = var.kms_key_arn
    }

    bucket_key_enabled = local.use_kms
  }
}

resource "aws_s3_bucket_public_access_block" "this" {
  bucket = aws_s3_bucket.this.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_logging" "this" {
  bucket = aws_s3_bucket.this.id

  target_bucket = var.logging_target_bucket
  target_prefix = "${local.bucket_name}/"
}
```

```hcl
# arquivo: modules/s3-bucket/outputs.tf
output "bucket_id" {
  description = "ID (nome) do bucket criado"
  value       = aws_s3_bucket.this.id
}

output "bucket_arn" {
  description = "ARN do bucket criado"
  value       = aws_s3_bucket.this.arn
}

output "bucket_domain_name" {
  description = "Nome de domínio do bucket (bucket.s3.amazonaws.com)"
  value       = aws_s3_bucket.this.bucket_domain_name
}

output "bucket_regional_domain_name" {
  description = "Nome de domínio regional do bucket, recomendado para integrações como CloudFront"
  value       = aws_s3_bucket.this.bucket_regional_domain_name
}

output "tags" {
  description = "Tags aplicadas ao bucket"
  value       = aws_s3_bucket.this.tags_all
}
```

```hcl
# arquivo: examples/basic/main.tf
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = ">= 5.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}

module "s3_bucket" {
  source = "../../modules/s3-bucket"

  bucket_name_base      = "exemplo-relatorios"
  environment           = "dev"
  owner                 = "time-exemplo"
  cost_center           = "CC-0000"
  logging_target_bucket = "hvt-exemplo-logs-dev"

  # Opcional: descomente para usar SSE-KMS em vez de SSE-S3
  # kms_key_arn = "arn:aws:kms:us-east-1:111111111111:key/00000000-0000-0000-0000-000000000000"

  additional_tags = {
    Projeto = "exemplo"
  }
}

output "bucket_arn" {
  description = "ARN do bucket criado pelo exemplo"
  value       = module.s3_bucket.bucket_arn
}
```

| Requisito do padrão | Como é atendido |
|---|---|
| Tags `Owner`, `CostCenter`, `Environment` | `local.common_tags` é montado a partir de variáveis obrigatórias e mesclado por `merge` com `additional_tags` e `Name` no bucket. As variáveis são obrigatórias, e `environment` é validado. |
| Prefixo `hvt-` nos nomes | `local.bucket_name` é `hvt-<nome base>-<environment>`. O nome base é validado (minúsculas, números e hífen). |
| Encryption habilitada (SSE-S3 no mínimo) | `aws_s3_bucket_server_side_encryption_configuration` sempre existe. Usa `AES256` por padrão e `aws:kms` quando `kms_key_arn` é informado. |
| Versioning ativo | `aws_s3_bucket_versioning` com `status = "Enabled"` fixo, sem variável para desligar. |
| Block public access total | `aws_s3_bucket_public_access_block` com os quatro flags fixos em `true`, sem variável para alterar. |
| Logging configurado | `aws_s3_bucket_logging` sempre criado. `logging_target_bucket` é obrigatório e o prefixo é `hvt-<nome base>-<environment>/`. |
| Variáveis com `description` e `type` | Todas as variáveis em `variables.tf` declaram os dois atributos. |

## Premissas e pontos de atenção

1. Os recursos auxiliares do S3 (versioning, criptografia, block public access e logging) não aceitam `tags`. Por isso as tags ficam só em `aws_s3_bucket.this`, e o módulo não cria argumentos inexistentes.
2. O bucket de logs não é criado pelo módulo, pois bucket policy está fora do padrão. Quem consome precisa garantir que ele exista na mesma região e permita a entrega de logs do S3.
3. Com SSE-KMS, a política da chave precisa permitir o uso por quem acessa o bucket. O módulo ativa `bucket_key_enabled` para reduzir chamadas ao KMS.
4. Não executei `terraform fmt` nem `terraform validate` neste ambiente. Rode `terraform init && terraform fmt -check && terraform validate` em `examples/basic/` antes de publicar.
