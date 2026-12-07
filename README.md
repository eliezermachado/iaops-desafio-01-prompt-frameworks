# Desafio 01: Frameworks de Prompt Engineering

> **DevOpsPro · Pós AIOps e IA na Engenharia de Cloud**
> Módulo 02 · Cap. 01, Fundamentos de Prompt Engineering
> Autor: Eliezer Machado

Oito demandas da **Hill Valley Tech** (empresa fictícia), resolvidas com prompts que aplicam os frameworks
**R-T-F, T-A-G, B-A-B, C-A-R-E e R-I-S-E** em cenários de Cloud, DevOps e SRE.

## Índice

| # | Cenário | Framework | Modelo(s) | Status |
|---|---------|-----------|-----------|--------|
| [Q01](q01-dockerfile-lift/) | Dockerfile para o Lift | R-T-F | Claude Opus 5.5 | ✅ v1 |
| [Q02](q02-backup-ledger/) | Script de backup do Ledger | R-T-F | Claude Opus 5.5 | ✅ v1 |
| [Q03](q03-reducao-custos-cloud/) | Relatório de redução de custos | T-A-G | Claude Opus 5.5 · _2º provider pendente_ | 🟡 v1 |
| [Q04](q04-sql-transacoes-ledger/) | Query SQL de transações | T-A-G | Claude Opus 5.5 · _2º provider pendente_ | 🟡 v1 |
| [Q05](q05-modernizar-deployment/) | Modernizar deployment legado | B-A-B | Claude Opus 5.5 | ✅ v1 |
| [Q06](q06-terraform-s3-padrao/) | Módulo Terraform S3 no padrão | C-A-R-E | Claude Opus 5.5 | ✅ v1 |
| [Q07](q07-runbook-memoria-chronos/) | Runbook de alerta recorrente | R-I-S-E | Claude Opus 5.5 | ✅ v1 |
| [Q08](q08-postmortem-chronos/) | Postmortem de incidente | **R-I-S-E** (escolhido) | Claude Opus 5.5 | ✅ v1 |

## Estrutura do repositório (decisão intencional)

```
qNN-<slug>/
├── prompt.md   # texto EXATO do prompt + front-matter (framework, modelo, versão, data)
├── output.md   # resposta do modelo (na íntegra ou trecho relevante)
└── README.md   # modelo + motivo da escolha + justificativa do framework
```

Por que essa estrutura:

- **Uma pasta por questão:** cada prompt é um artefato independente e pode ser versionado sozinho.
- **Prompt separado do output:** o prompt é o "código-fonte". O output é o "build". Assim dá para
  reexecutar o mesmo prompt em outro modelo e comparar os outputs sem tocar no prompt.
- **Front-matter no prompt** (`framework`, `model`, `version`, `date`): metadado mínimo para
  rastreabilidade. É o ponto de partida para comparar com as práticas do **Cap. 4 (Criação e
  Versionamento de Prompts)**.
- **Versão semântica do prompt** (`v1.0.0`): mudança de componente do framework → minor; ajuste de
  texto → patch.

## Providers

| Provider | Modelo | Onde foi usado |
|----------|--------|----------------|
| Anthropic | Claude Opus 5.5 | Q01–Q08 |
| _OpenAI / Google_ | _GPT / Gemini (a definir)_ | **Pendente:** reexecutar Q03 e Q04 para cumprir o requisito de 2 providers |

## Pendências para a entrega final

- [ ] Rodar os prompts de **Q03** e **Q04** em um segundo provider (GPT ou Gemini) e registrar o
      output em `output-<modelo>.md`, comparando com o do Claude na justificativa.
- [ ] Revisar cada output e registrar no README da questão o que ficou ruim e o que faria diferente.

## Aviso

Os dados dos cenários (hosts, buckets, credenciais do manifest da Q05) são **fictícios** e vêm do
enunciado do desafio. Não há segredo real neste repositório.
