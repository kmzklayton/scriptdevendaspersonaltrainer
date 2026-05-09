# Prompt para Codex — Criar Entregável HTML Interativo  
# Script de Vendas no WhatsApp para Personal Trainers

## Objetivo do Projeto

Crie um entregável em **HTML único, interativo, responsivo e premium** para o produto:

# **Script de Vendas no WhatsApp**

## Subtítulo do Produto

**O passo a passo para transformar interessados em alunos usando conversas simples, estratégicas e naturais no WhatsApp, sem parecer insistente ou desesperado para vender.**

---

## Contexto do Produto

Este produto é um **order bump** para personal trainers.

Ele complementa outros produtos do funil:

- **Método Artes Infinitas:** ensina o personal a criar artes profissionais com IA e Canva.
- **Método VPD — Venda Para Desconhecidos:** ensina o personal a atrair desconhecidos, gerar interesse, criar posts estratégicos e levar pessoas para a conversa.
- **Script de Vendas no WhatsApp:** ensina o personal a conduzir a conversa depois que o lead demonstrou interesse.

Este entregável deve focar exclusivamente na etapa de **conversa, qualificação, diagnóstico, apresentação da solução, quebra de objeções e fechamento pelo WhatsApp**.

---

# Promessa do Produto

O personal vai aprender a parar de responder leads de forma aleatória e passar a seguir um fluxo simples de conversa para:

- entender o objetivo do lead;
- descobrir dores e dificuldades;
- qualificar se a pessoa tem fit;
- apresentar o acompanhamento com clareza;
- falar preço sem travar;
- responder objeções comuns;
- fazer follow-up;
- fechar mais alunos sem parecer forçado.

---

# Ideia Central do Método

A venda no WhatsApp não deve parecer uma cobrança ou um empurrão.

Ela deve parecer uma conversa de diagnóstico.

O lead precisa sentir que o personal entendeu o momento dele antes de apresentar o plano.

## Frase Principal

```text
Quem manda preço antes de entender o problema vira orçamento.
Quem diagnostica antes de ofertar vira solução.
```

---

# Direção Visual do HTML

O entregável deve parecer um **mini app premium de vendas**, não um PDF comum.

## Estética

Use uma estética moderna, dark e profissional:

- fundo preto;
- vermelho neon;
- branco;
- cinza;
- prata/metálico;
- cards glass;
- bordas vermelhas sutis;
- elementos de chat;
- bolhas de conversa;
- caixas de scripts copiáveis;
- checklists;
- abas;
- acordeões;
- visual de ferramenta prática;
- sensação de produto pago.

## Paleta Sugerida

```css
--bg: #050505;
--bg-soft: #0b0b0d;
--card: rgba(255, 255, 255, 0.045);
--card-strong: rgba(255, 255, 255, 0.08);
--red: #ff2020;
--red-dark: #8b1111;
--green: #22c55e;
--white: #ffffff;
--text: #d7d7d7;
--muted: #9b9b9b;
--border: rgba(255, 32, 32, 0.25);
--silver: #c9c9c9;
--whatsapp: #25D366;
```

## Tipografia

Use fonte moderna:

- `Inter`
- `Poppins`
- `Montserrat`

Sugestão:

- títulos: `Poppins`, peso 700 ou 800;
- textos: `Inter`, peso 400 ou 500.

---

# Requisitos Técnicos

Crie um arquivo único:

```text
index.html
```

Com:

- HTML interno;
- CSS interno dentro de `<style>`;
- JavaScript interno dentro de `<script>`;
- sem backend;
- sem dependências complexas;
- responsivo;
- mobile first;
- funcionamento offline depois de aberto;
- botões de copiar funcionando;
- checklists interativos funcionando;
- progresso salvo em `localStorage`;
- campos preenchíveis salvos em `localStorage`;
- navegação entre módulos;
- boa experiência em celular.

---

# Componentes Interativos Obrigatórios

## 1. Barra de Progresso

No topo do mini app, exiba:

```text
Progresso do Script: 0%
```

O progresso deve aumentar conforme o aluno marca checklists.

Salvar progresso em `localStorage`.

---

## 2. Navegação por Módulos

Crie uma navegação com botões ou cards:

1. Comece Aqui
2. Preparar Atendimento
3. Fluxo da Conversa
4. Primeira Resposta
5. Qualificação
6. Diagnóstico
7. Apresentação da Oferta
8. Como Falar Preço
9. Objeções
10. Fechamento
11. Follow-up
12. Scripts Prontos
13. Simulador
14. Prompts
15. Checklist Final

Ao clicar, rolar até o módulo correspondente.

---

## 3. Cards de Módulos

Cada módulo deve ter:

- número do módulo;
- título;
- explicação prática;
- passo a passo;
- exemplos copiáveis;
- checklist;
- bloco de ação.

---

## 4. Botões de Copiar

Todo script, mensagem pronta e prompt deve ter botão:

