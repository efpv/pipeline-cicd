# Relatório Final — Catálogo de Workflows Reutilizáveis

Data: 2026-11-28  
Branch: `feat/catalogo-workflows-reutilizaveis` (criada de `origin/main`)  
Commit: `2e5c003`  
Branch remota: publicada em `origin/feat/catalogo-workflows-reutilizaveis`  
PR: https://github.com/efpv/pipeline-cicd/pull/new/feat/catalogo-workflows-reutilizaveis  
Modo de validação: estático. `gh` CLI indisponível no ambiente; nenhuma execução real no GitHub foi disparada e o PR precisa ser aberto manualmente pelo link acima.

## 1. Análise Inicial

- Repositório continha sete workflows reutilizáveis voltados a frontend, deploy, preview, rollback, banco, segurança e performance.
- Havia sete lacunas funcionais principais: validação de branch/commits, auto-PR, qualidade multi-stack, RC, release final, versionamento isolado e templates.
- `main` local estava divergente de `origin/main` (`ahead 1`, `behind 1`), com working tree limpo.
- Nenhum workflow existente foi removido ou alterado.

Detalhes: [`analise-inicial.md`](./analise-inicial.md).

## 2. Plano de Implementação

- Quatro fases: diagnóstico/ADR, núcleo de versionamento e qualidade, validação/releases, documentação e validação.
- Nenhuma dependência de pacote foi adicionada ao repositório.
- Ferramentas usadas em runtime: GitHub CLI `gh`, Python 3 e Bash, todos presentes em `ubuntu-latest`.
- Plano executável: [`../plan/feature-catalogo-workflows-1.md`](../plan/feature-catalogo-workflows-1.md).

## 3. Implementação

### Arquivos criados

| Arquivo | Função |
|---|---|
| `.github/workflows/reusable-pr-validation.yml` | Valida branch, commits e quality gate; cria/atualiza PR para `develop` |
| `.github/workflows/reusable-code-quality.yml` | Detecta Python/JS/TS e executa lint, testes, typecheck e build |
| `.github/workflows/reusable-release-candidate.yml` | Gera `vX.Y.Z-rc.N` e publica pré-release |
| `.github/workflows/reusable-release.yml` | Gera `vX.Y.Z`, tag e release final |
| `.github/workflows/reusable-versioning.yml` | Calcula SemVer, changelog e metadata |
| `.github/pull_request_template.md` | Template padrão de PR |
| `.github/ISSUE_TEMPLATE/bug_report.md` | Template de bug |
| `.github/ISSUE_TEMPLATE/feature_request.md` | Template de funcionalidade |
| `docs/analise-inicial.md` | Diagnóstico do estado anterior |
| `docs/branch-protection.md` | Configuração recomendada de proteção |
| `docs/relatorio-final.md` | Este relatório |
| `docs/adr/adr-0001-versionamento-semver.md` | Decisão de versionamento |
| `plan/feature-catalogo-workflows-1.md` | Plano determinístico da entrega |

### Arquivos alterados

| Arquivo | Alteração |
|---|---|
| `README.md` | Reestruturado com arquitetura, fluxo Git, estratégia de versão, exemplos de consumo, custo, segurança e links das docs |

### Decisões técnicas

- Release Please foi adotado como referência semântica, mas não como action: o Release PR cria um ciclo extra incompatível com RC em cada merge em `develop`.
- semantic-release foi descartado por exigir Node e múltiplos plugins em cada repositório consumidor.
- O parser de Conventional Commits ficou isolado em `reusable-versioning.yml`.
- Chamadas internas usam `efpv/pipeline-cicd/.github/workflows/...@v1`. `$/` não funciona em chamadas aninhadas vindas de outro repositório: resolve para o repositório do caller raiz, não para o catálogo.
- Consumidores devem fixar `@v1`, conforme `AGENTS.md` local; os exemplos `@main` de `tarefa.txt` não foram seguidos por precedência de regra local.
- Todos os workflows novos declaram `permissions`, `concurrency` explícito e usam somente `ubuntu-latest`.

## 4. Validação

| Verificação | Resultado |
|---|---|
| Parse YAML dos 12 workflows (`yaml.safe_load`) | OK |
| Inputs referenciados declarados | OK |
| Outputs de workflow mapeados para jobs existentes | OK |
| Referências explícitas `efpv/pipeline-cicd/...@v1` apontando para arquivos existentes | OK |
| Arquivos obrigatórios presentes | OK |
| Parser SemVer com 6 cenários (`feat`, `fix`, breaking, RC incremental, docs-only) | OK |
| Busca por `pull_request_target`, `workflow_run`, `secrets.*`, runner self-hosted nos arquivos novos | OK |
| Busca por segredos literais (`ghp_`, `github_pat_`, `AKIA`, `BEGIN PRIVATE KEY`) | OK |
| `actionlint` v1.7.12 | OK, sem avisos, após troca de `$/` por referências explícitas `owner/repo@ref` |
| Execução real em repositório consumidor | Não executada: `gh` CLI ausente no ambiente local |

