# Premissas de Programação — Guia do Dev
### Manifesto operacionalizado — Apollo e os padrões de trabalho

> Esta é a versão **detalhada** do manifesto, para quem vai *aplicar* os padrões — não só conhecê‑los. O manifesto curto carrega os valores (o *porquê*). Aqui cada princípio ganha três camadas concretas: **na prática** (como vira código), **checklist de revisão** (como você verifica que seguiu) e **anti‑padrões** (como é uma violação).

## Como usar este documento

1. Leia o **Fio condutor** primeiro. São quatro postulados; tudo o mais deriva deles.
2. Trate cada **checklist de revisão** como seu *definition‑of‑done*. Se não passa no checklist, não está pronto.
3. Os exemplos estão nos nossos idiomas reais — JS (PWA cliente), PHP (plugin GLPI), Lua (PICO‑8/LUMINARY). Adapte a forma, preserve a intenção.
4. Quando em dúvida entre "elegante" e "recuperável", escolha **recuperável**.

---

## O fio condutor

Quatro postulados. Cada princípio adiante é uma forma concreta de um deles.

| # | Postulado | Como aparece no dia a dia |
|---|-----------|---------------------------|
| 1 | **Assuma a falha** | O processo *vai* ser interrompido — F5, queda de energia, crash no meio da escrita. Projete para isso. |
| 2 | **Estado sempre recuperável** | Nunca perca o último estado bom em silêncio. Sempre exista um ponto conhecido de onde retomar. |
| 3 | **Divergência detectável** | Se algo mudou, dê para saber. Decisões, registros e versões carregam a marca do que foram. |
| 4 | **Verifique antes de destruir** | Nenhuma ação destrutiva sem antes confirmar que há como voltar. |

---

## 1. Apollo AGC / PICO‑8 — a filosofia central

**Princípio.** Programe como se o recurso fosse escasso e a falha, cara: estado explícito, recuperação de interrupção, limites declarados, erro tratado antes de acontecer.

**Por quê.** O AGC rodava software crítico para a vida em ~2K palavras de RAM e sobreviveu ao alarme 1202 na descida da Apollo 11 *porque* era projetado para degradar e retomar, não para nunca falhar. Restrição força clareza.

**Na prática — máquina de estado explícita.** Nada de estado implícito espalhado em flags soltas. Um conjunto fechado de estados e transições válidas:

```js
const STATE = Object.freeze({
  IDLE: 'IDLE',
  JOURNEY_OPEN: 'JOURNEY_OPEN',
  CLOSED: 'CLOSED',
  HAS_PENDING: 'HAS_PENDING',
  READY: 'READY',
  SENT: 'SENT',
});

const TRANSITIONS = {
  IDLE:         ['JOURNEY_OPEN'],
  JOURNEY_OPEN: ['CLOSED'],
  CLOSED:       ['HAS_PENDING', 'READY'],
  HAS_PENDING:  ['READY'],
  READY:        ['SENT'],
  SENT:         [],
};

function transition(atual, proximo) {
  if (!TRANSITIONS[atual]?.includes(proximo)) {
    throw new Error(`transição inválida: ${atual} -> ${proximo}`);
  }
  return proximo;
}
```

Em Lua/PICO‑8, a mesma ideia: uma variável de estado e um `update` que despacha por estado — nunca dois caminhos podendo rodar ao mesmo tempo sem que você tenha decidido isso.

**Checklist de revisão**
- [ ] Todo estado possível tem nome. Não existe "estado" que seja a combinação acidental de três booleanos.
- [ ] Transições inválidas falham alto (exceção/assert), não silenciosamente.
- [ ] Há um caminho de retomada após interrupção a partir de cada estado persistível.
- [ ] Recursos têm limite declarado (ver §3.4) e o erro diz o limite.

**Anti‑padrões**
- Flags booleanas soltas (`isOpen`, `wasSent`, `hasPending`) que, combinadas, criam estados que ninguém previu.
- "Vai dar certo" no lugar de tratamento de erro. O erro não tratado é o estado que você não nomeou.
- Crescimento sem fronteira (array que só cresce, cache sem teto).