```text
Copiar mensagem
```

ou

```text
Copiar script
```

Ao clicar, copiar para área de transferência e mostrar feedback:

```text
Copiado!
```

---

## 5. Checklists Interativos

Cada módulo deve ter checkboxes salvos em `localStorage`.

Exemplo:

```text
[ ] Defini minha oferta principal
[ ] Defini minha palavra de entrada
[ ] Tenho perguntas de qualificação prontas
```

---

## 6. Campos Editáveis

Criar campos preenchíveis para o personal personalizar os scripts:

```text
Meu nome:
Nome da minha oferta:
Meu público:
Meu principal resultado prometido:
Formato do atendimento:
Preço inicial:
Condição de pagamento:
Link de pagamento:
Link do WhatsApp:
Palavra-chave de entrada:
```

Esses dados devem ser salvos no navegador usando `localStorage`.

---

## 7. Simulador de Script

Criar uma seção onde o personal preenche algumas informações e o HTML monta uma mensagem base.

Campos:

- nome do lead;
- objetivo do lead;
- dificuldade principal;
- tipo de acompanhamento;
- preço;
- próximo passo.

Botão:

```text
Gerar mensagem personalizada
```

Resultado:

Um bloco de mensagem pronta com botão copiar.

---

## 8. Acordeões

Use acordeões para:

- objeções;
- scripts por cenário;
- follow-ups;
- erros comuns;
- exemplos de abordagem;
- modelos de diagnóstico.

---

# Estrutura do HTML

---

# 1. Hero / Tela Inicial

## Conteúdo

Título principal:

# **Script de Vendas no WhatsApp**

Subtítulo:

## **Transforme interessados em alunos com uma conversa simples, consultiva e estratégica.**

Texto de apoio:

```text
Use este método para responder leads com clareza, entender o momento da pessoa, apresentar sua solução e conduzir o fechamento sem parecer insistente.
```

Frase forte:

```text
Pare de mandar preço no automático.
Venda depois de entender o problema.
```

Botão principal:

```text
Começar o script
```

Cards rápidos na hero:

- Responda leads com segurança;
- Faça perguntas que vendem;
- Apresente sua oferta com clareza;
- Contorne objeções comuns;
- Faça follow-up sem ser chato.

---

# 2. Seção “Como a Venda no WhatsApp Funciona”

## Objetivo

Explicar que o WhatsApp não é apenas um lugar para passar preço.

É onde o personal transforma interesse em decisão.

## Fluxo Principal

Mostrar visualmente:

```text
Lead chama
↓
Você responde rápido
↓
Faz perguntas certas
↓
Entende dor e objetivo
↓
Diagnostica o problema
↓
Apresenta a solução
↓
Fala preço com contexto
↓
Responde objeções
↓
Faz convite para começar
↓
Faz follow-up
```

## Princípio Central

```text
Antes de vender o plano, venda a consciência do problema.
```

---

# 3. Módulo 1 — Preparar o Atendimento

## Objetivo

Antes de responder leads, o personal precisa ter clareza sobre oferta, preço, condições e perguntas.

Sem isso, cada conversa vira improviso.

## Conteúdo

Explique que o personal precisa definir:

1. Qual oferta ele vende;
2. Para quem vende;
3. Qual resultado principal entrega;
4. Como funciona o acompanhamento;
5. Quanto custa;
6. Quais formas de pagamento aceita;
7. Qual bônus ou condição pode oferecer;
8. Quais perguntas precisa fazer antes de ofertar.

## Campos Editáveis

Criar área “Minha Estrutura de Venda” com campos:

```text
Minha oferta principal:
Meu público:
Resultado principal:
Formato do atendimento:
Duração do acompanhamento:
Preço:
Forma de pagamento:
Bônus:
Garantia ou segurança oferecida:
Link de pagamento:
CTA de fechamento:
```

Salvar em `localStorage`.

## Checklist

- [ ] Defini minha oferta;
- [ ] Defini meu público principal;
- [ ] Defini o resultado que entrego;
- [ ] Defini preço e forma de pagamento;
- [ ] Defini bônus ou condição;
- [ ] Defini meu CTA de fechamento;
- [ ] Tenho perguntas de diagnóstico prontas.

---

# 4. Módulo 2 — O Fluxo da Conversa

## Objetivo

Ensinar o caminho completo de uma conversa de venda.

## Fluxo em 7 Etapas

### Etapa 1 — Receber o Lead

Responder de forma rápida, simpática e direcionada.

### Etapa 2 — Entender o Objetivo

Descobrir o que a pessoa quer: emagrecer, ganhar massa, voltar a treinar, ter rotina, melhorar saúde, etc.

### Etapa 3 — Descobrir a Dor

Entender o que está impedindo o resultado.

### Etapa 4 — Diagnosticar

Mostrar que o problema tem causa e que existe um caminho.

