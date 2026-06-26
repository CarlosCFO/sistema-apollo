# Padrão 04 — Limites de recurso com contagem explícita

**Origem:** CrossInk (firmware ESP32‑C3, ESP‑IDF)
**Camada:** 2 — Implementação
**Deriva de:** Camada 0 — Axioma 1 (assuma a falha) — recursos são finitos
**Status:** consolidado

## Problema

Recursos sem teto crescem até falhar de forma imprevisível. E erros sem números não dizem o que aconteceu — "limite atingido" não informa qual nem quanto.

## Princípio *(universal)*

Todo recurso tem um teto **declarado**, e a mensagem de erro inclui o teto (`max=`) e o valor atual (`atual=`). O número está na mensagem.

## Realizações *(idiomáticas)*

**JavaScript**

```js
const LIMITE_ESTAGIARIOS = 70;
if (total > LIMITE_ESTAGIARIOS) {
  throw new Error(`limite atingido: max=${LIMITE_ESTAGIARIOS} atual=${total}`);
}
```

**PICO‑8** — pools de recurso de tamanho fixo; degradação por orçamento de CPU em vez de estouro silencioso.

## Anti‑padrão

`throw new Error("limite atingido")` sem dizer qual nem quanto. Arrays e caches que crescem sem teto até derrubar o processo.
