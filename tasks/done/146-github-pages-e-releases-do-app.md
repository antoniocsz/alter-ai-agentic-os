# Task: github pages e releases do app
## Agente: `frontend`
## Módulo: `harness`
## Feature: —
## Prioridade: P2
## Tipo: feat
## ACs: —
## Escopo (arquivos que esta task vai tocar):
- `site/index.html`
- `site/styles.css`
- `site/hero.png`
- `.github/workflows/pages.yml`
- `.github/workflows/release.yml`
- `apps/desktop/package-lock.json`
- `apps/desktop/package.json`
- `README.md`
- `context/modules/harness/status.md`
## Depende de: [ ] `-`
## Contexto para ler: context/modules/harness/context.md
## Skills a carregar: codegen.md + frontend.md
## O que já existe: [estado atual do código]
## O que criar:
- `path/arquivo.ts` → [o que faz]
## Especificação: [assinaturas, regras, comportamento esperado]
## Critério de conclusão:
- [x] site publicado pelo workflow Pages; tag v* gera release com instaladores
- [x] build local do instalador Windows ok
- [x] site conferido no navegador
## Ao terminar: atualizar status.md, rodar `pnpm harness finish 146-github-pages-e-releases-do-app.md`
## Complexidade: média

## Baseline (git)
- apps/desktop/package-lock.json
- tasks/queue/146-github-pages-e-releases-do-app.md