### Etapa 5 — Apresentar a Solução

Explicar o acompanhamento de forma simples.

### Etapa 6 — Falar Preço

Apresentar valor depois de contexto.

### Etapa 7 — Conduzir Decisão

Convidar a pessoa para começar ou responder objeções.

## Visual

Criar timeline horizontal no desktop e vertical no mobile.

## Checklist

- [ ] Sei receber o lead;
- [ ] Sei perguntar o objetivo;
- [ ] Sei descobrir a dor;
- [ ] Sei fazer diagnóstico;
- [ ] Sei apresentar minha solução;
- [ ] Sei falar preço;
- [ ] Sei conduzir decisão.

---

# 5. Módulo 3 — Primeira Resposta

## Objetivo

Evitar respostas frias como:

```text
O plano custa R$...
```

ou

```text
Oi, tudo bem? É consultoria online.
```

A primeira resposta precisa abrir conversa.

## Regra

Nunca comece falando preço.  
Comece entendendo o objetivo.

## Scripts de Primeira Resposta

### Quando o lead vem do post

```text
Boa! Vi que você veio pelo post.
Me conta uma coisa: seu objetivo hoje é emagrecer, ganhar massa ou voltar a treinar com constância?
```

### Quando o lead vem dos stories

```text
Boa! Que bom que respondeu.
Me conta rapidinho: o que mais está te travando hoje nos treinos?
```

### Quando o lead pergunta “quanto custa?”

```text
Te explico sim.
Antes, só pra eu não te passar algo genérico: qual é seu objetivo principal hoje?
```

### Quando o lead manda “tenho interesse”

```text
Boa! Para eu te orientar melhor, me conta: você já treina atualmente ou está começando agora?
```

### Quando o lead vem do WhatsApp sem contexto

```text
Oi! Que bom falar com você.
Para eu entender melhor e te explicar certinho: qual resultado você está buscando hoje?
```

## Checklist

- [ ] Tenho resposta para quem vem do post;
- [ ] Tenho resposta para quem vem dos stories;
- [ ] Tenho resposta para quem pergunta preço;
- [ ] Tenho resposta para quem manda “tenho interesse”;
- [ ] Não começo conversa jogando preço.

---

# 6. Módulo 4 — Qualificação do Lead

## Objetivo

Entender se a pessoa tem fit com o acompanhamento.

A qualificação não deve parecer interrogatório.  
Deve parecer interesse real.

## Perguntas Principais

```text
Qual é seu principal objetivo hoje?
```

```text
Você já treina atualmente ou está parado(a)?
```

```text
Há quanto tempo você tenta alcançar esse resultado?
```

```text
Qual sua maior dificuldade hoje?
```

```text
Quantas vezes por semana você consegue treinar?
```

```text
Você prefere acompanhamento online, presencial ou tanto faz?
```

```text
Você tem alguma limitação, lesão ou restrição?
```

```text
Você pretende começar quando?
```

## Organização das Perguntas

Não mande todas de uma vez.

Use no máximo 2 ou 3 perguntas por mensagem.

## Modelo de Qualificação Leve

```text
Entendi. Me responde só mais duas coisas para eu ver o melhor caminho para você:

1. Você já está treinando hoje ou está parado(a)?
2. Qual sua maior dificuldade: constância, alimentação, treino ou falta de orientação?
```

## Modelo de Qualificação Mais Direta

```text
Boa. Para eu entender se meu acompanhamento faz sentido para você, me responde rapidinho:

1. Qual seu objetivo principal?
2. Quantas vezes por semana você consegue treinar?
3. Você quer começar ainda este mês?
```

## Checklist

- [ ] Perguntei objetivo;
- [ ] Perguntei situação atual;
- [ ] Perguntei dificuldade;
- [ ] Perguntei disponibilidade;
- [ ] Perguntei intenção de início;
- [ ] Não mandei perguntas demais de uma vez.

---

# 7. Módulo 5 — Diagnóstico

## Objetivo

Transformar as respostas do lead em percepção de valor.

Diagnóstico é quando o personal mostra que entendeu o problema e aponta o caminho.

## Fórmula do Diagnóstico

```text
Pelo que você me contou...
o principal problema parece ser...
isso geralmente acontece porque...
o caminho ideal seria...
```

## Exemplos de Diagnóstico

### Para pessoa sem constância

```text
Pelo que você me contou, o principal problema não parece ser falta de vontade.
Parece ser falta de uma rotina de treino que caiba na sua semana.

Quando o treino não se adapta à rotina da pessoa, ela começa animada, mas não consegue manter.
O ideal seria montar algo possível de seguir e ir ajustando conforme sua evolução.
```

### Para pessoa que treina e não vê resultado

```text
Pelo que você me contou, você já tem esforço.
O que parece estar faltando é direção.

Quando a pessoa treina sem progressão, sem ajuste e sem um plano claro, ela até cansa, mas não necessariamente evolui.
O ideal seria organizar um treino com objetivo, frequência e acompanhamento.
```

