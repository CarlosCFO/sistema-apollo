# Padrão 07 — `estimate()` (pré‑checagem de capacidade)

**Origem:** CrossInk (firmware ESP32‑C3, ESP‑IDF)
**Camada:** 2 — Implementação
**Deriva de:** Camada 0 — Axioma 1 (assuma a falha) · regra "degrade, não estoure"
**Status:** provado

## Problema

Descobrir que não há espaço/capacidade **durante** a escrita causa falha no pior momento possível — no meio da operação, quando recuar já é caro.

## Princípio *(universal)*

Cheque capacidade/custo **antes** de agir. Se for insuficiente, degrade com elegância — avise, pause, libere — em vez de falhar na operação.

## Realizações *(idiomáticas)*

**JavaScript / web**

```js
const { quota, usage } = await navigator.storage.estimate();
if (quota - usage < TAMANHO_MINIMO) {
  // degrada: avisa, pausa, libera — em vez de estourar na escrita
}
```

> **Princípio vs realização (caveat da Camada 2).** `navigator.storage.estimate()` é a *realização* web. O *princípio* — "checar capacidade antes de agir" — é universal; a API, **não**. Em firmware, a realização é checar bytes livres na NVS; em PICO‑8, checar espaço em cartdata. Não confunda a regra com a API.

## Anti‑padrão

Gravar primeiro e tratar o "sem espaço" como exceção depois. A exceção no meio da escrita é exatamente a falha que a pré‑checagem evita.
