# pipeline-cicd

Catálogo centralizado de **workflows reutilizáveis** do GitHub Actions para os repositórios da conta `efpv`.

Cada repositório consome os workflows por `workflow_call`. Não é necessário copiar YAML de CI para cada projeto.

> [!IMPORTANT]
> Consumidores devem fixar uma tag de versão (`@v1`), nunca `@main`. Esta regra vem de [`AGENTS.md`](./AGENTS.md) e prevalece sobre os exemplos com `@main` presentes em `tarefa.txt`. Publicar `v1` é pré-requisito para o consumo estável.

> [!NOTE]
> `efpv/pipeline-cicd` é **público**. Repositório público não consegue chamar reusable workflow de repositório privado. O catálogo não contém segredos nem credenciais.

## Arquitetura

```text
.github/
├── workflows/
│   ├── reusable-pr-validation.yml      # branch, commits, quality gate, auto-PR
│   ├── reusable-code-quality.yml       # detecção de stack + lint/test/build
│   ├── reusable-release-candidate.yml  # 1.2.0-rc.N + pré-release
│   ├── reusable-release.yml            # v1.2.0 + release final
│   ├── reusable-versioning.yml         # cálculo isolado de SemVer
│   ├── ci.yml                          # legado: testes de frontend
│   ├── deploy.yml                      # legado: deploy self-hosted
│   ├── pr-deploy.yml                   # legado: preview self-hosted
│   ├── rollback.yml                    # legado: rollback self-hosted
│   ├── db-maintenance.yml              # legado: backup self-hosted
│   ├── seguranca.yml                   # legado: Trivy
│   └── performance.yml                 # legado: Lighthouse
├── ISSUE_TEMPLATE/
│   ├── bug_report.md
│   └── feature_request.md
└── pull_request_template.md

docs/
├── analise-inicial.md
├── branch-protection.md
├── relatorio-final.md
└── adr/
    └── adr-0001-versionamento-semver.md

plan/
└── feature-catalogo-workflows-1.md
```

Os workflows novos usam somente `ubuntu-latest`. Os workflows legados dependem de runners self-hosted e foram preservados por compatibilidade; não fazem parte do catálogo leve.

## Fluxo Git

```mermaid
flowchart LR
    D[develop] --> F[feature/* · bugfix/* · hotfix/*]
    F -->|push: valida branch, commits, lint, testes, build| PR[PR automatico → develop]
    PR -->|aprovacao humana| D
    D -->|push: calcula 1.2.0-rc.N| RC[Pre-release]
    D -->|merge| M[main]
    M -->|push: calcula v1.2.0| R[Release final + tag + changelog]
```

Branches aceitas: `main`, `develop`, `feature/*`, `bugfix/*`, `hotfix/*`.

Regras de proteção recomendadas: [`docs/branch-protection.md`](./docs/branch-protection.md).

## Workflows do catálogo

| Workflow | Responsabilidade | Permissão mínima do consumidor |
|---|---|---|
| `reusable-pr-validation.yml` | Valida nome da branch, Conventional Commits, executa quality gate e cria/atualiza PR | `contents: read`, `pull-requests: write` |
| `reusable-code-quality.yml` | Detecta `requirements.txt`, `pyproject.toml`, `package.json`, `tsconfig.json`; roda lint, testes, typecheck e build | `contents: read` |
| `reusable-release-candidate.yml` | Gera versão candidata, changelog preliminar e pré-release em `develop` | `contents: write` |
| `reusable-release.yml` | Gera versão final, tag, release e changelog em `main` | `contents: write` |
| `reusable-versioning.yml` | Determina próxima versão, aplica SemVer e expõe metadata | `contents: read` |

### Chamadas internas

`reusable-pr-validation.yml` chama `reusable-code-quality.yml`, e os workflows de release chamam `reusable-versioning.yml`, usando `efpv/pipeline-cicd/.github/workflows/...@v1`.