### Para pessoa que quer emagrecer

```text
Pelo que você me falou, seu desafio não é só treinar.
É conseguir manter uma rotina que ajude no emagrecimento sem depender de motivação todos os dias.

O caminho ideal é um plano simples, ajustado à sua realidade e acompanhado de perto.
```

### Para iniciante

```text
Pelo que você me contou, você precisa começar com segurança e clareza.
O erro de muita gente é copiar treino pronto e acabar se frustrando ou até se machucando.

O ideal é começar com um plano adaptado ao seu nível e ir evoluindo aos poucos.
```

## Checklist

- [ ] Usei as informações do lead;
- [ ] Mostrei que entendi a dor;
- [ ] Expliquei a causa do problema;
- [ ] Apontei um caminho;
- [ ] Não diagnostiquei de forma genérica;
- [ ] Não prometi resultado impossível.

---

# 8. Módulo 6 — Apresentação da Oferta

## Objetivo

Apresentar o acompanhamento como solução para o problema diagnosticado.

## Regra

A oferta deve ser simples, clara e conectada ao que o lead falou.

## Fórmula da Apresentação

```text
No meu acompanhamento, eu te ajudo com...
Funciona assim...
A ideia é...
Para o seu caso, faria sentido porque...
```

## Modelo Geral

```text
No meu acompanhamento, eu monto um plano de treino personalizado de acordo com seu objetivo, rotina e nível atual.

A ideia é você não ficar mais treinando no escuro.
Eu organizo o caminho, acompanho sua evolução e faço os ajustes necessários conforme você for avançando.

Para o seu caso, faz sentido porque você precisa de um plano que caiba na sua rotina e te dê direção.
```

## Modelo Para Emagrecimento

```text
No seu caso, o acompanhamento seria focado em emagrecimento com uma rotina possível de manter.

Eu monto seus treinos de acordo com seu nível, sua rotina e sua disponibilidade, e vou ajustando conforme sua evolução.

A ideia é parar de depender de motivação e ter um plano claro para seguir.
```

## Modelo Para Hipertrofia

```text
No seu caso, o foco seria ganho de massa com treino estruturado e progressão.

Eu organizo seu treino de acordo com seu nível, frequência e objetivo, para você parar de treinar aleatório e começar a evoluir com mais direção.
```

## Modelo Para Iniciante

```text
Como você está começando agora, o mais importante é criar uma base segura.

Eu monto um plano simples, progressivo e adaptado para você evoluir sem se sentir perdido(a) na academia.
```

## Checklist

- [ ] Expliquei como funciona;
- [ ] Conectei a oferta à dor do lead;
- [ ] Falei de benefícios concretos;
- [ ] Evitei explicação longa demais;
- [ ] Deixei claro o próximo passo.

---

# 9. Módulo 7 — Como Falar Preço Sem Travar

## Objetivo

Ensinar o personal a falar preço com contexto, sem parecer inseguro.

## Erro Comum

Mandar apenas:

```text
É R$200.
```

Isso transforma a venda em comparação de preço.

## Regra

Preço precisa vir junto com valor, contexto e próximo passo.

## Estrutura Para Falar Preço

```text
O acompanhamento inclui...
Funciona por...
O investimento é...
E para começar...
```

## Modelo Geral

```text
O acompanhamento inclui treino personalizado, ajustes conforme sua evolução e suporte para você não ficar perdido(a).

Funciona por [duração/período].

O investimento é de R$[valor] por [período].

Para começar, eu preciso só confirmar seus dados e já organizo seu primeiro passo.
```

## Modelo Com Parcelamento

```text
O acompanhamento fica R$[valor à vista] ou [condição parcelada].

Ele inclui [principais entregas].

Se fizer sentido para você, eu já te envio o próximo passo para começarmos.
```

## Modelo Com Comparação de Valor

```text
Pensando que você vai ter um plano montado para sua rotina e acompanhamento durante [período], o investimento fica R$[valor].

A ideia é justamente você parar de perder tempo tentando sozinho(a) e ter um caminho claro para seguir.
```

## Modelo Para Quem Pergunta Preço Logo de Cara

```text
Te passo sim.

Só para eu te explicar o plano certo e não te mandar algo genérico: você busca mais emagrecimento, ganho de massa ou voltar a treinar com constância?
```

Depois de qualificar, usar:

```text
Pelo que você me contou, o plano que mais faz sentido é o [nome do plano].

Ele inclui [entregas principais] e o investimento é R$[valor].

Se fizer sentido, já posso te explicar o próximo passo para começar.
```

## Checklist

- [ ] Falei preço com contexto;
- [ ] Expliquei o que está incluso;
- [ ] Relacionei valor ao problema do lead;
- [ ] Não mandei preço seco;
- [ ] Fiz convite para próximo passo.

---

