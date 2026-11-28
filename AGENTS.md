# AGENTS.md — Instruções Locais (Pipeline CI/CD Reutilizável)

> Contexto específico do repositório **Pipeline CI/CD**. Leia este documento juntamente com as regras globais do workspace em [`../../AGENTS.md`](file:///C:/Users/Erick/OneDrive/Documentos/ai-workspace/AGENTS.md).

---

## 1. Governança e Comunicação Global

Este projeto segue integralmente as regras do workspace central:
- **Comunicação**: Modo **`caveman ultra`** e **Execução Silenciosa** obrigatórios conforme definido no [`../../AGENTS.md`](file:///C:/Users/Erick/OneDrive/Documentos/ai-workspace/AGENTS.md).
- **Pre-flight**: Verifique `git status --short --branch` antes de qualquer alteração.
- **Convenções**:
  - DevOps e Pipelines: [`../../rules/devops-containers.md`](file:///C:/Users/Erick/OneDrive/Documentos/ai-workspace/rules/devops-containers.md) e [`../../rules/general.md`](file:///C:/Users/Erick/OneDrive/Documentos/ai-workspace/rules/general.md).

---

## 2. Visão Geral da Arquitetura & Domínio

Esteira de CI/CD centralizada e reutilizável consumida por múltiplos projetos via GitHub Actions (`workflow_call`):
- **Workflows (`.github/workflows/`)**:
  - `00-ci.yml`: Validação de frontend, testes e lint.
  - Deploy, rollback, maintenance e containers.
- **Padrão de Versionamento Semântico**:
  - Cada release deve ser publicada com tag semântica (ex: `v1.0.0` ou `v1`).
  - Projetos consumidores sempre fixam tags (`@v1`), **nunca `@main`**, para evitar quebras involuntárias em produção.
- **Compatibilidade Reversa Obrigatória**: Mudanças em `inputs`, `outputs` ou `secrets` devem ser aditivas com defaults seguros.
