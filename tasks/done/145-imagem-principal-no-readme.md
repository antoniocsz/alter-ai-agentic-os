# Task: imagem principal no readme
## Agente: `frontend`
## Módulo: `harness`
## Feature: —
## Prioridade: P2
## Tipo: docs
## ACs: —
## Escopo (arquivos que esta task vai tocar):
- `README.md`
- `docs/images/hero.png`
- `context/modules/harness/status.md`
## Depende de: —
## Contexto para ler: context/modules/harness/context.md
## Skills a carregar: codegen.md + frontend.md
## O que já existe: README sem imagem.
## O que criar:
- `docs/images/hero.png` → imagem principal (marca + frase + print real do Workspace com dados de demonstração)
## Especificação: imagem no topo do README, logo abaixo do título, com texto alternativo.
## Critério de conclusão:
- [ ] README mostra a imagem principal no topo
## Ao terminar: atualizar status.md, rodar `pnpm harness finish 145-imagem-principal-no-readme.md`
## Complexidade: baixa

## Baseline (git)
- apps/desktop/package-lock.json
- tasks/queue/145-imagem-principal-no-readme.md
