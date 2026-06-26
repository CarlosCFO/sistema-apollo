# Premissas de Programação
### Manifesto técnico — Apollo e os padrões de trabalho

> Documento de transferência. Reúne os princípios que governam como construímos software — do motor LUMINARY a uma PWA de frequência, de plugins GLPI a cartuchos PICO‑8. A intenção é que outra pessoa absorva os valores **sem** conhecer cada projeto: cada princípio vem primeiro em termos gerais e só depois com um exemplo concreto.

---

## O fio condutor

Antes dos padrões, a ideia que os une. Tudo aqui deriva de quatro postulados:

1. **Assuma a falha.** O processo *vai* ser interrompido — um F5, uma queda de energia, um crash no meio de uma escrita. Projete para isso, não contra isso.
2. **Estado sempre recuperável.** Nunca perca o último estado bom de forma silenciosa. Sempre exista um ponto conhecido de onde retomar.
3. **Divergência detectável.** Se algo mudou, tem de ser possível saber. Decisões, registros e versões carregam a marca daquilo contra o que foram feitos.
4. **Verifique antes de destruir.** Nenhuma ação destrutiva sem antes confirmar que há como voltar.

Da Apollo a um formulário de estagiário, é sempre isto.

---

## 1. A filosofia central — Apollo AGC / PICO‑8

A raiz. Programação para ambiente restrito. O Apollo Guidance Computer rodava software crítico para a vida em ~2K palavras de RAM. Seu projeto — o executivo/*waitlist*, os grupos de *restart*, a recuperação do alarme 1202 durante a descida da Apollo 11 — é o modelo. Quando o recurso é escasso e a falha é cara, disciplina não é opcional: é a única coisa que separa um sistema que se recupera de um que se perde.

Quatro pilares:

- **Máquinas de estado explícitas.** Nada de estado implícito ou escondido. O sistema sempre sabe em que estado está, e a transição é deliberada.
- **Proteção contra *restart*.** O sistema sobrevive à interrupção e retoma de forma limpa, a partir de um ponto conhecido.
- **Disciplina de recurso.** Limites explícitos, custos conhecidos. Nada cresce sem fronteira.
- **Tratamento de erro abrangente.** Cada modo de falha é considerado antes, não descoberto depois.

Em PICO‑8 a mesma ética: o cartucho impõe limites duros, e isso é uma **virtude** — força clareza. A análise do AGC virou um checklist prático de desenvolvimento PICO‑8/Lua, aplicado no motor LUMINARY e planejado para a refatoração Apollo‑style da *frequencia*.

---

## 2. Versionamento de Decisão (antigo SDB)

Toda decisão consequente é carimbada com a versão do conteúdo contra o qual foi tomada (*timestamp* ou *hash* curto). O princípio é simples e severo: **uma decisão não tem sentido sem saber sobre o quê ela foi.** "Aprovado" — aprovado contra qual versão?

Carimbando a versão na decisão — no e‑mail de aprovação, no *followup* de auditoria — a divergência fica detectável: se o conteúdo mudar depois, você sabe. É o que permite responder, meses adiante, *"isto foi aprovado contra exatamente este texto."*

Padrão transversal: vive na **approvalbymail** (cada decisão de aprovação/solução leva a versão do conteúdo) e na **frequencia**. Antes chamado apenas de SDB; o nome descritivo passa a ser o canônico.

---

## 3. Sete padrões de implementação (origem: firmware CrossInk)

Sete padrões extraídos de um firmware ESP32‑C3 (CrossInk v1.3.1) e portados para web e plugins. Firmware embarcado é uma escola dura de robustez — o que sobrevive lá, sobrevive em qualquer lugar.

1. **Tripla persistência (`.bak` rotativo).** Uma chave `.bak` que rotaciona, de modo que um crash no meio de uma escrita nunca destrói o último estado bom. Redundância tripla.
2. **Logging estruturado `key=value`.** Toda linha de log é parseável por máquina: pares `key=value`, sempre com `status` e `elapsed_ms`. Log não é prosa; é dado.
3. **Registros versionados (`v:1`).** Todo registro persistido carrega um campo de versão de esquema. Migração futura só é possível porque a forma é sempre conhecida.
4. **Limites de recurso com contagem explícita.** Recursos são limitados e o limite é declarado. Nada de crescimento ilimitado.
5. **Validação estilo OTA antes do deploy.** Comparação `got`/`expected` por *hash* antes de aceitar o novo estado, como a validação OTA de firmware. Verifique antes de efetivar.
6. **Disciplina de memória.** Memória é finita e tratada como tal.
7. **`estimate()` — pré‑checagem.** Cheque capacidade/custo *antes* de agir, não depois de falhar.

A saída desse trabalho foi um `PADROES_EXTRAIDOS_*.md` — documento de transporte entre sessões, irmão deste aqui.

---

## 4. stag‑vs‑deployed — a fonte é sagrada

Toda edição acontece na fonte/staging (`~/Público/stag`), **nunca** no diretório implantado. `make deploy` sobrescreve a cópia implantada a partir da staging. O diretório implantado é **saída**, jamais **entrada**.

Isso elimina o desastre clássico: editar no que está rodando, perder o rastro, e não conseguir reproduzir. A regra vale para todos os plugins GLPI. Se você editou no lugar errado, o próximo deploy apaga seu trabalho — e isso é o sistema *funcionando*, não falhando.

---

## 5. Passos de tartaruga

A disciplina operacional. Substituições **completas** de arquivo (não remendos *in‑place*) através do pipeline de staging. Checkpoints de verificação explícitos antes de qualquer ação destrutiva.

Devagar é suave, suave é rápido. Nunca destrua sem antes confirmar que há como recuperar. Cada passo é pequeno, verificável e reversível. A pressa é a inimiga; a tartaruga chega.

---

## 6. Governança — mudar só com prova

Para qualquer coisa que toque algo consequente — a *frequencia* mexe com o pagamento de estagiários — nenhuma mudança no fluxo crítico sem três portões:

1. **Revisão do código de referência.**
2. **Teste real contra o sistema vivo** (ticket real, não simulação).
3. **Validação manual no sistema‑alvo** (conferência no GLPI).

O custo dos três portões é sempre menor que o custo de quebrar a folha. Quando a consequência é o bolso de uma pessoa, a fricção é o recurso, não o obstáculo.

---

## 7. Honestidade de compatibilidade e de segurança

Dois compromissos de honestidade técnica.

**Compatibilidade = faixa testada, não aspiracional.** Declare suporte só para o que de fato testou (ex.: GLPI 10.0.x). Não afirme GLPI 11 antes de ter uma instância para testar. Adie o *port*, não chute a compatibilidade. Uma faixa declarada é uma promessa; só prometa o que verificou.

**Trade‑offs de segurança explícitos.** Quando você aceita um compromisso de segurança — um link que funciona como *bearer token*, por exemplo — declare‑o, e declare as mitigações: rede interna apenas, trilha de auditoria (*followup*), uso único, TTL. Um risco aceito e documentado é engenharia. Um risco não examinado é negligência. A diferença não está no risco; está em tê‑lo olhado de frente.

---

## Em uma frase

> Assuma a falha, torne o estado recuperável, torne a divergência detectável, verifique antes de destruir — e nunca prometa mais do que testou. O resto é detalhe de implementação.