---

## 2. Versionamento de Decisão (antigo SDB)

> Antes chamado apenas de **SDB**. O nome descritivo passa a ser o canônico; "SDB" fica como referência histórica.

**Princípio.** Toda decisão consequente é carimbada com a versão do conteúdo contra o qual foi tomada (*timestamp* ou *hash* curto).

**Por quê.** Uma decisão não tem sentido sem saber **sobre o quê** ela foi. "Aprovado" — aprovado contra qual versão? Sem o carimbo, uma mudança posterior no conteúdo é invisível. Com o carimbo, a divergência é detectável.

**Na prática — carimbar nos dois lugares.** O carimbo vai no artefato que a pessoa recebe (e‑mail de decisão) **e** na trilha de auditoria:

```php
// versão decidida = hash curto do conteúdo no momento da decisão
$versao = substr(sha1($conteudoSolucao), 0, 8);

// 1) entra no corpo do e‑mail de aprovação enviado ao requerente
// 2) entra no followup de auditoria, em formato key=value
$followup->add([
    'itemtype'   => 'Ticket',
    'items_id'   => $ticketId,
    'content'    => "decisao=APROVADO versao={$versao} por={$user} em={$now}",
    'is_private' => 1,
]);
```

Se o conteúdo for editado depois, o novo hash não bate com o carimbado — e você consegue afirmar, meses adiante, *"isto foi aprovado contra exatamente este texto."*

**Regra de automação.** Se houver fluxo automatizado: um novo *followup*/edição **invalida** a validação pendente e re‑solicita (gancho/hook). A decisão sempre se refere a um *snapshot*, nunca a um alvo móvel.

**Checklist de revisão**
- [ ] O carimbo (hash curto ou timestamp) aparece no artefato entregue ao usuário.
- [ ] O mesmo carimbo aparece no registro de auditoria.
- [ ] É possível, dado um registro antigo, decidir se o conteúdo divergiu desde a decisão.
- [ ] Em fluxo automatizado, mudança de conteúdo re‑abre/re‑solicita a validação.

**Anti‑padrões**
- E‑mail de "aprovado" que não diz aprovado **do quê**.
- Auditoria que registra *quem* e *quando*, mas não *qual versão*.
- Confiar que "o conteúdo não muda" em vez de tornar a mudança detectável.

---

## 3. Sete padrões de implementação (origem: firmware CrossInk)

Sete padrões extraídos de um firmware ESP32‑C3 (CrossInk v1.3.1) e portados para web e plugins. Firmware embarcado é escola dura de robustez; o que sobrevive lá, sobrevive em qualquer lugar.

### 3.1 Tripla persistência (`.bak` rotativo)

**Na prática — a ordem importa.** O último estado bom vira `.bak` **antes** de arriscar a escrita principal:

```js
function saveRecord(key, novoSerializado) {
  const bom = localStorage.getItem(key);
  if (bom) localStorage.setItem(`${key}.bak`, bom); // promove o bom a backup
  localStorage.setItem(key, novoSerializado);       // só então arrisca o novo
}
```
Se o novo registro corromper ou o processo cair no meio, o `.bak` ainda é o último estado íntegro. Para dados de aprendizado (ex.: progresso SRS do AlefStar), o backup é seletivo e merece o mesmo cuidado.

### 3.2 Logging estruturado `key=value`

**Na prática.** Log não é prosa; é dado parseável. Sempre `status` e `elapsed_ms`:

```js
function logOp(action, status, startedAt) {
  console.log(`action=${action} status=${status} elapsed_ms=${Date.now() - startedAt}`);
}
// action=glpi_send status=200/OK elapsed_ms=143
```
Em Lua, `printh` só em build de desenvolvimento — nunca custe CPU no cartucho final.

### 3.3 Registros versionados (`version: v1`)

**Na prática.** Todo registro persistido carrega a versão do esquema:

```js
const REC_VERSION = 'v1';
const record = { version: REC_VERSION, ts: Date.now(), data };
```
Migração futura só existe porque a forma é sempre conhecida.