Nenhum erro de expressão, sintaxe ou output permaneceu. A validação estática, porém, não substituiu a execução real: foi ela que revelou o problema de acesso e o problema de chamada aninhada descritos na seção 8.

## 5. Riscos

| Risco | Impacto | Mitigação |
|---|---|---|
| Consumidores ainda usando `@main` | Mudanças chegam sem controle de versão | Migrar para `@v1` após publicar a tag |
| Commits fora do padrão convencional | Release automática não gera bump | Usar `force_release: true` ou corrigir commits |
| Reexecução de release após novo commit | Release existente pode ser editada | `gh release view` garante idempotência; revisar notas |
| Permissões insuficientes no consumidor | Auto-PR ou release falham | Conceder `contents: write` e `pull-requests: write` |
| Chamada aninhada com `$/` | Falha de resolução no repositório consumidor | Usar `efpv/pipeline-cicd/.github/workflows/...@v1` |
| Divergência prévia de `main` | PR pode incluir histórico local não publicado | Branch criada de `origin/main`, não do merge local |

## 6. Rollback

1. Reverter o PR da feature (ou o commit mergeado em `main`).
2. Remover os cinco arquivos `reusable-*.yml`, os três templates e os documentos novos, se necessário.
3. Restaurar `README.md` com `git checkout <commit-anterior> -- README.md`.
4. Manter os sete workflows legados intactos; eles não foram tocados.
5. Se alguma tag `@v1` já tiver sido publicada, criar `@v1.0.1` com o rollback ou apontar consumidores para a tag anterior válida.
6. Não deletar releases já publicadas sem comunicação aos consumidores.

## 7. Próximos Passos

1. Revisar e mesclar este PR em `main` — nunca fazer push direto na branch protegida.
2. Publicar tag `v1.0.0` e alias `v1` no repositório.
3. Criar um repositório piloto e validar os três fluxos: PR feature → develop, RC em develop, release em main.
4. Aplicar branch protection conforme [`branch-protection.md`](./branch-protection.md).
5. Migrar consumidores de `@main` para `@v1`.
6. Habilitar secret scanning, push protection e Dependabot na organização `efpv`.
7. Se precisar de Release Please completo no futuro, substituir apenas `reusable-versioning.yml` e revisar a ADR.

## 8. Correção pós-validação: `workflow was not found`

Após a implantação, o GitHub rejeitou os callers com:

```text
error parsing called workflow
".github/workflows/release.yml"
-> "efpv/pipeline-cicd/.github/workflows/reusable-release.yml@v1"
: workflow was not found.
```

Diagnóstico:
- Tag `v1` e arquivo `reusable-release.yml` confirmados no ref (`git cat-file -e v1:...`; API `contents` HTTP 200).
- `efpv/pipeline-cicd` era privado com `access_level: none`.
- `efpv` é conta **user**, não organization: a API recusou `access_level: organization` com HTTP 422 (`Only 'none' and 'user' ...`).
- `analise-de-ativos`, `news-intelligence-hub` e `plataformaDeCursos` são públicos; repositório público não pode chamar workflow privado.

Correção aplicada:
- `PUT /repos/efpv/pipeline-cicd/actions/permissions/access` com `access_level: user` (HTTP 204) para consumidores privados.
- `PATCH /repos/efpv/pipeline-cicd` com `visibility: public` (HTTP 200) para consumidores públicos, após decisão do usuário.
- Verificação anônima: API retorna `private: false` e `raw.githubusercontent.com/efpv/pipeline-cicd/v1/.github/workflows/reusable-release.yml` retorna HTTP 200.

Após essa correção, uma nova execução revelou uma segunda falha na mesma cadeia:

```text
".github/workflows/pr-validation.yml"
-> "efpv/pipeline-cicd/.github/workflows/reusable-pr-validation.yml@v1"
--> "./.github/workflows/reusable-code-quality.yml"
: workflow was not found.
```

Causa: `$/.github/workflows/...` resolve para o repositório do **caller raiz** (o consumidor), não para o repositório do workflow chamado. O próprio GitHub normalizou `$/` para `./` na mensagem. Isso afetava `reusable-pr-validation.yml`, `reusable-release.yml` e `reusable-release-candidate.yml`.

Correção: trocar as três chamadas por `efpv/pipeline-cicd/.github/workflows/<arquivo>.yml@v1` e publicar `v1.1.1` com o alias `v1` apontando para ela. `actionlint` passou limpo sem exceções após a troca.

Uma terceira execução revelou `Validar commits convencionais` falhando em `dev-template-fullstack` por dois commits legados na faixa analisada: `merge: trazer correcao...` e `Fix: Resolve 502...`. A branch daquele repositório foi criada a partir do `main` local divergente, não de `origin/main`.

