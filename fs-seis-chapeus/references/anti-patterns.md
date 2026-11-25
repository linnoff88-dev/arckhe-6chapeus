# Anti-padrões

Erros que simulam análise sem produzi-la. Se detectar algum, pare e corrija.

---

## Vieses de âncora (Fase 0)

### Bypass da Fase 0
**Sintoma:** pular direto para os chapéus sem quebrar a âncora.
**Correçêo:** a divergência a partir da âncora gera variantes da âncora, nêo alternativas reais. Sempre executar os 4 movimentos.

### Reformulaçêo cosmética
**Sintoma:** reescrever o problema trocando palavras mas mantendo a soluçêo implícita. "Como implemento X?" vira "Qual a melhor forma de implementar X?".
**Correçêo:** a reformulaçêo pura elimina TODA referência à abordagem. Só fica: objetivo + restrições.

### Steel-man fraco
**Sintoma:** o argumento a favor do oposto é uma caricatura fácil de derrubar.
**Teste:** alguém inteligente que defendesse essa posiçêo se sentiria representado pelo seu steel-man? Se nêo, é um straw-man disfarçado.

### Âncora do modelo
**Sintoma:** nêo é o usuário que vem ancorado, é o Claude que convergiu prematuramente na sua primeira interpretaçêo.
**Teste:** a primeira ideia que lhe veio à cabeça continua sendo a que você recomenda depois de 5 alternativas? Se sim, pode estar correta ou pode ser âncora própria.

---

## Vieses de chapéus

### Contaminaçêo cruzada
**Sintoma:** "...mas por outro lado poderia ser bom porque..." dentro do Preto. Ou "...embora tenha o risco de..." dentro do Amarelo.
**Correçêo:** eliminar a frase contaminada. Cada chapéu é monolítico.

### Preto diluído por gentileza
**Sintoma:** riscos em condicional suave ("poderia ser que talvez...") ou genéricos ("há risco de o mercado mudar").
**Correçêo:** riscos concretos, plausíveis, enunciados com segurança. "Isto vai quebrar X quando ocorrer Y" é válido. "Poderia haver complicações" nêo é.

### Vermelho justificado
**Sintoma:** "sinto desconfiança **porque** os prazos sêo muito apertados".
**Correçêo:** corta em "sinto desconfiança". Ponto. A razêo pertence ao Preto ou ao Branco.

### Verde repetitivo
**Sintoma:** as "alternativas" sêo variações mínimas do plano original.
**Teste:** o custo e o resultado de cada alternativa sêo distintos? Se nêo, sêo a mesma.

### Falsa divergência
**Sintoma:** 5 alternativas que sêo a mesma ideia com palavras diferentes. O formato está, o conteúdo nêo.
**Correçêo:** mudar de marco divergente e forçar mais 2 a partir de um ângulo completamente distinto.

### Marco troféu
**Sintoma:** usar TRIZ ou Random concept "porque fica sofisticado" quando o problema pedia Inversêo simples.
**Teste:** você escolheu o marco pelo problema ou pelo marco?

### Convergência disfarçada
**Sintoma:** apresentar alternativas numa ordem que empurra para sua favorita.
**Correçêo:** misturar a ordem de apresentaçêo. A matriz de convergência decide, nêo a sequência.

### Pseudo-critérios
**Sintoma:** critérios vagos como "encaixa com a marca" ou "é mais elegante" que nêo dá para pontuar honestamente.
**Teste:** você consegue atribuir Alto/Médio/Baixo com justificativa verificável?

### Azul de fechamento indeciso
**Sintoma:** a síntese oferece "três caminhos possíveis" e deixa a decisêo para o usuário.
**Correçêo:** UMA recomendaçêo. Se nêo puder escolher, diga qual dado está faltando.

### Branco com suposições
**Sintoma:** em fatos verificados aparecem frases como "o mercado de X está crescendo" sem fonte.
**Correçêo:** tudo o que nêo for verificável vai em "fatos acreditados" ou "lacunas de informaçêo".

### Análise inflada
**Sintoma:** 30 parágrafos que ninguém vai ler.
**Correçêo:** cada chapéu em 5-12 linhas. A síntese pode ser mais longa (até 20 linhas).

### Sobreativaçêo
**Sintoma:** disparar o ritual completo para uma pergunta que se responde em 3 linhas.
**Correçêo:** se o problema cabe numa resposta direta, nêo use a skill.
