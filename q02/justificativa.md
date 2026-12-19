# Q02 - Script de backup do Ledger

## Modelo

Claude Sonnet 5.5 (Anthropic), executado via Claude Code (`claude -p`).
Escolhido por ser consistente em bash defensivo (pipefail, traps, tratamento de erro em pipelines) e por seguir bem formatos de saída com várias seções.

## Justificativa (framework R-T-F)

- **Role:** "SRE sênior em PostgreSQL na AWS e shell defensivo para cron" levou o modelo a pensar em falhas operacionais além do caminho feliz: lock com flock, limpeza de restos de execuções mortas por SIGKILL, timeout do dump e umask restritivo.
- **Task:** o ambiente completo (host, bucket, 80 GB livres, ~12 GB de dump) gerou checagens de disco e de tamanho mínimo. As restrições negativas viraram comportamento: a retenção só roda com o upload confirmado, o arquivo só ganha o nome final depois de validado e o objeto é removido do S3 se o tamanho divergir.
- **Format:** a ordem fixa (script, cron, tabela de exit codes, premissas) foi seguida e deixou o resultado pronto para um runbook. A tabela cobre os códigos 0 a 7.
- **Resultado do shellcheck:** <preencher: passou limpo / avisos encontrados>.

## O que faria diferente

- Não fixei o prefixo do S3 nem o padrão de nome dos arquivos, e a retenção depende deles. O modelo escolheu `ledger/` e `AAAAMMDDTHHMMSSZ`. Fixaria os dois no prompt.
- O limite mínimo do dump (1 GiB) foi inventado e é frouxo para um dump de ~12 GB. Pediria para derivar o valor do tamanho médio informado.
- Os itens das premissas ficaram densos, com vários assuntos em cada um. Pediria "um assunto por item".
- O `find -delete` de restos locais apaga qualquer arquivo com o padrão do nome no diretório de trabalho, inclusive um dump manual que alguém tenha guardado lá. Pediria para limitar a arquivos `.partial` ou mais antigos que um dia.
- O output não menciona a compatibilidade de versão entre o `pg_dump` (cliente) e o PostgreSQL (servidor). Incluiria isso como requisito.
- O script só grava em arquivo de log e não avisa ninguém. Se a SRE quiser alerta, o prompt precisa pedir.
