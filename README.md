# Sistema Apollo de Engenharia de Software
### Documento constitutivo — a arquitetura da metodologia

> A Metodologia Apollo deixou de ser um conjunto de boas práticas e virou um **sistema**: tem filosofia, arquitetura, padrões, processo, governança, checklists e critérios de qualidade, deploy, compatibilidade e auditoria — além de uma máquina para crescer a si mesma. Este documento define a *estrutura* do sistema; não repete o código, que vive no Guia do Dev.

## Onde este documento se encaixa

São três artefatos, em hierarquia limpa:

| Artefato | Papel | Responde |
|---|---|---|
| **`90-Manifesto.md`** | os valores | *por quê* |
| **`50-Guia-do-Dev.md`** | a prática (código, checklists, anti‑padrões) | *como* |
| **`README.md`** (este) | a arquitetura da metodologia | *como o conhecimento se organiza e cresce* |

Este documento **não** duplica a §1–§7 do Guia do Dev. Ele define as camadas, o catálogo e a lei de evolução, e aponta para onde o detalhe já está.

---

## Camada 0 — Filosofia

Os quatro axiomas. Permanentes. Governam **o software** que está sendo construído.

1. **Assuma a falha.**
2. **Estado recuperável.**
3. **Divergência detectável.**
4. **Verifique antes de destruir.**

Nunca mudam. Tudo o mais deriva deles.

### Regra de desempate (corolário da Camada 0)

**Recuperabilidade acima de elegância.** Entre o mais bonito e o mais recuperável, o Apollo escolhe o segundo, sempre. Deriva direto dos axiomas 2 e 4 — não é um princípio novo, é a consequência inevitável deles quando há conflito.

---

## A Lei de Evolução (meta‑axioma)

Acima das camadas, governando o sistema em vez do software:

> **Cada projeto deve deixar a metodologia melhor do que a encontrou.**
> Forma operacional: *extraia conhecimento antes de produzir código.*

**Por que não é o quinto axioma.** Os quatro axiomas são propriedades que o *artefato* deve ter. Este é uma propriedade que a *prática* deve ter — opera em outro escopo. Misturá‑lo aos quatro achataria justamente a distinção que dá coerência a este sistema. Por isso ele fica à parte, como lei de evolução: é o que transforma cada projeto numa fonte de crescimento do Apollo.

Foi o que aconteceu, repetidamente:

- o AGC virou **padrões**;
- o CrossInk virou **padrões**;
- o KOReader virou **arquitetura** (extração, não cópia);
- o GLPI virou **governança**;
- o versionamento de decisão (antes "SDB") virou um **conceito reutilizável**.

A pergunta que todo projeto passa a responder: *"existe algum padrão reutilizável aqui?"* Se existir, ele sobe (ver Catálogo).

---

## As cinco camadas

Cada camada responde a uma pergunta, abriga um tipo de decisão, e aponta para o detalhe.

### Camada 1 — Arquitetura
**Pergunta:** como o software deve ser desenhado?
**Vive aqui:** máquinas de estado explícitas, *restart safety*, versionamento de decisão (antigo SDB), recursos limitados, persistência resiliente, checkpoints.
**Princípio de origem desta camada:** **separação entre conhecimento e implementação** — extraia o *padrão arquitetural*, não copie a implementação. Errado: *"faz igual o statistics"*. Certo: *"extraia o padrão arquitetural do statistics"*. É o que permite aplicar a mesma ideia num projeto totalmente diferente — e é a porta de entrada do Catálogo.
**Detalhe:** §1 e §2 do Guia do Dev.

### Camada 2 — Implementação
**Pergunta:** com que padrões concretos?
**Vive aqui:** os sete padrões de implementação de origem CrossInk (tripla persistência, logs `key=value`, `version=v1`, `estimate()`, validação OTA, limites de recurso, disciplina de memória) e os que vierem.
**Caveat de honestidade (em espírito da Camada 4):** distinga o **princípio** (universal) da **realização** (idiomática). "Checar capacidade antes de agir" é universal; `navigator.storage.estimate()` é a realização web. O princípio atravessa PHP, Lua, JS, C, Rust, Go — a *realização*, não necessariamente. Não confunda a regra com a API.
**Detalhe:** §3 do Guia do Dev. Fichas formais: pasta `60-Catálogo de Padrões`.

### Camada 3 — Processo
**Pergunta:** como trabalhar?
**Vive aqui:** *staging* vs *deployed*, Passos de Tartaruga, três portões, deploy reproduzível, revisão antes de alterar, checkpoints.
**Princípio de origem desta camada:** **arquitetura antes do código.**
```
problema → arquitetura → protótipo → implementação
```
nunca
```
problema → código → pensar depois
```
**Detalhe:** §4, §5 e §6 do Guia do Dev.

### Camada 4 — Governança
**Pergunta:** como garantir que o sistema continue confiável daqui a cinco anos?
**Vive aqui:** compatibilidade honesta, segurança honesta, documentação, auditoria, rastreabilidade.
**Princípio de origem desta camada:** **engenharia baseada em evidências** — nunca assuma; meça, confirme, teste. A opinião não substitui a evidência. (É também a razão de existirem os três portões da Camada 3.)
**Detalhe:** §7 do Guia do Dev.

---

## Mapa das premissas novas

Onde cada premissa recém‑formalizada passa a morar — integrada à camada, não como apêndice solto:

| Premissa | Lugar no sistema |
|---|---|
| Recuperabilidade acima de elegância | Camada 0 — regra de desempate |
| Padrões são ativos / extração | Lei de Evolução + Camada 2 (Catálogo) |
| Separação conhecimento ↔ implementação | Camada 1 |
| Arquitetura antes do código | Camada 3 |
| Engenharia baseada em evidências | Camada 4 |

---

## O Catálogo de Padrões — o motor da evolução

É o que torna "padrões são ativos" operacional. Um padrão **nasce** num projeto, é **provado**, e então é **promovido** ao catálogo — onde deixa de pertencer à sua origem (os padrões vindos do CrossInk não pertencem mais ao firmware; as ideias do AGC não pertencem mais à missão Apollo).

**Critérios de promoção** (quando um padrão ganha uma vaga no catálogo):

- [ ] Apareceu em ≥1 projeto e resolveu um problema **real**, não hipotético.
- [ ] É expressável como **princípio** independente do projeto de origem.
- [ ] Tem ao menos uma **realização demonstrada** — código que rodou.
- [ ] Foi **testado**, não suposto (coerente com a Camada 4).

**Ficha de padrão** (uma por entrada do catálogo):

```
PADRÃO:      <nome>
Origem:      <projeto onde nasceu>
Camada:      <0–4>
Problema:    <o que resolve — idioma-agnóstico>
Princípio:   <a regra universal>
Realizações: <linguagem → como se faz>   (uma ou mais)
Anti-padrão: <como é a violação>
Status:      candidato | provado | consolidado
```

Manter o `Princípio` separado das `Realizações` na ficha é o que preserva o caveat de honestidade da Camada 2 dentro do próprio catálogo.

---

## Estrutura do repositório

```
Apollo/
├── README.md               (este — constituição e índice)
├── 00-Filosofia            (Camada 0 + Lei de Evolução)            — a povoar
├── 10-Arquitetura          (Camada 1)                              — a povoar
├── 20-Padrões              (Camada 2 — o conceito)                 — a povoar
├── 30-Processo             (Camada 3)                              — a povoar
├── 40-Governança           (Camada 4)                              — a povoar
├── 50-Guia-do-Dev.md       (prática consolidada + checklists no apêndice)        ✓
├── 60-Catalogo-de-Padroes/ (fichas concretas — semeado: 7 padrões, origem CrossInk)      ✓
│   ├── README.md
│   └── 01..07-<padrao>.md
├── 70-Estudos-de-Caso      (AGC, CrossInk, KOReader, GLPI)         — a povoar
└── 90-Manifesto.md         (o manifesto)                            ✓
```

Duas observações para a estrutura não cair no mesmo mal das metodologias que crescem organicamente — o problema que esta organização existe para evitar:

1. **`20-Padrões` vs `60-Catálogo`.** `20` é o *conceito* (o que é a camada de implementação, como um padrão se deriva e se promove); `60` são as *fichas* concretas, uma por padrão. Mantê‑los separados evita mistura — mas deixe `20` **apontar** para `60`, sem reescrever o conteúdo, ou os dois divergem.
2. **Os checklists consolidados (apêndice do `50-Guia-do-Dev`) têm risco de dessincronizar.** Reuni‑los num lugar é ótimo para uso, mas eles têm de ser *extraídos* das camadas, não mantidos em paralelo. A fonte da verdade continua na camada; o apêndice é uma vista consolidada. Caso contrário, a camada muda e o checklist mente.

---

## Uma cautela honesta (Apollo aplicado a si mesmo)

Renomear "Metodologia" para "**Sistema Apollo de Engenharia de Software**" é justo: ele já tem filosofia, arquitetura, padrões, processo, governança, checklists e critérios de qualidade, deploy, compatibilidade e auditoria. É mais do que uma metodologia.

Mas o valor está na **disciplina**, não no peso da estrutura. Para uma equipe de uma ou duas pessoas, nove pastas podem virar cerimônia — e cerimônia que não serve ao trabalho é desperdício, o que a própria Apollo condena. Então: o sistema serve o trabalho, não o contrário.

Adoção em passos de tartaruga, aplicada ao próprio repositório:

- **Comece** com `00`, `10`, `20`, `30`, `40` e `90` (o manifesto).
- **Promova** `50`, `60` e `70` quando houver conteúdo real que os justifique — uma ficha promovida, um estudo de caso escrito. (Aqui `50` e `60` já nascem povoados: o Guia do Dev e as sete primeiras fichas (origem CrossInk) são justamente esse conteúdo provado.)

Um sistema que cresce só quando há prova de que precisa crescer é, ele mesmo, uma aplicação da Camada 4.

---

## Em uma frase

> O Sistema Apollo existe para que cada projeto deixe a metodologia melhor do que a encontrou: filosofia que não muda, padrões que viram patrimônio, processo que protege, governança que dura.

---

## Licença

Este projeto — o conteúdo original deste repositório (constituição, guia do dev, manifesto e catálogo de padrões) — está sob a licença **Creative Commons Atribuição 4.0 Internacional (CC BY 4.0)**. Você pode compartilhar e adaptar o material, inclusive para fins comerciais, desde que dê o devido crédito. O texto completo está em [`LICENSE`](LICENSE).

Copyright © 2026 Carlos Alberto Correa Filho.

A licença cobre o conteúdo autoral deste repositório. Obras de terceiros citadas apenas como *origem* de padrões extraídos — em especial o firmware CrossInk e o Apollo Guidance Computer — permanecem de seus respectivos donos e não são licenciadas aqui.
