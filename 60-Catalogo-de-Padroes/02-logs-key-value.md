# Padrão 02 — Logs `key=value`

**Origem:** CrossInk (firmware ESP32‑C3, ESP‑IDF)
**Camada:** 2 — Implementação
**Deriva de:** Camada 0 — Axioma 3 (divergência detectável) · serve a Camada 4 (auditabilidade)
**Status:** consolidado

## Problema

Log em prosa não é parseável: impossível medir, agregar, diagnosticar ou auditar em escala. "Deu certo!" não responde *quão rápido*, *quantas vezes*, *com que código*.

## Princípio *(universal)*

Toda linha de log é um registro estruturado de pares `chave=valor`, sempre incluindo o resultado (`status`) e a duração (`elapsed_ms`). Log não é prosa; é dado.

## Realizações *(idiomáticas)*

**JavaScript (frequencia)**

```js
function logOp(action, status, startedAt) {
  console.log(`action=${action} status=${status} elapsed_ms=${Date.now() - startedAt}`);
}
// action=glpi_send status=200/OK elapsed_ms=143
```

**PHP / GLPI (approvalbymail)** — o *followup* de auditoria em `key=value`:
`decisao=APROVADO versao=ab12cd34 por=usuario em=2026-06-25T10:00`.

**Lua / PICO‑8** — `printh` em `key=value`, **só** em build de desenvolvimento. Logging nunca custa CPU no cartucho final.

## Anti‑padrão

`console.log("enviou!")` — desabafo, não dado. Sem `status`, sem `elapsed_ms`, sem como medir nem agregar.
