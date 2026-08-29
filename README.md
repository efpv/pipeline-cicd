# pipeline-cicd

Esteira de CI/CD reutilizável para projetos baseados na arquitetura
FastAPI + PostgreSQL + Vite/React (PWA) + Docker + Traefik/Cloudflare Tunnel.

Cada projeto **não copia** esses workflows — ele os **chama** via
`workflow_call`, apontando para uma tag deste repositório (ex: `@v1`).
Quando este repositório evolui, os projetos que apontam para a mesma
tag recebem a melhoria automaticamente no próximo push.

## Versionamento

Sempre publique mudanças com uma tag semântica antes de considerar
"pronto para uso":

```bash
git tag v1.0.0
git push origin v1.0.0
```

Projetos consumidores devem apontar para uma tag (`@v1.0.0` ou `@v1`),
nunca para `@main`, para não quebrar de surpresa quando você fizer
uma mudança incompatível aqui.

## Pré-requisito: runner self-hosted a nível de organização

Os workflows que usam `runner_label: self-hosted` (deploy, rollback,
pr-deploy, db-maintenance) precisam de um runner registrado em
**Settings da organização → Actions → Runners** (não no repositório
individual), para que qualquer projeto da organização consiga usá-lo.

---

## Como consumir cada workflow

### 1. CI (testes de frontend)

`.github/workflows/00-ci.yml` no projeto:

```yaml
name: CI
on:
  pull_request:
    branches: [develop, main]

jobs:
  test:
    uses: efpv/pipeline-cicd/.github/workflows/ci.yml@v1
    with:
      working_directory: "./frontend"
      node_version: "22"
```

### 2. Deploy (develop ou main)

`.github/workflows/02-deploy-develop.yml`:

```yaml
name: Deploy Develop
on:
  push:
    branches: [develop]

jobs:
  deploy:
    uses: efpv/pipeline-cicd/.github/workflows/deploy.yml@v1
    with:
      project_dir: /opt/gestao_festas
      git_ref: develop
      compose_file: docker-compose.dev.yml
      health_url: http://localhost:8000/health/
```

`.github/workflows/03-release-deploy-main.yml` (mesmo workflow, inputs diferentes):

```yaml
name: Release Deploy Main
on:
  push:
    branches: [main]

jobs:
  deploy:
    uses: efpv/pipeline-cicd/.github/workflows/deploy.yml@v1
    with:
      project_dir: /opt/gestao_festas
      git_ref: main
      compose_file: docker-compose.prod.yml
      health_url: http://localhost:8000/health/
```

### 3. PR Preview Deploy

`.github/workflows/01-pr-deploy.yml`:

```yaml
name: PR Deploy
on:
  pull_request:
    branches: [develop]

jobs:
  preview:
    uses: efpv/pipeline-cicd/.github/workflows/pr-deploy.yml@v1
    with:
      project_dir: /opt/gestao_festas
      base_port: 9000
    secrets:
      github_token: ${{ secrets.GITHUB_TOKEN }}
```

### 4. Rollback

`.github/workflows/04-rollback-main.yml`:

```yaml
name: Rollback Main
on:
  workflow_dispatch:

jobs:
  rollback:
    uses: efpv/pipeline-cicd/.github/workflows/rollback.yml@v1
    with:
      project_dir: /opt/gestao_festas
      compose_file: docker-compose.prod.yml
      health_url: http://localhost:8000/health/
```

### 5. Manutenção de banco (backup agendado)

`.github/workflows/05-db-maintenance.yml`:

```yaml
name: DB Maintenance
on:
  schedule:
    - cron: "0 3 * * *" # todo dia às 3h

jobs:
  backup:
    uses: efpv/pipeline-cicd/.github/workflows/db-maintenance.yml@v1
    with:
      db_container: gestao_festas_db
      db_user: gestao_festas
      db_name: gestao_festas
```

### 6. Segurança (scan de imagem) — ponto de partida

`.github/workflows/06-seguranca.yml`:

```yaml
name: Security Scan
on:
  push:
    branches: [main]

jobs:
  scan:
    uses: efpv/pipeline-cicd/.github/workflows/seguranca.yml@v1
    with:
      image_name: gestao_festas_api:latest
```

### 7. Performance — ponto de partida

`.github/workflows/07-performance.yml`:

```yaml
name: Performance Check
on:
  push:
    branches: [main]

jobs:
  lighthouse:
    uses: efpv/pipeline-cicd/.github/workflows/performance.yml@v1
    with:
      target_url: https://seudominio.com
```

---

## Nota sobre `seguranca.yml` e `performance.yml`

Esses dois foram criados como pontos de partida genéricos (Trivy para
scan de imagem, Lighthouse CI para performance de frontend), já que
o conteúdo exato dos seus workflows atuais com esses nomes não estava
disponível para replicar fielmente. Ajuste os thresholds, ferramentas
e critérios de falha conforme a necessidade real de cada projeto antes
de confiar neles em produção.
