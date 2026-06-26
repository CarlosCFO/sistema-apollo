# Padrão 03 — Registros versionados (`version=v1`)

**Origem:** CrossInk (firmware ESP32‑C3, ESP‑IDF)
**Camada:** 2 — Implementação
**Deriva de:** Camada 0 — Axioma 3 (divergência detectável) — a forma é sempre conhecível
**Status:** consolidado

## Problema

Sem versão de esquema, qualquer mudança futura no formato dos dados quebra — ou obriga a adivinhar — a leitura dos registros antigos.

## Princípio *(universal)*

Todo registro persistido carrega um campo de versão de esquema. A forma é sempre conhecida; a migração futura, sempre possível.

## Realizações *(idiomáticas)*

**JavaScript** — a versão é o primeiro campo do registro:

```js
const REC_VERSION = 'v1';
const record = { version: REC_VERSION, ts: Date.now(), data };
```

**Qualquer formato persistido** (JSON, cartdata, NVS) — o primeiro campo gravado é a versão. Lê‑se a versão antes de interpretar o resto.

## Anti‑padrão

Registro sem versão. A migração futura vira heurística: adivinhar a forma a partir do conteúdo — frágil e irreversível.
