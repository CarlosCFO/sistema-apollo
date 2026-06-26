# 60 — Catálogo de Padrões
### O patrimônio reutilizável do Sistema Apollo

Cada padrão aqui **nasceu** num projeto, foi **provado**, e foi **promovido** ao catálogo — onde deixa de pertencer à sua origem. Os sete primeiros vieram do firmware **CrossInk** (ESP32‑C3, ESP‑IDF): a Lei de Evolução em ação — o firmware virou patrimônio da metodologia.

## Critérios de promoção

Um padrão só entra no catálogo quando:

- [ ] apareceu em ≥1 projeto e resolveu um problema **real**, não hipotético;
- [ ] é expressável como **princípio** independente do projeto de origem;
- [ ] tem ao menos uma **realização demonstrada** — código que rodou;
- [ ] foi **testado**, não suposto.

## Formato da ficha

Cada padrão é um arquivo, com os campos: `Origem`, `Camada`, `Deriva de`, `Status`, `Problema`, `Princípio`, `Realizações`, `Anti‑padrão`.

O `Princípio` (universal) fica **sempre separado** das `Realizações` (idiomáticas). É o caveat de honestidade da Camada 2 dentro do próprio catálogo: a regra atravessa linguagens; a API, não necessariamente. `estimate()` é a realização web de "checar capacidade antes de agir" — o princípio vale em toda parte, a API não.

`Status`: **candidato** → **provado** → **consolidado**.

## Índice

| # | Padrão | Camada | Deriva de | Status |
|---|--------|--------|-----------|--------|
| [01](01-tripla-persistencia.md) | Tripla Persistência (`.bak` rotativo) | 2 | Axioma 2 — estado recuperável | consolidado |
| [02](02-logs-key-value.md) | Logs `key=value` | 2 | Axioma 3 — divergência detectável | consolidado |
| [03](03-registros-versionados.md) | Registros versionados (`version=v1`) | 2 | Axioma 3 — divergência detectável | consolidado |
| [04](04-limites-de-recurso.md) | Limites de recurso com contagem | 2 | Axioma 1 — assuma a falha | consolidado |
| [05](05-validacao-ota.md) | Validação estilo OTA | 2 | Axioma 4 — verifique antes de destruir | consolidado |
| [06](06-disciplina-de-memoria.md) | Disciplina de memória | 2 | Axioma 1 — assuma a falha | provado |
| [07](07-estimate-pre-checagem.md) | `estimate()` — pré‑checagem | 2 | Axioma 1 — assuma a falha | provado |

Todos os sete vivem na Camada 2 (Implementação), mas cada um **deriva** de um axioma da Camada 0 — a coluna "deriva de" registra essa raiz. Um padrão é sempre a forma concreta de uma regra permanente.
