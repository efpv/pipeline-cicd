# Configuração Recomendada de Branch Protection

Aplicável a todos os repositórios consumidores da conta `efpv`.

## Visão geral

| Branch | PR obrigatório | Aprovação | Checks obrigatórios | Push direto | Force push |
|---|---:|---:|---:|---:|---:|
| `main` | Sim | 1 revisor | `Validar branch e commits`, `Quality gate` | Não | Não |
| `develop` | Sim | Não obrigatório | `Validar branch e commits`, `Quality gate` | Não | Não |

`main` representa produção e só recebe merge vindo de `develop`. `develop` aceita `feature/*`, `bugfix/*` e `hotfix/*` após validação automatizada.

## GitHub Rulesets (recomendado)

Em **Settings → Rules → Rulesets**, crie um ruleset para cada branch:

1. **Target branches**: `main` e `develop` (rulesets separados).
2. **Require a pull request before merging**: habilitado.
3. **Required approvals**: `1` em `main`; `0` em `develop`.
4. **Dismiss stale pull request approvals when new commits are pushed**: habilitado em `main`.
5. **Require status checks to pass before merging**: habilitado.
   - Marcar `Validar branch e commits`
   - Marcar `Quality gate`
   - Marcar `Calcular versão` quando o workflow de release for usado como check
6. **Require branches to be up to date before merging**: habilitado.
7. **Block force pushes** e **Block deletions**: habilitados.
8. **Require signed commits**: opcional; habilitar se a conta supersortar chaves.

> Checks só aparecem na lista depois de uma execução real no branch. Faça um PR de teste antes de marcar os nomes.

## Permissões necessárias nos consumidores

Para que os workflows reutilizáveis consigam criar PR e publicar release, o repositório consumidor deve permitir:

```yaml
permissions:
  contents: write        # criar tag e release
  pull-requests: write   # criar/editar PR automático
```

O workflow `reusable-code-quality.yml` solicita apenas `contents: read`. O GitHub nunca permite que um chamado eleve permissões além do chamador.

## Via `gh` CLI (após instalação local)

```bash
# main
gh api -X POST repos/efpv/REPO/branches/main/protection \
  -F required_status_checks.strict=true \
  -F required_status_checks.contexts[]='Validar branch e commits' \
  -F required_status_checks.contexts[]='Quality gate' \
  -F enforce_admins=true \
  -F required_pull_request_reviews.required_approving_review_count=1 \
  -F required_pull_request_reviews.dismiss_stale_reviews=true \
  -F restrictions=null \
  -F allow_force_pushes=false \
  -F allow_deletions=false

# develop
gh api -X POST repos/efpv/REPO/branches/develop/protection \
  -F required_status_checks.strict=true \
  -F required_status_checks.contexts[]='Validar branch e commits' \
  -F required_status_checks.contexts[]='Quality gate' \
  -F enforce_admins=true \
  -F required_pull_request_reviews.required_approving_review_count=0 \
  -F restrictions=null \
  -F allow_force_pushes=false \
  -F allow_deletions=false
```

Substitua `REPO` pelo nome do repositório consumidor.

## Segurança complementar

- Habilitar **Secret scanning** e **Push protection** no nível da organização.
- Habilitar **Dependabot** para `github-actions` e para as linguagens usadas.
- Restringir actions permitidas a `actions/*` e `efpv/pipeline-cicd`.
- Não usar runners self-hosted em repositórios públicos; os workflows deste catálogo usam somente `ubuntu-latest`.
