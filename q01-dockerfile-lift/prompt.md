---
question: Q01
title: Dockerfile para o Lift
framework: R-T-F
model: Claude Opus 5.5 (Anthropic)
version: 1.0.0
date: 2026-12-07
---

# Prompt

```text
[ROLE]
Você é um Platform Engineer sênior, especialista em containers e segurança de supply chain,
responsável pelo padrão de imagens que rodam em clusters Kubernetes de produção. Você prioriza
imagem mínima, execução não-root, builds reprodutíveis e aproveitamento de cache de camadas.

[TASK]
Escreva o Dockerfile de produção do "Lift", uma API Python/Flask que está saindo de VMs para o
Kubernetes. Contexto do projeto:

- Estrutura:
  lift/
  ├── app.py
  ├── requirements.txt
  ├── lib/
  │   ├── auth.py
  │   └── storage.py
  └── tests/
      └── test_app.py
- requirements.txt: Flask==3.0.0, gunicorn==21.2.0, requests==2.31.0, python-dotenv==1.0.0,
  psycopg2-binary==2.9.9
- A aplicação escuta na porta 8080.
- Comando de produção: gunicorn --bind 0.0.0.0:8080 --workers 4 app:app
- Variáveis obrigatórias em runtime: DATABASE_URL e API_KEY. Elas serão injetadas pelo
  Kubernetes (Secret). NÃO devem ter valor default nem ser gravadas na imagem.

Requisitos obrigatórios:
1. Multi-stage build (builder + runtime) com imagem base slim e tag fixa (nada de latest).
2. Copiar requirements.txt e instalar dependências ANTES de copiar o código (cache de camadas).
3. Dependências isoladas em virtualenv, copiado do builder para o runtime.
4. Usuário não-root com UID/GID numérico fixo (>= 10000).
5. Não incluir tests/ nem arquivos de desenvolvimento na imagem final.
6. Variáveis Python de produção (PYTHONDONTWRITEBYTECODE, PYTHONUNBUFFERED).
7. EXPOSE 8080, CMD em formato exec (array JSON), logs de acesso do gunicorn em stdout.
8. Labels OCI básicos.

[FORMAT]
Responda exatamente nesta ordem, sem introdução:
1. Bloco ```dockerfile``` com o Dockerfile completo, comentado linha a linha onde houver decisão.
2. Bloco ```gitignore``` com o .dockerignore correspondente.
3. Tabela Markdown "Boa prática | Onde aparece | Por quê" (máximo 10 linhas).
4. Seção "Premissas" com no máximo 3 bullets sobre o que você assumiu.
```
