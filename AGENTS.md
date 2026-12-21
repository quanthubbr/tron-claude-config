# AGENTS.md

## Padrões da org quanthubbr

Antes de criar repositório, serviço, tela, linguagem, banco ou ferramenta, siga [`quanthubbr/quanthub-standards`](https://github.com/quanthubbr/quanthub-standards): instrução para agentes em `agentes/index.md` (texto puro em `public/llms.txt`), gate em `geral/AGENTS-gate.md`. Algo novo precisa de issue **Proposta técnica** aprovada lá.

- Fluxo deste repo: branch de trabalho (`feat/`, `fix/`, `chore/`, `docs/`) → PR direto para a branch padrão, com 1 aprovação. Este repo não usa `develop`.
- O check `padrao` (`.github/workflows/padrao.yml`) é informativo: confere `repo.yaml`, `AGENTS.md`, README, tamanho do PR e saída de agente na raiz.
- Este repo é legado: o check só reprova o que o PR **adiciona**. Linguagem nova ou relatório, plano e review gerados na raiz reprovam o PR. Dívida antiga não se corrige de carona.

## Regras deste repositório

Ainda não documentadas. Até lá, o ponto de partida é o `README.md`.
