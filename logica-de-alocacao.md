# Lógica de alocação — regras detalhadas e casos de borda

Leia este arquivo quando a agenda for irregular, quando houver mais de um plantão na
semana, quando o usuário pedir para mudar as proporções, ou quando o cálculo de minutos
não fechar.

## Índice

1. Janela de vigília e blocos elegíveis
2. Cálculo de minutos por faixa
3. Matriz tamanho × energia
4. Casos de borda
5. Ajuste de proporções a pedido do usuário
6. Calibração entre semanas

---

## 1. Janela de vigília e blocos elegíveis

Um bloco só é elegível se estiver dentro da janela de vigília declarada no perfil (padrão:
06h–23h) e se não for adjacente a um evento que consuma a energia dele.

Não são elegíveis, mesmo quando o calendário mostra "livre":

- As 2 horas seguintes ao término de um plantão de 12 h ou mais
- Blocos de deslocamento identificáveis pelo título dos eventos vizinhos
- Faixas de refeição declaradas no perfil
- Blocos com menos de 10 minutos

Blocos de deslocamento **podem** virar bloco elegível se o usuário declarar no perfil que
usa transporte público ou carona — nesse caso, marque como "Migalha · áudio/flashcard" e
aloque apenas revisão passiva.

## 2. Cálculo de minutos por faixa

```
tempo_livre_total   = soma de todos os blocos elegíveis
tempo_alocavel      = tempo_livre_total × 0,65
nucleo              = tempo_alocavel × 0,70
manutencao          = tempo_alocavel × 0,20
exploracao          = tempo_alocavel × 0,10
```

Arredonde cada faixa para múltiplos de 5 minutos. Se o arredondamento gerar sobra, jogue
a sobra no núcleo.

Se `exploracao` ficar abaixo de 20 minutos, não fatie: agrupe em um único bloco na semana.
Dez minutos de exploração espalhados em três dias não produzem nada.

## 3. Matriz tamanho × energia

|  | Alta | Média | Baixa (pós-plantão) |
|---|---|---|---|
| **Migalha** (<15 min) | Flashcards | Flashcards | Flashcards ou nada |
| **Curto** (15–30 min) | Questões, tema iniciado | Refazer erros | Refazer erros |
| **Médio** (30–60 min) | Tema novo, primeira passagem | Questões + comentário | **Só manutenção** |
| **Longo** (>60 min) | Teoria + pacote + análise de erro | Pacote longo misto | **Só manutenção, ou vazio** |

Célula em negrito indica onde a regra de energia sobrepõe a regra de tamanho. Um bloco
longo pós-plantão não vira sessão de teoria por ser longo.

## 4. Casos de borda

**Semana com plantão de 24 h em dias alternados.** Alocação praticamente só de manutenção.
Concentre o núcleo no único dia de folga real, e aceite que a semana rende 40% do normal.
Diga isso ao usuário — a expectativa mal calibrada é o que quebra a rotina.

**Semana de férias ou período de folga longo.** Não multiplique a carga proporcionalmente.
Suba no máximo 50% acima da média das últimas quatro semanas. Salto grande de carga não se
sustenta e contamina a semana seguinte.

**Agenda vazia (usuário sem eventos cadastrados).** Não presuma que o dia inteiro está
livre — isso quase sempre significa que a pessoa não usa a agenda para tudo. Pergunte a
janela de trabalho real antes de alocar.

**Véspera de prova.** Suspenda o 70/20/10. Nos 7 dias anteriores, a alocação passa a ser
80% refazer erros, 20% temas de maior peso. Sem tema novo nos últimos 3 dias.

**Usuário reporta 0% de cumprimento.** Não regere o mesmo plano. Reduza a meta para 40% do
tempo livre e para 1 tema principal, e retome a escalada só depois de duas semanas com
cumprimento acima de 70%.

## 5. Ajuste de proporções a pedido do usuário

O usuário pode querer outra distribuição — por exemplo, 85/15/0 em véspera de prova, ou
50/20/30 em fase de atualização sem prova à vista. Aceite, mas mantenha duas travas:

- Manutenção nunca abaixo de 10%. Sem revisão espaçada, o núcleo da semana anterior evapora.
- A regra de folga (máximo 65–75% do tempo livre) não muda, independentemente da proporção.

## 6. Calibração entre semanas

Ao ler `historico-estudo.md`, compare planejado × cumprido:

| Cumprimento | Ação na semana seguinte |
|---|---|
| > 85% duas semanas seguidas | Suba o teto de 65% para 75% |
| 60–85% | Mantenha |
| 40–60% | Mantenha o teto, reduza para 2 temas principais |
| < 40% duas semanas seguidas | Caia para 40% do tempo livre e 1 tema principal |

Registre a mudança de calibração no cronograma, na seção "Decisões desta semana". O usuário
precisa ver que o sistema respondeu ao comportamento real dele — é isso que faz a rotina
durar além do mês.
