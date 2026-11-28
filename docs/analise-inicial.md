# Análise Inicial — Catálogo de Workflows Reutilizáveis

Data: 2026-11-28  
Escopo: análise estática do repositório `efpv/pipeline-cicd`.  
Limitação: `gh` CLI e `actionlint` não estão disponíveis no ambiente local; não houve validação de execuções reais no GitHub. Nenhuma conclusão depende de histórico de runs ao vivo.

## 1. Estado Git

| Item | Valor |
|---|---|
| Branch local antes da mudança | `main` (divergente: `ahead 1`, `behind 1`) |
| Working tree | Limpo |
| Origem | `https://github.com/efpv/pipeline-cicd.git` |
| Branch de trabalho criada | `feat/catalogo-workflows-reutilizaveis` a partir de `origin/main` |
| Política aplicada | Nenhum commit direto em `main`; PR obrigatório |

A divergência local (`e7b3ee0`) e remota (`4b30e54`) contém o mesmo conteúdo de documentação, mas históricos de merge diferentes. A branch de trabalho foi criada a partir de `origin/main` para não exportar o merge local divergente no PR.

## 2. Estrutura encontrada

```text
.github/
└── workflows/
    ├── ci.yml
    ├── db-maintenance.yml
    ├── deploy.yml
    ├── performance.yml
    ├── pr-deploy.yml
    ├── rollback.yml
    └── seguranca.yml
AGENTS.md
README.md
```

## 3. Workflows existentes

| Workflow | Função atual | Lacuna principal |
|---|---|---|
| `ci.yml` | Testes de frontend Node (`npm ci`, `npm test`) | Não valida lint/build, não detecta Python, não cobre branch/commits |
| `deploy.yml` | Deploy em runner self-hosted | Fora do escopo do catálogo leve; depende de runner próprio |
| `pr-deploy.yml` | Preview por PR em self-hosted | Depende de runner próprio e comentário via `github-script` |
| `rollback.yml` | Reversão para tag anterior em self-hosted | Fora do escopo do catálogo leve |
| `db-maintenance.yml` | Backup PostgreSQL em self-hosted | Fora do escopo do catálogo leve |
| `seguranca.yml` | Trivy genérico | Ponto de partida; ação terceira não fixada por SHA |
| `performance.yml` | Lighthouse CI genérico | Ponto de partida; ação terceira não fixada por SHA |

## 4. Lacunas identificadas

1. Não havia validação de nome de branch nem de Conventional Commits.
2. Não havia criação/atualização automática de PR de `feature/*` para `develop`.
3. Não havia detecção multi-stack (Python, JavaScript, TypeScript) em um único job.
4. Não havia geração de versão candidata (`1.2.0-rc.1`) nem pré-release.
5. Não havia geração de tag SemVer, release final ou changelog.
6. Não havia workflow isolado de versionamento.
7. Não havia templates de PR/Issue.
8. Não havia documentação de branch protection.
9. Workflows existentes não declaravam `permissions` nem `concurrency`.
10.README anterior priorizava workflows self-hosted, em conflito com o requisito ubuntu-latest.

## 5. Decisões derivadas

- Novos workflows são **aditivos**: nenhum workflow existente foi removido ou alterado.
- Release e RC usam `gh release` (CLI nativa do runner) em vez de ações terceiras.
- Versionamento usa Conventional Commits com cálculo determinístico embutido, inspirado no modelo Release Please, para suportar RC sem PR adicional. Detalhe na ADR `docs/adr/adr-0001-versionamento-semver.md`.
- Consumidores devem fixar `@v1`, não `@main`, conforme `AGENTS.md` local. Exemplos `@main` do `tarefa.txt` foram ajustados por precedência de regra local.
- Um único job de qualidade evita matrizes e builds duplicados.
