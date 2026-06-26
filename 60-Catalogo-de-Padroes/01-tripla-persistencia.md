# Padrão 01 — Tripla Persistência (`.bak` rotativo)

**Origem:** CrossInk (firmware ESP32‑C3, ESP‑IDF)
**Camada:** 2 — Implementação
**Deriva de:** Camada 0 — Axioma 2 (estado recuperável)
**Status:** consolidado *(provado em CrossInk e na frequencia)*

## Problema

Uma escrita interrompida no meio — crash, F5, queda de energia — pode destruir o último estado íntegro, deixando o sistema sem ponto de retomada.

## Princípio *(universal)*

O último estado íntegro é preservado **antes** de qualquer escrita que possa corrompê‑lo. Nunca existe um instante em que o único registro existente é o que está sendo escrito.

## Realizações *(idiomáticas)*

**JavaScript / `localStorage` (frequencia)** — promover o valor atual a `.bak` antes de gravar o novo. A ordem é o padrão:

```js
function saveRecord(key, novoSerializado) {
  const bom = localStorage.getItem(key);
  if (bom) localStorage.setItem(`${key}.bak`, bom); // promove o bom a backup
  localStorage.setItem(key, novoSerializado);       // só então arrisca o novo
}
```

**Firmware / NVS (CrossInk)** — chave `.bak` rotativa somada a um espelho em JSON (tripla redundância).

**PICO‑8 / cartdata (AlefStar)** — backup seletivo do progresso de aprendizado (SRS / SM‑2). O dado que dói perder recebe o mesmo cuidado; o resto, não precisa.

## Anti‑padrão

Sobrescrever a chave principal — ou, pior, o próprio `.bak` — **antes** de confirmar que a nova escrita deu certo. Aí o crash apaga o único registro bom.