# 10. Módulo 8 — Objeções Mais Comuns

## Objetivo

Ensinar respostas simples para objeções sem brigar com o lead.

## Regra

Objeção não é ataque.  
É dúvida, medo ou falta de clareza.

## Estrutura Para Responder Objeções

```text
Entendo você.
Reforço o ponto principal.
Mostro uma nova perspectiva.
Convido para próximo passo.
```

---

## Objeção 1 — “Está caro”

```text
Entendo.

E é normal pensar no valor antes de começar.
Mas pelo que você me contou, o ponto é que você já tentou algumas vezes e ainda não conseguiu manter resultado.

A ideia do acompanhamento é justamente te dar direção para não continuar perdendo tempo tentando sozinho(a).

Se você quiser, posso te mostrar a opção mais simples para começar.
```

---

## Objeção 2 — “Vou pensar”

```text
Claro, sem problema.

Só para eu entender e te ajudar melhor: o que pesa mais para você decidir hoje?
É o valor, tempo, insegurança de começar ou dúvida se vai conseguir manter?
```

---

## Objeção 3 — “Não tenho tempo”

```text
Entendo.

Justamente por isso o acompanhamento pode fazer sentido.
A ideia não é te passar um treino impossível, mas montar algo que caiba na sua rotina real.

Mesmo com poucos dias na semana, dá para organizar um plano melhor do que tentar fazer tudo sem direção.
```

---

## Objeção 4 — “Tenho medo de não conseguir”

```text
Eu entendo.

Muita gente sente isso porque já começou outras vezes e parou.
Por isso o plano precisa ser adaptado ao seu nível e à sua rotina, não baseado em algo impossível de manter.

A ideia é começar de um jeito possível e evoluir aos poucos.
```

---

## Objeção 5 — “Vou ver e te aviso”

```text
Combinado.

Só para eu saber como te orientar: você está mais perto de começar agora ou ainda está só pesquisando possibilidades?
```

---

## Objeção 6 — “Preciso falar com meu marido/esposa”

```text
Claro, faz sentido.

Para te ajudar a explicar melhor, posso resumir em uma mensagem simples o que está incluso e como funcionaria para você.
```

---

## Objeção 7 — “Agora não posso”

```text
Entendo.

Me diz uma coisa: você pretende começar em breve ou acha melhor eu te chamar daqui alguns dias para ver se faz sentido?
```

---

## Objeção 8 — “Já tentei e não consegui”

```text
Entendo.

E isso acontece muito quando a pessoa tenta seguir algo que não foi feito para a realidade dela.
O ponto aqui é justamente montar um caminho possível, considerando sua rotina, seu nível e suas dificuldades.
```

## Checklist

- [ ] Respondi sem discutir;
- [ ] Validei a preocupação;
- [ ] Reforcei o valor;
- [ ] Fiz uma pergunta ou convite;
- [ ] Não pressionei de forma agressiva;
- [ ] Não prometi resultado garantido.

---

# 11. Módulo 9 — Fechamento

## Objetivo

Ensinar o personal a conduzir o lead para decisão.

## Regra

Não termine a apresentação com silêncio.

Sempre finalize com uma pergunta de avanço.

## Perguntas de Fechamento

```text
Faz sentido para você começar dessa forma?
```

```text
Quer que eu te envie o próximo passo para garantir sua vaga?
```

```text
Você prefere começar ainda essa semana ou na próxima?
```

```text
Quer que eu já organize seu início por aqui?
```

```text
Posso te enviar as informações para começar?
```

## Modelo de Fechamento Simples

```text
Pelo que você me contou, esse acompanhamento faz bastante sentido para o seu momento.

Se você quiser começar, eu já te envio o próximo passo e organizo tudo para você iniciar ainda essa semana.
```

## Modelo de Fechamento com Vaga

```text
Hoje eu consigo encaixar mais [número] pessoas nesse acompanhamento.

Se fizer sentido para você, posso separar sua vaga e te mandar o próximo passo.
```

## Modelo de Fechamento com Escolha

```text
Para o seu caso, temos duas possibilidades:

1. Começar com o acompanhamento [opção 1].
2. Entrar no plano [opção 2].

Pelo que você me contou, eu indicaria a primeira opção.
Quer seguir por ela?
```

## Checklist

- [ ] Fiz uma pergunta de avanço;
- [ ] Mostrei o próximo passo;
- [ ] Evitei terminar com “qualquer coisa me chama”;
- [ ] Dei segurança para começar;
- [ ] Não pressionei de forma exagerada.

---

# 12. Módulo 10 — Follow-up Sem Ser Chato

## Objetivo

Ensinar o personal a retomar conversas sem parecer insistente.

## Regra

Follow-up não é cobrança.  
É continuação da conversa.

## Quando Fazer Follow-up

- quando a pessoa pediu para pensar;
- quando visualizou e não respondeu;
- quando perguntou preço e sumiu;
- quando demonstrou interesse, mas não avançou;
- quando interagiu nos stories depois da conversa;
- quando disse que começaria depois.

