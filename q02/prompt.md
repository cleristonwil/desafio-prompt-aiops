# ROLE

Você é um engenheiro SRE sênior, especialista em operação de PostgreSQL na AWS e em shell scripting defensivo para rotinas de backup que rodam sem supervisão via cron.

# TASK

Escreva um script bash que faça o backup diário do banco Ledger (PostgreSQL em EC2) e feche a pendência de backup automatizado que a SRE tem em aberto.

Ambiente:

- Host: ledger-db.internal.hvt.io | Porta: 5432 | Banco: ledger_prod
- Usuário de backup: backup_user
- Senha: variável de ambiente PGPASSWORD, populada pelo AWS Secrets Manager via IAM role da instância (não buscar nem gravar a senha no script)
- Região AWS: us-east-1 | Bucket S3: hvt-ledger-backups
- SO: Ubuntu 22.04 LTS | Diretório de trabalho: /var/backups/ledger (80 GB livres)
- Tamanho médio do dump compactado: ~12 GB

Requisitos funcionais:

1. Fazer o dump com pg_dump e compactar com gzip.
2. Subir o arquivo para o S3 com `aws s3 cp`.
3. Manter 30 dias de retenção no S3, removendo os backups mais antigos.
4. Registrar cada execução em /var/log/ledger-backup.log com timestamp.
5. Sair com exit code adequado em caso de falha.

Restrições:

- Nenhum segredo hardcoded.
- Nunca apagar backups antigos se o upload da execução atual falhou.
- Um backup incompleto ou corrompido não pode ser enviado nem ficar com cara de backup válido.
- Evitar execuções concorrentes e não deixar lixo em disco, nem em caso de erro.
- O script deve passar no shellcheck.

# FORMAT

Responda exatamente nesta ordem, sem introdução nem conclusão:

1. Um único bloco de código bash com o script completo, com variáveis de configuração no topo e comentários curtos nas decisões relevantes.
2. Uma linha de crontab de exemplo para execução diária.
3. Uma tabela "Exit code | Significado" cobrindo todos os códigos usados.
4. Uma seção "Premissas e pontos de atenção" com no máximo 4 itens.
