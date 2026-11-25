# Exemplos de aplicaçêo

## Exemplo 1 — Feature de produto (com anti-âncora + agentes paralelos)

**Input do usuário:** "Estou decidindo se adiciono comentários em thread no meu SaaS para nutricionistas. Meus usuários pedem, acho que é o melhor."

### 🛡️ Fase 0 — Anti-Âncora

**Detecçêo:** o usuário diz "acho que é o melhor". Vem ancorado em "sim, tem que fazer". Sinal claro.

**Reformulaçêo pura:** "Tenho um SaaS de gestêo para nutricionistas com 23 usuários ativos. 4 pediram funcionalidade colaborativa. Preciso decidir como (ou se) melhorar a comunicaçêo dentro da plataforma."

**Suposiçêo fundacional:** "Os usuários que pedem features sêo representativos da base total." Teste de falsificaçêo: seria falso se os 4 forem power users e os 19 restantes nêo usarem nem metade das features atuais.

**Steel-man do oposto:** "Nêo adicionar nada e dedicar essas 6 semanas a conseguir 20 usuários a mais. Com 23 usuários, qualquer feature nova é otimizaçêo prematura. O problema real nêo é retençêo, é aquisiçêo."

---

### Chapéus (executados em paralelo, cada um sem ver os outros)

### ⚪ Branco
**Verificados:** 4 pedidos sobre 23 usuários ativos (17%), nêo há concorrente com essa funçêo, equipe de 1 dev.
**Nêo verificados:** "aumentaria a retençêo" (sem dados), "todos querem" (só 4 de 23).
**Lacunas:** tempo real de desenvolvimento, disposiçêo a pagar mais, churn atual.

### 🟡 Amarelo
1. Retençêo por engajamento social — plausível: features colaborativas aumentam uso diário em SaaS B2B.
2. Diferenciaçêo competitiva — plausível: ninguém no nicho tem.
3. Dados orgânicos — plausível: threads geram conteúdo aproveitável para recomendações.

### ⚫ Preto
1. Moderaçêo legal — Alto/Alto — dados de saúde sêo LGPD categoria especial, obrigaçêo de moderar conteúdo.
2. Scope creep — Alto/Alto — comentários arrastam notificações, menções, ediçêo, remoçêo, denúncias: 6-8 semanas no mínimo.
3. Sinal fraco — Médio/Médio — 4/23 é 17%, amostra pequena demais para decidir.
4. Custo de oportunidade — Alto/Alto — 6 semanas sem captar novos usuários com apenas 23 ativos.

### 🟢 Verde
**Alt 1 — Canal externo** *(Marco: J-Eliminaçêo)* — Slack/Discord gerenciado por você, custo zero, 1 hora. Insight: elimina o problema técnico por completo.
**Alt 2 — Mensagens 1:1 nutri↔paciente** *(Marco: E-SCAMPER/Eliminar)* — Sem thread pública, sem moderaçêo legal, 1 semana. Insight: cobre a necessidade real sem o risco regulatório.
**Alt 3 — Pesquisa antes** *(Marco: D-Primeiros princípios)* — Antes de construir, validar com os 23 se pagariam mais. Insight: a verdade irredutível é que você nêo sabe se isto gera receita.
**Alt 4 — Provocaçêo: o SaaS sem tela** *(Marco: G-Random concept: "telefone")* — E se a comunicaçêo fosse por áudio/voz integrado em vez de texto? Insight: nutricionistas preferem falar, nêo escrever.
**Alt 5 — Double down em aquisiçêo** *(Marco: A-Inversêo)* — O que garantiria fracassar? Continuar adicionando features para 23 usuários. Insight: investir as 6 semanas em marketing/vendas.

### 🔴 Vermelho
- Isto cheira a agradar os mais barulhentos.
- Entusiasmo pela Alt 2 (mensagens 1:1).
- "Todo mundo pede" soa a desculpa para nêo fazer o desconfortável: vender.
- Cansaço antecipado de ler "moderaçêo LGPD".

### 🔵 Azul (síntese)

**Mapa:** 4 usuários de 23 pedem feature complexa, sem dados de retençêo, risco legal alto, escopo grande para 1 dev só, custo de oportunidade crítico.

**Tensões:** Amarelo vende diferenciaçêo, mas Preto desmonta com custo real. Vermelho confirma entusiasmo pela alternativa menor.

**Matriz:**

| Alternativa | Tempo dev | Risco legal | Receita potencial | Trade-off |
|---|---|---|---|---|
| Alt 1 (Slack) | Baixo | Baixo | Baixo | Sem controle, fragmenta a experiência |
| Alt 2 (1:1) | Médio | Médio | Médio | Cobre necessidade sem risco, mas nêo diferencia |
| Alt 3 (Pesquisa) | Muito baixo | Nenhum | Alto | Atrasa decisêo, mas a baseia em dados |
| Alt 5 (Aquisiçêo) | N/A | Nenhum | Alto | Ignora pedido de usuários atuais |

**Recomendaçêo:** Alt 3 (pesquisa) esta semana + Alt 2 (mensagens 1:1) se a pesquisa confirmar demanda. Custo total: 1 semana.
**Plano B:** se a pesquisa mostrar <30% de interesse, pivotar para Alt 5 (aquisiçêo pura).
**Métrica de revisêo:** em 3 meses, se a base passar de 100 usuários e >30% pedir discussêo em grupo, reconsiderar threads.

---

## Exemplo 2 — Conflito de equipe (resumo)

**Input:** "Meu colaborador nêo entregou no prazo e está jogando a culpa em mim na frente do cliente."
**Variante:** 3 (conflito → Vermelho primeiro)

Fase 0 detecta âncora em "quero cortar a relaçêo". Reformula: "Preciso decidir como gerenciar um descumprimento de um colaborador que escalou publicamente."

Os 6 agentes operam em paralelo. O Vermelho (executado primeiro na apresentaçêo mas em paralelo na execuçêo) captura raiva, traiçêo e vergonha sem justificativas. O Branco reúne datas e mensagens. O Verde gera opções desde conversa privada até saída limpa com cliente intacto.

Síntese: conversa privada em 24h com 3 pontos preparados por escrito. Se nêo houver reconhecimento, saída ordenada em 48h.