## Follow-up 1 — No mesmo dia

```text
Passando só para saber se ficou alguma dúvida sobre o acompanhamento ou sobre como funcionaria para você.
```

## Follow-up 2 — No dia seguinte

```text
Oi, [nome]. Pensei no que você me contou ontem sobre [dor/objetivo].

Acho que o principal para você agora seria começar com algo simples e possível de manter.

Ficou alguma dúvida que eu possa te ajudar?
```

## Follow-up 3 — Depois de alguns dias

```text
Oi, [nome]. Tudo bem?

Na última vez você comentou que queria [objetivo].
Você ainda pensa em começar ou prefere deixar para outro momento?
```

## Follow-up Para Quem Achou Caro

```text
Oi, [nome]. Passando só para te dizer que, se o plano completo não for o melhor momento agora, posso te mostrar uma opção mais simples para começar.
```

## Follow-up Para Quem Disse “Vou Pensar”

```text
Oi, [nome]. Você conseguiu pensar melhor sobre o acompanhamento?

Me fala com sinceridade: o que ainda está te deixando em dúvida?
```

## Checklist

- [ ] Fiz follow-up com contexto;
- [ ] Não cobrei de forma seca;
- [ ] Usei o nome da pessoa;
- [ ] Retomei a dor ou objetivo;
- [ ] Fiz uma pergunta simples;
- [ ] Dei espaço para resposta.

---

# 13. Módulo 11 — Scripts Prontos Por Cenário

## Objetivo

Criar uma biblioteca prática de mensagens prontas para copiar, adaptar e enviar.

Cada script deve ter botão de copiar.

---

## Cenário 1 — Lead Veio Pelo Instagram

```text
Boa! Vi que você veio pelo Instagram.

Me conta uma coisa: seu objetivo hoje é emagrecer, ganhar massa, voltar a treinar ou melhorar sua rotina?
```

---

## Cenário 2 — Lead Pediu Informações

```text
Claro, te explico sim.

Antes, para eu te passar a orientação certa: você já treina hoje ou está começando agora?
```

---

## Cenário 3 — Lead Pediu Preço

```text
Te passo sim.

Só para eu não te mandar algo genérico: qual é seu objetivo principal hoje e quantas vezes por semana você consegue treinar?
```

---

## Cenário 4 — Lead Quer Emagrecer

```text
Entendi.

Para emagrecimento, o mais importante é ter um plano que caiba na sua rotina e que você consiga manter.

Me conta: sua maior dificuldade hoje é alimentação, constância, treino ou falta de orientação?
```

---

## Cenário 5 — Lead Quer Ganhar Massa

```text
Boa.

Para ganho de massa, o treino precisa ter estrutura, progressão e ajuste.
Você já treina hoje ou ainda está começando?
```

---

## Cenário 6 — Lead Está Parado

```text
Entendi.

Nesse caso, o ideal é começar com um plano simples e progressivo, para você voltar sem se sobrecarregar.

Quantas vezes por semana você conseguiria treinar hoje?
```

---

## Cenário 7 — Lead Tem Pouco Tempo

```text
Entendo.

Justamente por isso o treino precisa ser adaptado à sua rotina, não o contrário.

Hoje você teria quantos dias por semana disponíveis para treinar?
```

---

## Cenário 8 — Lead Sumiu

```text
Oi, [nome]. Tudo bem?

Passando só para saber se ficou alguma dúvida sobre o acompanhamento ou se prefere que eu te explique de uma forma mais simples.
```

---

## Cenário 9 — Lead Interagiu Depois de Sumir

```text
Vi que você respondeu ali nos stories.

Pelo que você tinha me contado sobre [objetivo], acho que ainda faz sentido organizar um plano para você.

Quer que eu te mostre o caminho mais simples para começar?
```

---

## Cenário 10 — Lead Quer Começar

```text
Perfeito.

Então o próximo passo é [explique o próximo passo: pagamento, avaliação, formulário ou agendamento].

Assim que você confirmar, eu já organizo seu início e te passo as primeiras orientações.
```

---

# 14. Módulo 12 — Simulador de Mensagem

## Objetivo

Criar uma ferramenta dentro do HTML para gerar uma mensagem personalizada.

## Campos do Simulador

```text
Nome do lead:
Objetivo do lead:
Dificuldade principal:
Situação atual:
Tipo de plano indicado:
Preço:
Próximo passo:
```

## Resultado Gerado

O sistema deve montar algo como:

```text
Oi, [nome]. Pelo que você me contou, seu objetivo é [objetivo] e hoje sua maior dificuldade é [dificuldade].

O que faz mais sentido para você é um acompanhamento com [tipo de plano], porque assim conseguimos montar um caminho adaptado à sua rotina e ao seu nível atual.

Esse plano funciona com [explicação curta] e o investimento é de R$[preço].

Se fizer sentido para você, o próximo passo é [próximo passo].
```