> [!WARNING]
> Não usar `$/.github/workflows/...` em chamadas aninhadas. Em workflow chamado por outro repositório, `$/` resolve para o repositório do **caller raiz**, não para o catálogo. O GitHub reporta `--> "./.github/workflows/reusable-code-quality.yml" : workflow was not found`. Referência explícita com `owner/repo@ref` é obrigatória.

## Estratégia de versão

- Contrato de entrada: **Conventional Commits**.
- Prefixo comparado sem diferenciar maiúsculas (`Fix:` ≅ `fix:`); commits `merge:`/`Merge ...` são ignorados na validação.
- `BREAKING CHANGE` ou `!:` → `major`.
- `feat:` → `minor`.
- `fix:`, `perf:`, `refactor:` → `patch`.
- `docs:`, `test:`, `ci:`, `chore:`, `style:`, `build:` → não geram bump.
- `develop` publica `vX.Y.Z-rc.N`, incrementando `N` a cada push sem nova tag estável.
- `main` publica `vX.Y.Z` com tag e GitHub Release.
- Publicação é idempotente: `gh release view` decide entre `create` e `edit`.

Decisão completa e alternativas avaliadas: [`docs/adr/adr-0001-versionamento-semver.md`](./docs/adr/adr-0001-versionamento-semver.md).

Resumo: Release Please foi usado como referência conceitual, mas seu modelo de Release PR adiciona um ciclo incompatível com RCs em todo merge em `develop`. semantic-release foi descartado pelo custo de plugins Node. A implementação nativa em `reusable-versioning.yml` mantém a semântica com menos dependências.

## Como consumir

### 1. Validação de PR e feature

`.github/workflows/pr-validation.yml` no repositório consumidor:

```yaml
name: Validação de PR
on:
  push:
    branches: [feature/**, bugfix/**, hotfix/**]
  pull_request:
    branches: [develop, main]

permissions:
  contents: read
  pull-requests: write

jobs:
  validate:
    uses: efpv/pipeline-cicd/.github/workflows/reusable-pr-validation.yml@v1
    with:
      base_branch: develop
      working_directory: .
```

No `push` de feature, o PR para `develop` é criado ou atualizado automaticamente. No evento `pull_request`, o auto-PR é ignorado e os checks falhantes bloqueiam o merge. A sincronização usa a REST API com `curl` e `GITHUB_TOKEN`, sem depender de inferência de repositório do `gh`. Cache de pip/npm respeita `working_directory`.

Para manter ferramentas já existentes no repositório, sobrescreva os comandos no caller:

```yaml
with:
  base_branch: develop
  python_lint_command: "black --check app/ && isort --check-only app/ && flake8 app/ --max-line-length=100"
  node_test_command: "npm test -- --run"
```

Comando vazio desativa aquela etapa.

> [!IMPORTANT]
> Auto-PR exige `Allow GitHub Actions to create and approve pull requests` no repositório consumidor. Habilite com:
>
> ```text
> PUT /repos/{owner}/{repo}/actions/permissions/workflow
> {"default_workflow_permissions":"write","can_approve_pull_request_reviews":true}
> ```
>
> PRs criados por `github-actions[bot]` podem gerar uma execução `pull_request` em `action_required`; aprove-a uma vez na UI ou via `POST /actions/runs/{id}/approve`.


### 2. Release candidate

`.github/workflows/release-candidate.yml`:

```yaml
name: Release Candidate
on:
  push:
    branches: [develop]

permissions:
  contents: write

jobs:
  candidate:
    uses: efpv/pipeline-cicd/.github/workflows/reusable-release-candidate.yml@v1
```

### 3. Release final

`.github/workflows/release.yml`:

```yaml
name: Release
on:
  push:
    branches: [main]

permissions:
  contents: write

jobs:
  release:
    uses: efpv/pipeline-cicd/.github/workflows/reusable-release.yml@v1
```

O push em `main` deve ocorrer somente por merge de `develop`, protegido por PR e aprovação.

