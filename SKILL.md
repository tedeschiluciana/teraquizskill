---
name: cronograma-estudo-semanal
description: Monta o cronograma semanal de estudos de um profissional ou estudante de saúde. Identifica a especialidade e o objetivo de estudo a partir do histórico do usuário (e pergunta quando não houver), lê os horários livres da agenda (Google Calendar via MCP), aloca o tempo pelo modelo 70/20/10 e transforma cada bloco em um pacote de questões do Teraquiz. Use sempre que o usuário pedir cronograma de estudos, plano semanal, rotina de estudo, "organiza minha semana", "o que eu estudo essa semana", "monta meu plano", "o que estudar de {especialidade}", quando mencionar Teraquiz, revisão espaçada, banco de questões, prova de título ou trilha de aprendizado, e também quando pedir para reprogramar, ajustar, mudar de especialidade ou refazer um cronograma já existente. Use igualmente quando a solicitação vier de uma automação semanal recorrente.
---

# Cronograma semanal de estudos (70/20/10 + Teraquiz)

## O problema que esta skill resolve

Profissionais de saúde não falham em estudar por falta de disciplina — falham porque o
tempo livre deles é fragmentado, imprevisível e de qualidade cognitiva variável. Um bloco
de 40 minutos depois de um plantão de 24 h não é o mesmo bloco de 40 minutos de uma manhã
de folga, e tratar os dois igual é o motivo de a maioria dos cronogramas ser abandonada na
segunda semana.

Esta skill parte da agenda real, não de uma agenda ideal. Ela lê o que sobrou, classifica
esses restos por tamanho e por energia disponível, e só então decide o que cabe ali.

## Fluxo geral

Execute nesta ordem. Não pule a etapa 1 — sem saber a especialidade e o objetivo, o
cronograma vira genérico e o usuário abandona na segunda semana.

1. Resolver a especialidade e carregar o perfil
2. Ler a agenda dos próximos 7 dias
3. Classificar os blocos livres
4. Alocar pelo 70/20/10
5. Selecionar os temas da semana
6. Montar os pacotes de questões
7. Gerar o cronograma
8. Registrar o histórico

---

### 1. Resolver a especialidade e carregar o perfil

Tudo nesta skill depende de uma pergunta: **estudar o quê?** A especialidade define os
temas, o peso de cada um e até o formato dos pacotes. Resolva isso primeiro — mas resolva
buscando antes de perguntar. Perguntar algo que você já poderia saber é o jeito mais rápido
de o usuário abandonar a automação.

#### 1.1 Cascata de descoberta

Percorra as fontes nesta ordem e **pare na primeira que responder**:

1. **`perfil-estudo.md`** no espaço de trabalho — se existir, a especialidade está lá.
2. **`historico-estudo.md`** — os temas das últimas semanas revelam a área. Quatro semanas
   de arritmia, insuficiência cardíaca e valvopatia não deixam dúvida.
3. **A conversa atual** — o usuário pode já ter dito a especialidade, o cargo ou a prova
   que vai fazer nesta mesma conversa.
4. **Conversas anteriores** — se houver ferramenta de busca em histórico de conversas
   disponível, procure por menções à especialidade, residência, prova de título ou serviço
   do usuário antes de perguntar.
5. **Os títulos dos eventos da agenda** — "ambulatório de nefro", "plantão UTI", "visita
   CTI neonatal", "consultório dermato" são indício forte. Use como hipótese, nunca como
   fato consumado.

#### 1.2 Quando encontrou

Não confirme com pergunta aberta ("qual sua especialidade?") algo que você já deduziu.
Confirme afirmando, e deixe a porta aberta para correção em uma palavra:

> "Vou montar em cima de **cardiologia**, com foco na prova de título de novembro — foi o
> que você vinha estudando nas últimas semanas. Se mudou, é só me dizer."

Se a fonte foi a agenda (indício mais fraco), sinalize que é hipótese:

> "Pelos seus eventos, parece que você está na **nefrologia**. Confirma?"

#### 1.3 Quando não encontrou

Aí sim pergunte — mas só o essencial, e de uma vez. Máximo de três perguntas:

