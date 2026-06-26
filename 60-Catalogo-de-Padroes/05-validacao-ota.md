# Padrão 05 — Validação estilo OTA (antes de efetivar)

**Origem:** CrossInk (validação OTA de firmware, ESP‑IDF)
**Camada:** 2 — Implementação
**Deriva de:** Camada 0 — Axioma 4 (verifique antes de destruir)
**Status:** consolidado

## Problema

Efetivar uma operação destrutiva sem verificar integridade pode propagar corrupção silenciosamente — e só se descobre depois, quando o estado bom já se foi.

## Princípio *(universal)*

Antes de aceitar/efetivar um novo estado, compare o **obtido** com o **esperado** (hash). Se divergir, **não efetiva**.

## Realizações *(idiomáticas)*

**JavaScript** — comparação SHA‑256 antes de confirmar, com a falha registrada em `key=value`:

```js
const esperado = await sha256(payloadAntes);
// ...operação...
const obtido = await sha256(payloadConfirmado);
if (obtido !== esperado) {
  logOp('integridade', `FALHA esperado=${esperado} obtido=${obtido}`, t0);
  return; // não efetiva
}
```

**Firmware (CrossInk)** — o hash da imagem OTA é conferido antes de marcá‑la como *bootable*. Imagem que não bate, não sobe.

## Anti‑padrão

Aplicar/efetivar e **depois** — ou nunca — verificar. A verificação que vem depois da destruição não protege nada.