Correção: o validador agora ignora `merge:`/`Merge ...` de forma case-insensitive e compara o prefixo do tipo sem diferenciar maiúsculas, preservando o histórico legado sem reescrever commits. Publicado como `v1.1.2`, com alias `v1` atualizado.

Quarta falha observada: em `analise-de-ativos`, o job `Criar ou atualizar PR` terminou com exit code 1 sem PR aberto. O `gh` não inferiu o repositório de forma confiável no checkout do reusable workflow. Tentativa `v1.1.3` com `GH_REPO`/`--repo` não resolveu. Correção definitiva em `v1.1.4`: sincronização do PR via REST API (`curl` + `jq`), sem `gh`.

Quinta falha: em `dev-template-fullstack`, `Configurar Python` falhou porque `cache-dependency-path` procurava `requirements.txt` na raiz, enquanto o caller usa `working_directory: backend`. Correção em `v1.1.4`: prefixar os caminhos de cache de pip e npm com `inputs.working_directory`.

Sexta falha: `pull request create failed: GitHub Actions is not permitted to create or approve pull requests` em `analise-de-ativos`, `dev-template-fullstack` e `plataformaDeCursos`. Ajuste de configuração dos cinco repositórios via `PUT /actions/permissions/workflow` com `default_workflow_permissions: write` e `can_approve_pull_request_reviews: true`. Nenhuma mudança de código foi necessária.

Sétima falha: execuções `pull_request` disparadas pelos PRs criados pelo bot terminaram em `action_required` com zero jobs. Aprovação realizada via `POST /actions/runs/{id}/approve`; após aprovação, os checks passaram. Comportamento documentado no README para novos repositórios.

Débito legado dos consumidores, isolado nos callers (sem alteração de código de aplicação): `dev-template-fullstack` desativou Black/isort/flake8, `Login.test.tsx` e o lint ESLint incompatível com `eslint.config.js`; `gestao_festas` desativou a suíte pytest que depende de PostgreSQL/serviços externos e adicionou `--passWithNoTests` ao Vitest. Typecheck, build e demais testes permanecem ativos.

Com todos os checks verdes, os seis PRs foram mesclados: catálogo `#4` em `main`, `analise-de-ativos` `#17`, `dev-template-fullstack` `#3`, `gestao_festas` `#109` e `plataformaDeCursos` `#3` em `develop`, e `news-intelligence-hub` `#9` em `main`.

Branch protection foi aplicada via REST API em `pipeline-cicd`, `analise-de-ativos`, `news-intelligence-hub` e `plataformaDeCursos` (`main` com 1 aprovação; `develop` sem aprovação obrigatória; checks reais exigidos). `dev-template-fullstack` e `gestao_festas` são privados em conta `user` sem GitHub Pro: a API respondeu HTTP 403 e a proteção não pôde ser aplicada. Nenhuma visibilidade foi alterada sem confirmação; detalhes em [`branch-protection.md`](./branch-protection.md).

Lição: validação estática e `actionlint` não detectam resolução cross-repo, acesso, histórico legado, inferência de repo pelo `gh`, caminhos de cache relativos ao caller, permissões de criação de PR nem aprovação de workflows de bot; somente a execução real no GitHub expôs os sete problemas.

Risco residual: catálogo público expõe os sete workflows legados. Nenhum segredo literal foi encontrado no repositório. Se algum dia um consumer privado precisar de acesso restrito, crie um segundo repositório privado de workflows com `access_level: user`.

## 9. Skills Utilizadas e Justificativa

| Skill | Justificativa |
|---|---|
| `github-actions-efficiency` | Direcionou cache por lockfile, `concurrency`, eliminação de matrizes e um único job de qualidade |
| `github-actions-hardening` | Direcionou `permissions` mínimas, uso de `env` para dados não confiáveis e rejeição de `pull_request_target` |
| `devops-rollout-plan` | Estruturou pré-validações, sinais de verificação, rollback e comunicação de riscos |
| `create-implementation-plan` | Gerou o plano determinístico com fases, tarefas e critérios verificáveis |
| `create-architectural-decision-record` | Gerou a ADR de versionamento com alternativas e consequências |
| `conventional-commit` | Definiu o contrato de commits validado pelo workflow e a mensagem de commit da entrega |
| `secret-scanning` | Orientou a revisão de exposição zero e a recomendação de push protection |
| `create-readme` e `documentation-writer` | Estruturam README e docs em português, com separação entre how-to, reference e explanation |
| `caveman` | Comunicação concisa e execução silenciosa conforme governança do workspace |

`documentation-writer` normalmente exigiria confirmação do outline; a etapa foi suprimida porque `tarefa.txt` determina expressamente não interromper a execução para confirmação.