### 3.4 Limites de recurso com contagem explícita

**Na prática.** O limite é declarado e o erro diz o limite **e** o atual:

```js
const LIMITE_ESTAGIARIOS = 70;
if (total > LIMITE_ESTAGIARIOS) {
  throw new Error(`limite atingido: max=${LIMITE_ESTAGIARIOS} atual=${total}`);
}
```

### 3.5 Validação estilo OTA antes do deploy

**Na prática.** Compare `got`/`expected` por hash **antes** de efetivar — como OTA de firmware:

```js
const esperado = await sha256(payloadAntes);
// ...operação...
const obtido = await sha256(payloadConfirmado);
if (obtido !== esperado) {
  logOp('integridade', `FALHA esperado=${esperado} obtido=${obtido}`, t0);
  return; // não efetiva
}
```

### 3.6 Disciplina de memória

**Na prática.** Memória é finita e tratada como tal: libere o que não usa, não acumule referências, prefira estruturas de tamanho previsível. Em PICO‑8, *pools* de recurso e degradação por orçamento de CPU.

### 3.7 `estimate()` — pré‑checagem

**Na prática.** Cheque capacidade **antes** de agir, não depois de falhar:

```js
const { quota, usage } = await navigator.storage.estimate();
if (quota - usage < TAMANHO_MINIMO) {
  // degrada com elegância (avisa, pausa, libera) em vez de estourar na escrita
}
```

**Checklist de revisão (os sete)**
- [ ] Escrita promove o estado bom a `.bak` **antes** de arriscar o novo.
- [ ] Todo log tem `status` e `elapsed_ms`; nenhum log é frase solta.
- [ ] Todo registro persistido tem campo `version`.
- [ ] Limites são declarados e aparecem na mensagem de erro com `max=` e `atual=`.
- [ ] Operação crítica valida integridade (`esperado`/`obtido`) antes de efetivar.
- [ ] Nada cresce sem teto; memória é liberada.
- [ ] Capacidade é checada antes da escrita, não depois.

**Anti‑padrões**
- Sobrescrever o `.bak` antes de confirmar que a nova escrita deu certo.
- `console.log("enviou!")` — não é dado, é desabafo.
- Registro sem versão — a migração futura fica impossível.
- `throw new Error("limite atingido")` sem dizer qual nem quanto.

---

## 4. stag‑vs‑deployed — a fonte é sagrada

**Princípio.** Toda edição acontece na fonte/staging. O diretório implantado é **saída**, jamais **entrada**.

**Na prática.**

```
~/Público/stag/        ← FONTE. Edite aqui. git vive aqui.
   └── make deploy      ← sobrescreve o implantado a partir da staging
[dir implantado]/       ← SAÍDA. Nunca edite. O próximo deploy apaga.
```

Se você editou no implantado, perdeu o rastro e não reproduz. E quando o próximo `make deploy` apagar seu remendo, isso é o sistema **funcionando**.

**Checklist de revisão**
- [ ] A mudança está na staging, sob versionamento.
- [ ] Nada foi editado direto no diretório implantado.
- [ ] `make deploy` reproduz o estado desejado a partir da fonte, sem passos manuais "por fora".

**Anti‑padrões**
- "Só um ajuste rápido direto no que está rodando." É assim que o estado vira irreproduzível.
- Diretório implantado com mudanças que não existem na fonte.

---

## 5. Passos de tartaruga

**Princípio.** Substituições **completas** de arquivo (não remendos *in‑place*) pelo pipeline de staging, com checkpoints de verificação antes de qualquer ação destrutiva.

**Na prática.** Cada passo é pequeno, verificável e reversível. Antes de apagar/sobrescrever, confirme que há como recuperar (há `.bak`? há commit? o teste passou?). Devagar é suave, suave é rápido.

**Checklist de revisão**
- [ ] A unidade de mudança é um arquivo inteiro coerente, não um remendo cego no meio.
- [ ] Há um ponto de verificação **antes** de cada ação destrutiva.
- [ ] Cada passo é reversível (commit, backup, ou cópia conhecida).