Botão:

```text
Copiar mensagem personalizada
```

---

# 15. Módulo 13 — Prompts Para ChatGPT

Criar seção com prompts para o personal gerar scripts próprios.

Cada prompt com botão copiar.

---

## Prompt 1 — Criar Script Para Minha Oferta

```text
Você é um especialista em vendas consultivas pelo WhatsApp para personal trainers.

Crie um script completo para vender minha oferta.

Minha oferta:
[descreva]

Meu público:
[descreva]

Meu preço:
[descreva]

Meu formato de atendimento:
[online, presencial ou híbrido]

Meu principal diferencial:
[descreva]

Quero um script com:
1. primeira resposta;
2. perguntas de qualificação;
3. diagnóstico;
4. apresentação da solução;
5. forma de falar preço;
6. fechamento;
7. follow-up;
8. respostas para objeções comuns.
```

---

## Prompt 2 — Melhorar Minha Resposta

```text
Você é um especialista em vendas pelo WhatsApp.

Melhore a resposta abaixo para ficar mais clara, natural e persuasiva, sem parecer forçada.

Minha resposta atual:
[cole a resposta]

Contexto da conversa:
[explique o contexto]

Objetivo da mensagem:
[ex: qualificar, apresentar oferta, responder objeção, fazer follow-up, fechar]

Crie 3 versões:
1. mais direta;
2. mais consultiva;
3. mais premium.
```

---

## Prompt 3 — Responder Objeção

```text
Você é um especialista em vendas consultivas para personal trainers.

Me ajude a responder esta objeção no WhatsApp:

Objeção do lead:
[cole a objeção]

Contexto:
[explique o que o lead quer e o que já foi conversado]

Minha oferta:
[descreva]

Crie uma resposta que:
1. valide a preocupação;
2. reforce o valor do acompanhamento;
3. não pareça agressiva;
4. faça uma pergunta ou convite para avançar.
```

---

## Prompt 4 — Criar Follow-up

```text
Você é um especialista em follow-up pelo WhatsApp.

Crie uma mensagem de follow-up para este lead.

Contexto:
[explique o que aconteceu]

O lead disse:
[cole a última mensagem]

Minha oferta:
[descreva]

Objetivo:
retomar a conversa sem parecer insistente.

Crie 5 opções de follow-up:
1. curto;
2. consultivo;
3. com retomada da dor;
4. com opção mais simples;
5. com pergunta direta.
```

---

## Prompt 5 — Diagnóstico Personalizado

```text
Você é um personal trainer especialista em venda consultiva.

Com base nas respostas do lead abaixo, crie um diagnóstico simples para eu enviar no WhatsApp.

Respostas do lead:
[cole as respostas]

Minha oferta:
[descreva]

Crie:
1. diagnóstico do problema;
2. explicação simples da causa;
3. caminho recomendado;
4. transição para apresentar meu acompanhamento.
```

---

# 16. Erros Comuns no WhatsApp

Criar seção com cards de erros.

## Erro 1 — Mandar preço rápido demais

Consequência: o lead compara preço, não valor.

## Erro 2 — Falar demais sobre você

Consequência: a conversa não conecta com a dor do lead.

## Erro 3 — Não fazer perguntas

Consequência: você apresenta oferta genérica.

## Erro 4 — Responder seco

Consequência: o lead perde interesse.

## Erro 5 — Não fazer follow-up

Consequência: você perde leads que ainda estavam pensando.

## Erro 6 — Encerrar com “qualquer coisa me chama”

Consequência: a pessoa não avança.

## Erro 7 — Prometer resultado garantido

Consequência: cria expectativa perigosa e pouco profissional.

## Erro 8 — Pressionar demais

Consequência: a pessoa sente desespero e se afasta.

---

# 17. Checklist Final

Criar checklist final interativo:

- [ ] Defini minha oferta principal;
- [ ] Defini meu público;
- [ ] Defini meu preço;
- [ ] Defini meu CTA;
- [ ] Tenho primeira resposta pronta;
- [ ] Tenho perguntas de qualificação;
- [ ] Sei fazer diagnóstico;
- [ ] Sei apresentar minha oferta;
- [ ] Sei falar preço com contexto;
- [ ] Tenho respostas para objeções;
- [ ] Tenho mensagens de follow-up;
- [ ] Tenho scripts por cenário;
- [ ] Testei o simulador;
- [ ] Copiei meus scripts principais;
- [ ] Estou pronto para responder leads com mais segurança.

Mensagem de conclusão:

```text
Seu script está pronto.
Agora você não precisa improvisar toda vez que um lead chama.
```

Frase final:

```text
Venda no WhatsApp não é convencer à força.
É conduzir uma conversa que faz a pessoa enxergar que precisa de direção.
```

---

# Requisitos de UX