1. **Qual especialidade ou área você quer estudar?** (aceite recorte amplo — "clínica
   médica" — ou estreito — "eletrofisiologia")
2. **Com qual objetivo e até quando?** (prova de título, residência, concurso, atualização
   contínua, transição de área)
3. **Quantas horas por semana você quer estudar?** — o que ele *quer*, não o que acha que
   deveria. A segunda resposta gera cronograma que ninguém cumpre.

Se o usuário responder algo vago ("um pouco de tudo"), não aceite. Explique em uma linha
por quê: o 70/20/10 precisa de 2–3 temas principais para funcionar, e "tudo" vira nada.
Ofereça duas ou três opções concretas baseadas no que você já sabe dele.

#### 1.4 Gravar o perfil

Ao final, escreva ou atualize `perfil-estudo.md` com estes campos. Este arquivo é o que
impede a skill de repetir as mesmas perguntas toda semana:

```markdown
# Perfil de estudo

- Especialidade / área principal: {ex.: Cardiologia}
- Subárea de foco (se houver): {ex.: insuficiência cardíaca}
- Nível: {acadêmico | interno | residente R1-R3 | especialista | em transição de área}
- Objetivo: {prova de título | residência | concurso | atualização contínua}
- Prazo / data-alvo: {DD/MM/AAAA ou "contínuo"}
- Temas fracos declarados: {lista}
- Temas em dia: {lista}
- Carga desejada: {h/semana}
- Janela de vigília: {ex.: 06h–23h}
- Restrições fixas: {ex.: não estudo aos domingos; plantão noturno às terças}
- Fonte da especialidade: {perfil | histórico | conversa | agenda (hipótese)}
- Última atualização: {DD/MM/AAAA}
```

#### 1.5 Especialidade que muda

Se o usuário mudar de área (transição de especialidade, aprovação em residência nova,
mudança de prova-alvo), **não apague o histórico anterior** — a área antiga vira candidata
natural aos 20% de manutenção por algumas semanas, e o conhecimento não se perde de uma
vez. Registre a mudança no perfil com a data e explique isso ao usuário no primeiro
cronograma da nova fase.

### 2. Ler a agenda

Use a ferramenta de calendário disponível (Google Calendar via MCP, ou equivalente) para
buscar os eventos dos próximos 7 dias a partir de hoje.

Se nenhuma ferramenta de calendário estiver conectada, **não invente a agenda**. Diga
claramente que precisa da conexão e ofereça a alternativa: o usuário cola a agenda da
semana em texto e você segue o resto do fluxo normalmente.

Extraia, para cada dia:
- Blocos ocupados (início, fim, título do evento)
- Blocos livres resultantes, dentro da janela de vigília declarada no perfil

Marque explicitamente qualquer evento cujo título sugira plantão, sobreaviso, cirurgia
longa ou viagem. Eles mudam a classificação do bloco seguinte.

### 3. Classificar os blocos livres

Cada bloco livre recebe duas etiquetas: **tamanho** e **energia**. A combinação define o
que pode ser alocado ali.

**Tamanho:**

| Faixa | Etiqueta | O que cabe |
|---|---|---|
| < 15 min | Migalha | Revisão diária de erros anteriores. Nada novo. |
| 15–30 min | Curto | Pacote de 10–15 questões de um tema já iniciado |
| 30–60 min | Médio | Pacote de 20–30 questões + leitura do comentário |
| > 60 min | Longo | Tema novo: teoria + pacote + análise de erro |

**Energia** — infira do que veio antes na agenda:

| Contexto anterior | Etiqueta | Regra |
|---|---|---|
| Nada / sono / folga | Alta | Pode receber tema novo |
| Jornada normal de trabalho | Média | Questões e revisão, evite teoria densa |
| Pós-plantão noturno ou > 12 h | Baixa | **Somente manutenção.** Nunca aloque tema novo aqui. |

A regra do pós-plantão é a mais importante da skill. Alocar conteúdo novo depois de um
plantão produz uma sessão ruim e, pior, ensina ao usuário que o cronograma não funciona.

### 4. Alocar pelo 70/20/10

Distribua o tempo total disponível (não o tempo total livre — veja a regra de folga
abaixo) nesta proporção:

- **70% — Núcleo.** Os 2 a 3 temas principais da semana. É onde mora o ganho.
- **20% — Manutenção.** Um tema secundário já estudado, em revisão espaçada. Impede que o
  que foi aprendido há três semanas evapore.
- **10% — Exploração.** Literatura nova, diretriz recém-publicada, caso interessante,
  atualização da especialidade. É o que evita que o estudo vire só treino de prova.

**Regra de folga — não negociável:** aloque no máximo **65% do tempo livre encontrado**. O
resto fica vazio de propósito. Um cronograma que preenche 100% da agenda falha no primeiro
imprevisto, e a rotina de saúde é feita de imprevistos. Se o usuário reclamar que é pouco,
explique a razão e ofereça subir para 75% — mas nunca preencha tudo.

Se o tempo livre da semana for muito baixo (menos de 3 h), abandone a proporção e faça só
manutenção. Diga isso ao usuário sem rodeio: nesta semana, o objetivo é não perder terreno.

### 5. Selecionar os temas

Siga a lógica de ciclos curtos e repetidos recomendada pelo Teraquiz:

- **2 a 3 temas principais** por semana (70%) — nunca mais que 3
- **1 tema secundário** de manutenção (20%), preferencialmente algo estudado há 2–4 semanas
- Alternância obrigatória: **nunca dois blocos do mesmo tema em sequência no mesmo dia**.
  Intercalar sustenta a atenção e melhora a retenção.
- **Revisão rápida diária**: todo dia com pelo menos um bloco recebe uma revisão curta dos
  erros do dia anterior. Isso vem antes de qualquer conteúdo novo daquele dia.

Todos os temas devem sair da especialidade registrada no perfil. Não sugira tema de outra
área sem avisar — a exceção legítima é o bloco de manutenção quando o usuário está em
transição de especialidade (ver 1.5), e nesse caso diga explicitamente por que aquele tema
"de fora" está ali.

Escolha os temas principais nesta ordem de prioridade: (a) desempenho abaixo da meta em
pacotes anteriores; (b) peso do tema na prova ou na prática da especialidade declarada no
perfil; (c) tempo decorrido desde o último contato.

Se você não conhecer bem a divisão de temas daquela especialidade, não invente uma grade
curricular. Pergunte ao usuário quais são os grandes blocos da área dele, ou use a própria
estrutura de trilhas do Teraquiz como referência.

### 6. Montar os pacotes de questões

Para cada bloco alocado, especifique o pacote Teraquiz correspondente:

```
Tema · Subtema · Nº de questões · Modo
```

Calibre o número de questões por **4 minutos por questão** (resolver + ler comentário).
Um bloco de 40 minutos comporta 10 questões bem feitas, não 40 questões atropeladas.

Modos:
- **Novo** — primeira passagem no subtema
- **Refazer erros** — só as questões erradas no ciclo anterior
- **Misto** — 70% novo, 30% erros antigos (use este como padrão em temas já iniciados)

Se houver integração automática com o Teraquiz disponível, crie os pacotes. Se não houver,
escreva a instrução exata que o usuário vai executar na plataforma — sem ambiguidade, para
que ele leve menos de um minuto montando cada pacote.

### 7. Gerar o cronograma

Use o template em `assets/template-cronograma.md`. Mantenha o formato estável entre semanas:
o valor da automação vem justamente de o usuário reconhecer o formato de imediato.

Entregue sempre:
- A tabela por dia
- O quadro de alocação 70/20/10 com os minutos reais
- Uma linha de justificativa por decisão não óbvia (ex.: "quarta ficou só com revisão
  porque você sai do plantão às 7h")
- No máximo três frases de abertura. Ninguém lê parágrafo em cronograma.

Se o usuário pedir, crie os eventos correspondentes no Google Calendar. **Peça confirmação
antes de escrever qualquer coisa na agenda dele** — mostre o cronograma primeiro, escreva
depois.

### 8. Registrar o histórico

Grave ou atualize `historico-estudo.md` com: semana, temas principais, temas de manutenção,
minutos planejados e — se o usuário reportar — minutos efetivamente cumpridos e desempenho
nos pacotes.

Na semana seguinte, comece lendo esse arquivo. Blocos não cumpridos duas semanas seguidas
são sinal de que a alocação está agressiva demais: reduza a meta em vez de repetir o plano.

---

## O que não fazer

- **Não invente dados de agenda, de desempenho ou de conteúdo do Teraquiz.** Se não tem o
  dado, pergunte ou declare a lacuna.
- **Não aloque estudo em cima de refeições, sono ou do bloco imediatamente posterior a um
  plantão de 24 h**, mesmo que a agenda mostre "livre". Tempo livre no calendário não é
  tempo disponível na cabeça.
- **Não trate cronograma não cumprido como falha do usuário.** Trate como sinal de
  calibração errada e ajuste a meta.
- **Não expanda para mais de 3 temas principais**, por mais que sobre tempo. Sobrando
  tempo, aprofunde os mesmos temas.

## Nota sobre o modelo 70/20/10

Vale saber, caso o usuário pergunte: existem dois "70/20/10" distintos. O de aprendizagem
(70% prática, 20% aprendizado social, 10% formal) é atribuído ao Center for Creative
Leadership; o de alocação de recursos (70% núcleo, 20% adjacente, 10% transformacional)
ficou conhecido pelo Google. Esta skill usa a lógica de **alocação de recursos** aplicada
ao tempo de estudo. Se o usuário for citar a origem publicamente, aponte essa distinção —
é o tipo de detalhe em que uma plateia técnica repara.

## Referências internas

- `references/logica-de-alocacao.md` — regras detalhadas de classificação de blocos,
  cálculo de minutos e casos de borda. Leia quando a agenda for irregular, quando houver
  plantões múltiplos na semana ou quando o usuário pedir para ajustar as proporções.
- `assets/template-cronograma.md` — formato de saída. Leia sempre antes de gerar.
