---
title: "ADR-0001: Estratégia de versionamento SemVer para o catálogo"
status: "Accepted"
date: "2026-11-28"
authors: "DevOps Engineer / Agente de automação"
tags: ["architecture", "ci-cd", "versioning", "releases"]
supersedes: ""
superseded_by: ""
---

# ADR-0001: Estratégia de versionamento SemVer para o catálogo

## Status

**Accepted**

## Context

- **CTX-001**: O repositório `pipeline-cicd` passa a servir 10 a 20 repositórios pessoais da conta `efpv` com stacks Python, JavaScript, TypeScript e Apex.
- **CTX-002**: O fluxo exigido é `feature/* -> develop -> main`, com pré-release em `develop` e release final em `main`.
- **CTX-003**: É necessário suportar versões candidatas incrementais (`1.2.0-rc.1`, `1.2.0-rc.2`) sem criar PRs adicionais.
- **CTX-004**: O padrão deve usar GitHub Hosted Runners, evitar ferramentas pagas e minimizar minutos de Actions.
- **CTX-005**: `AGENTS.md` local exige fixação por tag (`@v1`) nos consumidores e compatibilidade aditiva de `inputs`, `outputs` e `secrets`.

## Decision

- **DEC-001**: Adotar **Conventional Commits** como contrato de entrada para o cálculo SemVer.
- **DEC-002**: Usar o **modelo Release Please** (commits convencionais, changelog automático e bump determinístico) como referência conceitual.
- **DEC-003**: Implementar o cálculo de versão de forma **nativa** em `reusable-versioning.yml`, com Python da imagem do runner e `gh` CLI, sem action third-party.
- **DEC-004**: Mapear `BREAKING CHANGE`/`!` para `major`, `feat` para `minor` e `fix`/`perf`/`refactor` para `patch`.
- **DEC-005**: Publicar RC em `push` em `develop` e release final em `push` em `main`, ambos de forma idempotente.

A escolha prioriza Release Please como padrão de referência, mas não adota o action oficial porque o fluxo dele é centrado em um **Release PR**, o que adiciona um ciclo de aprovação incompatível com a emissão contínua de RCs a cada merge em `develop`. A implementação nativa preserva a semântica desejada com menor superfície de dependências.

## Consequences

### Positive

- **POS-001**: RC é gerado no próprio push de `develop`, sem PR intermediário.
- **POS-002**: Nenhuma dependência de actions de terceiros no caminho de release.
- **POS-003**: Um único arquivo (`reusable-versioning.yml`) concentra toda a lógica de versão.
- **POS-004**: Changelog e metadata são outputs reutilizáveis por RC e release.
- **POS-005**: Publicação idempotente evita releases duplicados em reexecuções.

### Negative

- **NEG-001**: O parser de commits é próprio e cobre apenas o subconjunto convencional definido em DEC-004.
- **NEG-002**: Não há interface de Release PR como no Release Please; a aprovação continua sendo a do PR de código.
- **NEG-003**: Mudanças futuras no parser exigem atualização da tag `@vN` consumida pelos repositórios.

## Alternatives Considered

### Release Please (action oficial)

- **ALT-001**: **Description**: Action `googleapis/release-please-action` com `release-type` e manifest.
- **ALT-002**: **Rejection Reason**: Fluxo baseado em Release PR cria gate extra para RCs, exige permissões de escrita em PRs e adiciona action externa ao caminho crítico.

### semantic-release

- **ALT-003**: **Description**: Automação Node com plugins de análise de commits, changelog e GitHub Release.
- **ALT-004**: **Rejection Reason**: Exige instalação de Node e múltiplos plugins por repositório consumidor, aumentando complexidade, tempo de job e superfície de supply chain para um cenário de baixo volume.

## Implementation Notes

- **IMP-001**: `reusable-versioning.yml` calcula, mas nunca cria tag ou release.
- **IMP-002**: `reusable-release-candidate.yml` e `reusable-release.yml` consomem os outputs e publicam via `gh release`.
- **IMP-003**: Tags estáveis são o único ponto de partida para o cálculo; tags RC participam apenas do incremento do sufixo.
- **IMP-004**: Consumidores devem fixar `@v1`; uma mudança incompatível deve gerar `@v2`.

## References

- **REF-001**: [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)
- **REF-002**: [Semantic Versioning](https://semver.org/)
- **REF-003**: [Release Please](https://github.com/googleapis/release-please)
- **REF-004**: [Reusing workflows](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows)