## O HTML Deve Ter

- layout mobile first;
- hero impactante;
- cards com glassmorphism;
- elementos visuais de chat;
- bolhas de conversa;
- botões de copiar;
- checklists salvos;
- campos editáveis salvos;
- barra de progresso;
- acordeões;
- navegação por módulos;
- simulador de mensagem;
- prompts prontos;
- animações suaves;
- design premium;
- leitura fácil;
- linguagem prática;
- aparência de produto pago.

## O HTML Não Deve Ter

- excesso de teoria;
- linguagem agressiva;
- promessa de resultado garantido;
- manipulação emocional pesada;
- layout de artigo simples;
- dependência de backend;
- scripts com tom robótico;
- mensagens muito longas;
- estética amadora.

---

# Passo a Passo Técnico Para o Codex

## Passo 1 — Criar Estrutura Base

Criar `index.html` com:

- `<!DOCTYPE html>`;
- `<html lang="pt-BR">`;
- `<head>`;
- meta viewport;
- title;
- Google Font;
- CSS interno;
- body com app container;
- JS interno no final.

---

## Passo 2 — Criar CSS Global

Configurar:

- variáveis CSS;
- reset básico;
- body dark;
- background com gradientes;
- cards glass;
- botões;
- grid responsivo;
- tipografia;
- espaçamentos;
- estilos mobile first;
- bolhas de conversa estilo WhatsApp;
- badges;
- barras de progresso.

---

## Passo 3 — Criar Hero

Criar a tela inicial com:

- badge “Order Bump de Conversão”;
- título;
- subtítulo;
- frase forte;
- botão começar;
- cards de benefícios.

---

## Passo 4 — Criar Navegação

Criar menu sticky ou barra horizontal no topo com âncoras para módulos.

Em mobile, usar scroll horizontal.

---

## Passo 5 — Criar Progresso

Criar barra de progresso baseada nos checkboxes marcados.

Usar JS para:

- contar checkboxes;
- contar marcados;
- calcular porcentagem;
- atualizar barra;
- salvar estado.

---

## Passo 6 — Criar Módulos

Criar cada módulo como `<section>` com `id`.

Cada módulo deve ter:

- tag pequena;
- título;
- texto de introdução;
- cards internos;
- scripts copiáveis;
- checklist;
- bloco de ação.

---

## Passo 7 — Criar Campos Editáveis

No módulo “Preparar Atendimento”, criar inputs ou textareas para:

- oferta;
- público;
- resultado;
- formato;
- preço;
- forma de pagamento;
- bônus;
- link;
- CTA.

Salvar automaticamente em `localStorage`.

---

## Passo 8 — Criar Botões de Copiar

Para cada bloco de script:

- copiar texto;
- exibir “Copiado!”;
- voltar ao texto original depois de 2 segundos.

---

## Passo 9 — Criar Acordeões

Criar acordeões para:

- objeções;
- scripts por cenário;
- prompts;
- erros comuns;
- follow-ups.

---

## Passo 10 — Criar Simulador

Criar formulário com campos:

- nome;
- objetivo;
- dificuldade;
- situação atual;
- plano indicado;
- preço;
- próximo passo.

Ao clicar em “Gerar mensagem personalizada”, gerar uma mensagem dentro de um bloco copiável.

Salvar os dados em `localStorage`.

---

## Passo 11 — Criar Checklist Final

No fim, criar checklist final interativo.

Adicionar mensagem de conclusão quando 100% dos itens forem marcados:

```text
Parabéns. Seu script de vendas está pronto para ser usado.
```

---

## Passo 12 — Revisar Responsividade

Garantir que:

- tudo funciona bem em 360px de largura;
- botões não quebram;
- textos têm boa leitura;
- cards empilham no mobile;
- navegação não estoura a tela;
- scripts são fáceis de copiar;
- checkboxes são fáceis de clicar;
- simulador funciona no celular.

---

## Passo 13 — Revisar Conteúdo

Antes de finalizar, conferir:

- o conteúdo está focado em WhatsApp;
- os scripts são práticos;
- a venda é consultiva;
- não há promessa de resultado garantido;
- não há linguagem manipulativa;
- as mensagens parecem naturais;
- o personal consegue usar no mesmo dia.

---

# Resultado Esperado

Ao final, o HTML deve entregar uma experiência onde o personal consegue:

1. preparar sua estrutura de atendimento;
2. responder leads com segurança;
3. fazer perguntas certas;
4. diagnosticar o problema;
5. apresentar sua oferta;
6. falar preço com contexto;
7. responder objeções;
8. fazer follow-up;
9. copiar scripts prontos;
10. gerar mensagens personalizadas;
11. usar o WhatsApp como ferramenta real de conversão.

O produto deve deixar claro:

```text
O objetivo não é pressionar o lead.
O objetivo é conduzir uma conversa clara, consultiva e estratégica até a decisão.
```
