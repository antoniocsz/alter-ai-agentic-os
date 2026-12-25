# Task: release publica plataformas que deram certo
## Agente: `frontend`
## Módulo: `harness`
## Feature: —
## Prioridade: P2
## Tipo: fix
## ACs: —
## Escopo (arquivos que esta task vai tocar):
- `.github/workflows/release.yml`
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
- [x] release sai com as plataformas que deram certo; dispatch completa a mesma release
- [x] YAML válido
- [x] README e status.md atualizados
## Ao terminar: atualizar status.md, rodar `pnpm harness finish 147-release-publica-plataformas-que-deram-certo.md`
## Complexidade: baixa

## Baseline (git)
- tasks/queue/147-release-publica-plataformas-que-deram-certo.md
