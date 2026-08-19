# cronograma-estudo-semanal

Uma [Agent Skill](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) que monta o cronograma semanal de estudos de profissionais e estudantes de saúde a partir da **agenda real** — não de uma agenda ideal.

Ela lê os horários que sobraram na semana, classifica cada bloco por tamanho e por energia disponível, aloca o tempo pelo modelo **70/20/10** e transforma cada bloco em um pacote de questões pronto para executar no **Teraquiz**.

## Por que existe

Profissionais de saúde não abandonam cronogramas por indisciplina. Abandonam porque o tempo livre deles é fragmentado, imprevisível e de qualidade cognitiva variável — e quase todo cronograma ignora isso.

Quarenta minutos depois de um plantão de 24 horas **não são** os mesmos quarenta minutos de uma manhã de folga. Esta skill trata os dois de forma diferente.

## Como funciona

| Camada | O que faz |
|---|---|
| **Conexão** (MCP Google Calendar) | Lê os horários livres dos próximos 7 dias |
| **Julgamento** (a skill) | Classifica os blocos, aplica 70/20/10, escolhe os temas, monta os pacotes |
| **Gatilho** (automação semanal) | Roda sozinha e entrega o cronograma pronto |

> O MCP dá os olhos. A skill dá o critério. A automação dá a constância.

### A matriz que decide o que cabe em cada bloco

|  | Alta energia | Média | Baixa (pós-plantão) |
|---|---|---|---|
| **< 15 min** | Flashcards | Flashcards | Flashcards ou nada |
| **15–30 min** | Questões | Refazer erros | Refazer erros |
| **30–60 min** | **Tema novo** | Questões + comentário | **Só manutenção** |
| **> 60 min** | Teoria + pacote + análise de erro | Pacote misto | **Só manutenção** |

### Alocação 70/20/10

- **70% Núcleo** — 2 a 3 temas principais da semana
- **20% Manutenção** — revisão espaçada do que foi estudado há 2–4 semanas
- **10% Exploração** — diretriz nova, artigo, atualização da área

**Teto de 65% do tempo livre.** O resto fica vazio de propósito: cronograma que preenche 100% da agenda morre no primeiro imprevisto, e rotina de plantão é feita de imprevisto.

## Instalação

**Claude.ai / Claude Desktop** — baixe o arquivo `.skill` em [Releases](../../releases) e clique em *Save skill*.

**Claude Code** — clone dentro da pasta de skills:

```bash
git clone https://github.com/SEU-USUARIO/cronograma-estudo-semanal.git \
  ~/.claude/skills/cronograma-estudo-semanal
```

Depois é só pedir: *"monta meu cronograma da semana"*.

## Estrutura

```
cronograma-estudo-semanal/
├── SKILL.md                          # o critério, em português
├── assets/
│   └── template-cronograma.md        # formato fixo de saída
└── references/
    └── logica-de-alocacao.md         # matriz, casos de borda, calibração
```

## O que ela faz de diferente

- **Descobre a especialidade antes de perguntar** — busca no perfil, no histórico, na conversa e até nos títulos dos eventos da agenda. Só pergunta se a cascata falhar inteira.
- **Nunca aloca conteúdo novo em bloco pós-plantão.** Tempo livre no calendário não é tempo disponível na cabeça.
- **Se autocalibra.** Compara planejado × cumprido e *reduz* a meta quando você não cumpre duas semanas seguidas, em vez de repetir o mesmo plano irreal.
- **Não inventa.** Sem agenda conectada, ela pede a agenda em texto em vez de supor. Sem conhecer a grade da especialidade, ela pergunta em vez de criar uma.

## Base

- Alocação de recursos 70/20/10 (modelo de portfólio, popularizado pelo Google) aplicada a tempo de estudo — não confundir com o 70/20/10 de aprendizagem do Center for Creative Leadership.
- Ciclos curtos, repetidos e alternados, conforme a orientação de trilhas do Teraquiz.
- Prática de recuperação e prática distribuída como as duas técnicas de maior utilidade comprovada — Dunlosky J et al., *Psychol Sci Public Interest*. 2013;14(1):4-58. [PubMed](https://pubmed.ncbi.nlm.nih.gov/26173288/)

## Licença

MIT
