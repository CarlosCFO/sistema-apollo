# Padrão 06 — Disciplina de memória

**Origem:** CrossInk (firmware ESP32‑C3, ESP‑IDF)
**Camada:** 2 — Implementação
**Deriva de:** Camada 0 — Axioma 1 (assuma a falha) — memória é finita
**Status:** provado *(princípio universal; realização idiomática)*

## Problema

Acúmulo de referências e alocações esgota memória finita e degrada ou derruba o sistema — frequentemente longe do ponto que causou o vazamento.

## Princípio *(universal)*

Memória é finita e tratada como tal: libere o que não usa, prefira estruturas de tamanho previsível, não acumule "por garantia".

## Realizações *(idiomáticas)*

**JavaScript** — soltar referências quando não servem mais; evitar closures que retêm grandes objetos; estruturas de tamanho limitado.

**PICO‑8** — orçamento de memória/CPU explícito; reuso de tabelas (pools) em vez de realocar a cada frame.

**C / firmware** — alocação estática preferida sobre heap dinâmico; tamanho conhecido em tempo de compilação.

## Anti‑padrão

Estruturas que só crescem. Reter referências longas "por via das dúvidas". Confiar no coletor de lixo como se memória fosse infinita.