### 4. Qualidade isolada

```yaml
name: Qualidade
on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  quality:
    uses: efpv/pipeline-cicd/.github/workflows/reusable-code-quality.yml@v1
    with:
      working_directory: ./frontend
```

## Publicação de nova versão do catálogo

1. Mesclar a mudança em `main` por PR.
2. Validar o release gerado automaticamente.
3. Criar tag de catálogo:

```bash
git tag v1.0.0
git push origin v1.0.0
git push origin v1:refs/tags/v1
```

4. Atualizar consumidores de `@v1` apenas quando a mudança for compatível. Mudanças incompatíveis exigem `@v2`.

## Custo e eficiência

- Um único runner por validação; sem matrizes de versões ou sistemas operacionais.
- Cache de dependências com chaves baseadas em lockfile.
- `concurrency` cancela validações obsoletas da mesma branch/PR.
- `concurrency` serializa releases para evitar races.
- Nenhuma action third-party nos novos workflows; `gh`, Python e Bash já estão no runner.
- Nenhum runner self-hosted nos workflows do catálogo.

## Diagnóstico: `workflow was not found`

Erro típico ao validar um caller:

```text
error parsing called workflow
".github/workflows/release.yml"
-> "efpv/pipeline-cicd/.github/workflows/reusable-release.yml@v1"
: workflow was not found.
```

Causa: `efpv` é conta **user**, não organization. Com o catálogo privado e `access_level: none`/`user`, apenas repositórios privados da mesma conta conseguiam chamar os workflows; consumidores públicos falhavam na resolução.

Correção aplicada:
1. Confirmar que a tag e o arquivo existem: `git cat-file -e v1:.github/workflows/reusable-release.yml`.
2. Ajustar `Settings → Actions → General → Access` para `Accessible from repositories owned by 'efpv'` (`access_level: user`) — necessário para consumidores privados.
3. Tornar `efpv/pipeline-cicd` público — necessário para `analise-de-ativos`, `news-intelligence-hub` e `plataformaDeCursos` (públicos).
4. Verificar sem autenticação: `GET https://api.github.com/repos/efpv/pipeline-cicd` e leitura de `reusable-release.yml@v1`.

`actionlint` não detecta esse problema: a sintaxe está correta; a falha é de acesso/resolução no lado do GitHub.

## Segurança

- `permissions` explícitas e mínimas em todos os workflows novos.
- Dados de branch e commit passados por `env`, nunca interpolados diretamente em `run`.
- Outputs multilinha escritos com delimitador aleatório.
- `persist-credentials: false` quando o job não precisa de credenciais Git.
- `gh release` usa `github.token` do repositório consumidor; nenhum segredo é impresso.
- Habilitar secret scanning e push protection na organização.

## Documentação adicional

- [Análise inicial](./docs/analise-inicial.md)
- [Plano de implementação](./plan/feature-catalogo-workflows-1.md)
- [Branch protection](./docs/branch-protection.md)
- [Relatório final](./docs/relatorio-final.md)
- [ADR de versionamento](./docs/adr/adr-0001-versionamento-semver.md)

## Skills aplicadas

| Skill | Uso nesta entrega |
|---|---|
| `github-actions-efficiency` | Auditoria de triggers, cache, concurrency e eliminação de matrizes |
| `github-actions-hardening` | `permissions` mínimas, `env` para dados não confiáveis, sem `pull_request_target` |
| `devops-rollout-plan` | Riscos, verificação, rollback e próximos passos no relatório final |
| `create-implementation-plan` | Plano determinístico em `plan/feature-catalogo-workflows-1.md` |
| `create-architectural-decision-record` | ADR de escolha de versionamento |
| `conventional-commit` | Contrato de commits e mensagem da entrega |
| `secret-scanning` | Revisão de exposição zero e recomendação de push protection |
| `create-readme` / `documentation-writer` | Estruturação deste README e docs em português |
| `caveman` | Comunicação concisa e execução silenciosa |