**Anti‑padrões**
- Edição grande, em vários arquivos, sem checkpoint entre elas.
- Apagar/sobrescrever "confiando" que vai dar certo, sem rota de volta.

---

## 6. Governança — mudar só com prova

**Princípio.** Em fluxo que toca algo consequente — a *frequencia* mexe com pagamento de estagiários — nenhuma mudança no caminho crítico sem **três portões**.

**Na prática.** O portão é literal: ninguém faz *merge* da mudança de fluxo sem marcar os três.

```
[ ] PORTÃO 1 — Análise do código de referência (entendi o fluxo real antes de mexer)
[ ] PORTÃO 2 — Teste real contra o sistema vivo (ticket real, não simulação)
[ ] PORTÃO 3 — Validação manual no sistema‑alvo (conferência no GLPI)
```

O custo dos três portões é sempre menor que o custo de quebrar a folha. Quando a consequência é o bolso de uma pessoa, a fricção é o recurso, não o obstáculo.

**Checklist de revisão**
- [ ] Os três portões estão marcados e a evidência (ticket de teste, captura da validação) está registrada.
- [ ] A mudança no fluxo crítico não foi liberada "no susto" sem teste real.

**Anti‑padrões**
- "Testei localmente, deve funcionar em produção." O sistema vivo é o único juiz.
- Liberar para os usuários sem a validação manual no GLPI.

---

## 7. Honestidade de compatibilidade e de segurança

**Princípio.** Só prometa o que testou; só aceite risco que olhou de frente.

**Na prática — compatibilidade.** Declare a faixa **testada**, não a aspiracional:

```php
// suporte declarado = apenas o que foi testado de fato
$plugin->setMinGlpiVersion('10.0.0');
$plugin->setMaxGlpiVersion('10.0.99');
// GLPI 11: portar só quando houver instância para testar. Não declarar antes.
```

**Na prática — segurança.** Trade‑off aceito é trade‑off **documentado**, com mitigações explícitas:

```
SECURITY NOTE — link = bearer token (trade-off aceito)
  Mitigações:
    - URL apenas em rede interna (intranet)
    - Trilha de auditoria via ITILFollowup
    - Uso único + TTL = 7 dias
    - Flag opcional "exigir login"
```

Um risco aceito e documentado é engenharia. Um risco não examinado é negligência. A diferença não está no risco — está em tê‑lo encarado.

**Checklist de revisão**
- [ ] A compatibilidade declarada corresponde ao que foi de fato testado.
- [ ] Nenhuma versão "futura" é declarada como suportada sem teste em instância real.
- [ ] Todo trade‑off de segurança tem nota explícita: o que se abre mão **e** as mitigações.

**Anti‑padrões**
- "Deve funcionar no GLPI 11" virando "compatível com GLPI 11" na documentação.
- Compromisso de segurança silencioso — ninguém decidiu, simplesmente ficou assim.

---

## Apêndice — Checklist consolidado

O que o dev mantém aberto ao lado do código.

**Antes de commitar**
- [ ] Estados nomeados; transições inválidas falham alto.
- [ ] Decisão consequente carimbada com versão (artefato **e** auditoria).
- [ ] `.bak` promovido antes da escrita arriscada; registro com `version`.
- [ ] Logs em `key=value` com `status` e `elapsed_ms`.
- [ ] Limites declarados, com `max=`/`atual=` na mensagem.
- [ ] Mudança feita na fonte/staging, em passos reversíveis.

**Antes de deployar**
- [ ] Integridade validada (`esperado`/`obtido`) onde a operação é destrutiva.
- [ ] `make deploy` reproduz tudo a partir da fonte; nada editado no implantado.
- [ ] Fluxo crítico: três portões marcados, com evidência.

**Antes de declarar compatibilidade ou aceitar risco**
- [ ] Faixa de compatibilidade = faixa testada.
- [ ] Trade‑off de segurança documentado com mitigações.

---

## Em uma frase

> Assuma a falha, torne o estado recuperável, torne a divergência detectável, verifique antes de destruir — e nunca prometa mais do que testou. O resto é detalhe de implementação.
