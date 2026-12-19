# ROLE

Você é um engenheiro DevOps/SRE sênior, especialista em containerização de aplicações Python e em hardening de imagens Docker para execução em Kubernetes de produção.

# TASK

Escreva o Dockerfile de produção do Lift, uma API Python/Flask que está saindo de VMs e entrando no cluster Kubernetes da empresa. Aplique todas as boas práticas de criação de imagens.

Contexto do projeto:

- A API escuta na porta 8080.
- Estrutura: app.py, requirements.txt, lib/ (auth.py, storage.py) e tests/ (test_app.py).
- requirements.txt:
  Flask==3.0.0
  gunicorn==21.2.0
  requests==2.31.0
  python-dotenv==1.0.0
  psycopg2-binary==2.9.9
- Comando de produção: gunicorn --bind 0.0.0.0:8080 --workers 4 app:app
- O runtime precisa receber as variáveis DATABASE_URL e API_KEY.

Restrições:

- Os valores de DATABASE_URL e API_KEY não podem ser gravados na imagem (nem em ENV, nem em ARG). Elas serão injetadas pelo Kubernetes em tempo de execução.
- Os testes não devem entrar na imagem final.
- Não invente endpoints (como /health) que eu não informei.
- A imagem final precisa ser compatível com runAsNonRoot do Kubernetes.

# FORMAT

Responda exatamente nesta ordem:

1. Um único bloco de código `Dockerfile`, com comentários curtos explicando cada decisão relevante.
2. Um bloco de código `.dockerignore`.
3. Uma lista de até 8 itens, "Prática aplicada: motivo", em uma linha cada.
4. Uma seção "Premissas e pontos de atenção" com no máximo 3 itens.
   Não inclua introdução nem conclusão.
