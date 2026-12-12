---
goal: "Transformar pipeline-cicd em catálogo centralizado de workflows reutilizáveis"
version: "1.0"
date_created: "2026-11-28"
last_updated: "2026-11-28"
owner: "DevOps Engineer"
status: "Completed"
tags: [feature, ci-cd, github-actions, versioning]
---

# Introduction

![Status: Completed](https://img.shields.io/badge/status-Completed-brightgreen)

Plano executável para criar o catálogo de workflows reutilizáveis da conta `efpv`, cobrindo validação de PR, qualidade multi-stack, release candidate, release final e versionamento SemVer.

## 1. Requirements & Constraints

- **REQ-001**: Criar cinco workflows reutilizáveis em `.github/workflows/`.
- **REQ-002**: Validar nome da branch, commits convencionais e criar/atualizar PR para `develop`.
- **REQ-003**: Detectar Python, JavaScript e TypeScript sem matriz de jobs.
- **REQ-004**: Gerar RC, pré-release, release final, tag e changelog.
- **REQ-005**: Criar templates de PR e Issues em português.
- **REQ-006**: Documentar arquitetura, fluxo Git, versionamento, uso e branch protection.
- **SEC-001**: Declarar `permissions` mínimas e não expor segredos em logs.
- **SEC-002**: Evitar ações third-party no caminho de release; usar `gh` CLI nativa.
- **CON-001**: Usar somente `ubuntu-latest` e GitHub Hosted Runners nos novos workflows.
- **CON-002**: Manter compatibilidade aditiva com os sete workflows existentes.
- **CON-003**: Consumidores fixam `@v1`, nunca `@main`, conforme `AGENTS.md` local.
- **GUD-001**: Documentação e comentários em português; identificadores de código em inglês.
- **GUD-002**: Commits seguem Conventional Commits.
- **PAT-001**: Um único job de qualidade para reduzir consumo de minutos.
- **PAT-002**: Publicação de release idempotente via `gh release view` antes de criar/editar.

## 2. Implementation Steps

### Implementation Phase 1

- GOAL-001: Registrar diagnóstico e decisão arquitetural.

| Task | Description | Completed | Date |
|------|-------------|-----------|------|
| TASK-001 | Criar `docs/analise-inicial.md` com estrutura, workflows existentes e lacunas | ✅ | 2026-11-28 |
| TASK-002 | Criar `docs/adr/adr-0001-versionamento-semver.md` comparando Release Please e semantic-release | ✅ | 2026-11-28 |
| TASK-003 | Criar este plano em `plan/feature-catalogo-workflows-1.md` | ✅ | 2026-11-28 |

### Implementation Phase 2

- GOAL-002: Implementar o núcleo de versionamento e qualidade.

| Task | Description | Completed | Date |
|------|-------------|-----------|------|
| TASK-004 | Criar `reusable-versioning.yml` com parser de Conventional Commits e cálculo SemVer | ✅ | 2026-11-28 |
| TASK-005 | Implementar bump major/minor/patch e numeração `rc.N` no workflow de versionamento | ✅ | 2026-11-28 |
| TASK-006 | Expor outputs `version`, `tag`, `bump`, `should_release`, `changelog` e `metadata` | ✅ | 2026-11-28 |
| TASK-007 | Criar `reusable-code-quality.yml` com detecção de `requirements.txt`, `pyproject.toml`, `package.json` e `tsconfig.json` | ✅ | 2026-11-28 |
| TASK-008 | Configurar cache pip/npm e comandos de lint, teste, typecheck e build | ✅ | 2026-11-28 |

### Implementation Phase 3

- GOAL-003: Implementar validação de PR e publicação de releases.

| Task | Description | Completed | Date |
|------|-------------|-----------|------|
| TASK-009 | Criar `reusable-pr-validation.yml` com validação de branch e commits | ✅ | 2026-11-28 |
| TASK-010 | Integrar o quality gate via chamada explícita `efpv/pipeline-cicd/...@v1` ao workflow de qualidade | ✅ | 2026-11-28 |
| TASK-011 | Implementar criação/atualização idempotente de PR via `gh pr list/create/edit` | ✅ | 2026-11-28 |
| TASK-012 | Criar `reusable-release-candidate.yml` publicando pré-release com `gh release` | ✅ | 2026-11-28 |
| TASK-013 | Criar `reusable-release.yml` publicando release final e tag com `gh release` | ✅ | 2026-11-28 |
| TASK-014 | Adicionar `concurrency` para evitar releases paralelos e cancelar validações obsoletas | ✅ | 2026-11-28 |

### Implementation Phase 4

- GOAL-004: Fechar templates, documentação e validação estática.

| Task | Description | Completed | Date |
|------|-------------|-----------|------|
| TASK-015 | Criar templates de PR, bug report e feature request | ✅ | 2026-11-28 |
| TASK-016 | Reescrever `README.md`, criar `docs/branch-protection.md` e `docs/relatorio-final.md` | ✅ | 2026-11-28 |
| TASK-017 | Validar sintaxe YAML de todos os arquivos novos e checar referências locais | ✅ | 2026-11-28 |
| TASK-018 | Revisar `git status` e preparar branch para PR (sem push direto em `main`) | ✅ | 2026-11-28 |

## 3. Alternatives

- **ALT-001**: Usar `googleapis/release-please-action` diretamente. Rejeitado porque o Release PR adiciona um ciclo incompatível com RCs em cada merge em `develop`.
- **ALT-002**: Usar `semantic-release` com plugins Node. Rejeitado pelo custo de instalação e pela superfície de dependências por repositório.
- **ALT-003**: Manter apenas o `ci.yml` existente. Rejeitado por não cobrir Python, validação de branch, releases nem changelog.
- **ALT-004**: Usar runners self-hosted. Rejeitado pelo requisito explícito de GitHub Hosted Runners e baixo custo.

## 4. Dependencies

- **DEP-001**: GitHub Actions em conta/organização `efpv` com permissão para reusable workflows.
- **DEP-002**: GitHub CLI `gh` disponível por padrão nos runners `ubuntu-latest`.
- **DEP-003**: Python 3 e Bash presentes na imagem `ubuntu-latest`.
- **DEP-004**: Tag `@v1` publicada no repositório antes do consumo pelos demais repositórios.

## 5. Files

- **FILE-001**: `.github/workflows/reusable-pr-validation.yml` — validação de branch/commits, quality gate e auto-PR.
- **FILE-002**: `.github/workflows/reusable-code-quality.yml` — detecção de stack, lint, testes, typecheck e build.
- **FILE-003**: `.github/workflows/reusable-release-candidate.yml` — pré-release a partir de `develop`.
- **FILE-004**: `.github/workflows/reusable-release.yml` — release final a partir de `main`.
- **FILE-005**: `.github/workflows/reusable-versioning.yml` — cálculo isolado de versão e changelog.
- **FILE-006**: `.github/pull_request_template.md` — template padrão de PR.
- **FILE-007**: `.github/ISSUE_TEMPLATE/bug_report.md` — template de bug.
- **FILE-008**: `.github/ISSUE_TEMPLATE/feature_request.md` — template de funcionalidade.
- **FILE-009**: `README.md` — documentação principal do catálogo.
- **FILE-010**: `docs/analise-inicial.md` — diagnóstico do estado anterior.
- **FILE-011**: `docs/adr/adr-0001-versionamento-semver.md` — decisão de versionamento.
- **FILE-012**: `docs/branch-protection.md` — configuração recomendada de proteção.
- **FILE-013**: `docs/relatorio-final.md` — entregáveis, riscos, rollback e próximos passos.
- **FILE-014**: `plan/feature-catalogo-workflows-1.md` — este plano.
- **FILE-015**: Workflows legados (`ci.yml`, `deploy.yml`, `pr-deploy.yml`, `rollback.yml`, `db-maintenance.yml`, `seguranca.yml`, `performance.yml`) — preservados sem alteração.

## 6. Testing

- **TEST-001**: Parse YAML de todos os arquivos `.yml` com `yaml.safe_load`.
- **TEST-002**: Verificar que toda referência `efpv/pipeline-cicd/.github/workflows/*.yml@v1` aponta para arquivo existente.
- **TEST-003**: Validar que `on.workflow_call.outputs` referencia `jobs.<id>.outputs` declarados.
- **TEST-004**: Executar o parser de versionamento com tags `v1.2.0` e `v1.3.0-rc.1` em repositório temporário.
- **TEST-005**: Conferir ausência de segredos literais, `pull_request_target` e runners self-hosted nos arquivos novos.
- **TEST-006**: Validar execução real em repositório consumidor após publicar `@v1` (pendente; sem `gh` CLI local).

## 7. Risks & Assumptions

- **RISK-001**: Consumidores que ainda apontam para `@main` receberão as mudanças imediatamente; migração para `@v1` é necessária.
- **RISK-002**: Commits fora do padrão convencional podem impedir release automático; use `force_release` quando necessário.
- **RISK-003**: Como `gh release create` cria a tag no target atual, reexecuções após novos commits no mesmo branch podem atualizar a release existente.
- **RISK-004**: A validação local é estática; o comportamento real depende de permissões do repositório consumidor.
- **ASSUMPTION-001**: Todos os repositórios consumidores seguem `main`, `develop`, `feature/*`, `bugfix/*` e `hotfix/*`.
- **ASSUMPTION-002**: O token `GITHUB_TOKEN` do consumidor tem permissão para `contents: write` e `pull-requests: write`.
- **ASSUMPTION-003**: Não há forks externos enviando código para os repositórios consumidores.

## 8. Related Specifications / Further Reading

- [Análise Inicial](../docs/analise-inicial.md)
- [ADR-0001](../docs/adr/adr-0001-versionamento-semver.md)
- [Branch Protection](../docs/branch-protection.md)
- [Relatório Final](../docs/relatorio-final.md)
- [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)
- [Semantic Versioning](https://semver.org/)
- [Reusing workflows](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows)
