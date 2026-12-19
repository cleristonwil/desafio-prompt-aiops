# CONTEXT

A Hill Valley Tech tem um padrão interno de IaC, publicado por Strickland (head de segurança e compliance), que todo módulo Terraform novo precisa seguir:

- Tags obrigatórias em todo recurso: `Owner`, `CostCenter`, `Environment`.
- Prefixo `hvt-` nos nomes de recursos.
- Todo bucket S3 com: encryption habilitada (SSE-S3 no mínimo), versioning ativo, block public access total e logging configurado.
- Variáveis de entrada em `variables.tf` com `description` e `type` obrigatórios.

O CTO, Doc Brown, pediu um módulo Terraform reutilizável para criar buckets S3 aderentes a esse padrão. O módulo será consumido por todos os times da empresa e precisa vir com exemplo de uso. Já existe na empresa um módulo de VPC que serve de referência de estilo (veja a seção EXAMPLE).

# ACTION

Você é um engenheiro de plataforma sênior, especialista em Terraform e AWS. Escreva o módulo S3 realizando estes passos:

1. Estruture o módulo em `modules/s3-bucket/` com `main.tf`, `variables.tf`, `outputs.tf` e `versions.tf`, e o exemplo em `examples/basic/main.tf`.
2. Use o provider AWS na versão 5 ou superior, com recursos separados para cada configuração do bucket (versioning, criptografia, block public access e logging). Declare em `versions.tf` as versões mínimas de Terraform e do provider.
3. Variáveis obrigatórias: nome base do bucket, `environment`, `owner`, `cost_center` e o bucket de destino dos logs de acesso. Variáveis opcionais: ARN de uma chave KMS (se informada, usar SSE-KMS; senão, SSE-S3), `force_destroy` (padrão `false`) e tags adicionais.
4. Nome do bucket: `hvt-<nome base>-<environment>`. Valide `environment` (dev, staging ou production) e o formato do nome base (minúsculas, números e hífen).
5. Tags: use `local.common_tags` com `Owner`, `CostCenter` e `Environment`, mesclado com as tags adicionais e com `Name`.
6. As configurações exigidas pelo padrão (versioning, block public access total, logging) não podem ser desligáveis pelo consumidor.
7. Crie outputs úteis para quem consome o módulo (por exemplo, id e ARN do bucket), cada um com `description`.

Restrições:

- Não adicione recursos fora do padrão (bucket policy, lifecycle, replication etc.).
- Os recursos auxiliares do S3 não aceitam tags: não invente o argumento `tags` neles e trate isso como premissa.
- O exemplo deve usar valores claramente fictícios.
- O código deve passar em `terraform fmt` e `terraform validate`.

# RESULT

Entregue um módulo pronto para publicar e para ser consumido por outros times, no mesmo estilo do módulo de VPC (descrições em português, recurso principal chamado `this`, `locals` com `common_tags`, `merge` nas tags).

Formato, exatamente nesta ordem, sem introdução nem conclusão:

1. Uma árvore de arquivos em um bloco `text`.
2. Um bloco de código por arquivo, e a **primeira linha de cada bloco** deve ser um comentário no formato `# arquivo: <caminho>`.
3. Uma tabela "Requisito do padrão | Como é atendido" cobrindo todos os requisitos de Strickland.
4. Uma seção "Premissas e pontos de atenção" com no máximo 4 itens, com um único assunto cada.

# EXAMPLE

Este é o módulo de VPC existente. Imite o estilo (descrições em português, `type` sempre declarado, `locals.common_tags`, `merge` com `Name`, prefixo `hvt-`), mas não copie nada que não se aplique ao S3:

```hcl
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
