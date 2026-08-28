# POS — Sistema Operacional Pessoal

Sistema pessoal de organização, gestão do tempo e comunicação profissional, construído sobre Trello, Make, OpenAI, Gmail e Discord.

O sistema resolve um problema específico: eu coordeno a infraestrutura de uma empresa de TI com cerca de 130 usuários e a maior parte do que entra no meu dia não chega organizado. Chega como e-mail, chamado, mensagem e pedido de corredor. O POS existe para separar o que é urgente do que só parece urgente, e para fazer isso sem depender da minha disposição no momento em que a demanda aparece.

## ▶️ Vídeo-pitch

<a href="https://youtu.be/UP2s2ZuXWD8"><img src="https://img.youtube.com/vi/UP2s2ZuXWD8/hqdefault.jpg" width="520" alt="Assista ao vídeo-pitch do POS no YouTube"></a>

**https://youtu.be/UP2s2ZuXWD8** — cerca de três minutos e quarenta segundos, com o sistema em funcionamento de ponta a ponta.

A [seção 10](#10-o-que-o-vídeo-pitch-demonstra) traz a correspondência entre cada momento do vídeo e a seção onde aquele ponto está documentado em detalhe, para que não haja divergência entre o que é dito na apresentação e o que está escrito aqui.

## Conteúdo do repositório

| Caminho | O que é |
|---|---|
| [`README.md`](README.md) | Esta documentação técnica: arquitetura, painel, os dois cenários de automação módulo a módulo, resultados em produção e limites conhecidos. |
| [`images/`](images/) | As 25 imagens referenciadas ao longo do texto, na ordem em que aparecem. |
| [`docs/Parte-Teorica-POS-Wendel-Ferreira.pdf`](docs/Parte-Teorica-POS-Wendel-Ferreira.pdf) | Parte teórica do trabalho, com a fundamentação dos métodos aplicados. Disponível também em [`.docx`](docs/Parte-Teorica-POS-Wendel-Ferreira.docx). |

Todos os prints deste documento são capturas reais das ferramentas em uso. As duas únicas imagens que não são prints estão identificadas como diagramas elaborados pelo autor. As URLs de webhook do Discord foram tarjadas em todos os prints.

**Autor:** Wendel Ferreira  
**Disciplina:** Produtividade e Gestão do Tempo · UniFECAF  
**Trabalho:** Meu Sistema Operacional Pessoal · Utilizando IA para Gerenciar Tempo, Comunicação e Produtividade

---

## Sumário

1. [Descrição do sistema](#1-descrição-do-sistema)
2. [Ferramentas utilizadas](#2-ferramentas-utilizadas)
3. [Estrutura do painel no Trello](#3-estrutura-do-painel-no-trello)
4. [Fluxo de organização](#4-fluxo-de-organização)
5. [Cenário 1 · Triagem de e-mail com IA](#5-cenário-1--triagem-de-e-mail-com-ia)
6. [Cenário 2 · Retrospectiva semanal](#6-cenário-2--retrospectiva-semanal)
7. [Resultados do sistema em produção](#7-resultados-do-sistema-em-produção)
8. [Como utilizar a solução](#8-como-utilizar-a-solução)
9. [Limites conhecidos e próximos passos](#9-limites-conhecidos-e-próximos-passos)
10. [O que o vídeo-pitch demonstra](#10-o-que-o-vídeo-pitch-demonstra)
11. [Índice de imagens](#11-índice-de-imagens)
12. [Referências](#12-referências)

---

## 1. Descrição do sistema

O POS é dividido em cinco camadas. Cada camada tem uma função só, e nenhuma delas depende de eu lembrar de executá-la.

![Arquitetura do POS](images/20-diagrama-arquitetura.png)

*Diagrama elaborado pelo autor.*

**Captura.** A lógica aqui é a do GTD: nada fica acumulado na cabeça, tudo sai da cabeça e passa para um sistema, que neste caso é o Trello. Na prática tudo entra por dois lugares apenas: a caixa de entrada do Gmail, lida automaticamente, e a lista INBOX do Trello, para captura manual. Não existe terceira porta. Se uma demanda chegou por WhatsApp ou no corredor, ela vira um card no INBOX antes de virar qualquer outra coisa.

**Decisão.** É aqui que a IA trabalha, e é o único lugar onde ela trabalha. Um cenário do Make lê os e-mails não lidos, envia cada um para o modelo `gpt-4o-mini` e recebe de volta um objeto JSON com quadrante, prazo, esforço estimado e próxima ação. A IA classifica; ela não executa e não responde ninguém no meu nome.

**Painel.** O Trello é a única fonte de verdade. Oito listas, sendo quatro delas os quadrantes da matriz de Eisenhower. Se uma tarefa não está no quadro, ela não existe no sistema.

**Execução.** Blocos Pomodoro de 25 minutos por card, no máximo três cards por ciclo, pausa de 5 minutos ao fim de cada bloco e pausa final de 30 minutos ao fechar o ciclo de três. O limite de três cards simultâneos na lista EM EXECUÇÃO é rígido. O Google Agenda protege o bloco fixo de organização das 9h e os blocos de foco.

**Fechamento.** Toda sexta às 17h um segundo cenário do Make coleta o que foi concluído na semana, pede uma análise curta para a IA, registra essa análise como card no Trello e publica no Discord junto com a contagem atual de cards por lista. É o dashboard de acompanhamento, e ele se atualiza sozinho.

A escolha central do projeto foi essa: **a IA decide onde a tarefa entra, o método decide quando ela sai.** Automatizar a triagem elimina o desgaste de decidir; automatizar a execução seria terceirizar a responsabilidade.

---

## 2. Ferramentas utilizadas

| Ferramenta | Papel no sistema | Por que ela e não outra |
|---|---|---|
| **Trello** | Painel central e única fonte de verdade. Oito listas, quatro delas espelhando a matriz de Eisenhower. | O modelo de listas se encaixa na matriz sem adaptação. A API é simples e o Make tem módulos nativos de busca e criação de cards. |
| **Make** | Motor de automação. Dois cenários que ligam Gmail, OpenAI, Trello e Discord. | Fluxo visual, agendamento nativo, agregadores prontos e histórico de execução por módulo, o que torna a depuração viável. |
| **OpenAI (`gpt-4o-mini`)** | Classificador. Lê o e-mail e devolve JSON estruturado com quadrante, prazo, esforço e próxima ação. | Modelo barato o suficiente para rodar a cada 15 minutos e com suporte a saída forçada em JSON, o que elimina falha de parsing. |
| **Gmail** | Porta de entrada automática das demandas. | É onde as demandas formais realmente chegam. Automatizar a leitura elimina a checagem compulsiva da caixa. |
| **Google Agenda** | Reserva de tempo. Bloco fixo de organização diária às 9h e blocos de foco protegidos. | Tarefa sem hora marcada não acontece. O compromisso na agenda é o que dá materialidade ao quadrante AGENDAR. |
| **Discord** | Canal de saída. Card de triagem em tempo real e retrospectiva semanal. | Permite embed estruturado com cor, campos e botões via webhook, sem precisar de app instalado. Separa notificação de execução. |
| **GTD** | Método de captura. Tira da cabeça tudo que está acumulado e transfere para o sistema, que é o Trello. Também é a origem da regra dos 2 minutos e da meta de zerar o INBOX. | Enquanto a demanda mora só na memória ela consome atenção sem estar em lugar nenhum. Externalizar é pré-requisito de qualquer priorização. |
| **Pomodoro** | Método de execução. Blocos de 25 minutos por card, no máximo três cards por ciclo, pausa de 5 minutos ao fim de cada bloco e pausa final de 30 minutos ao fechar o ciclo. | Transforma o card em unidade de tempo mensurável e cria pausas obrigatórias. |

---

## 3. Estrutura do painel no Trello

Quadro: **POS — Sistema Operacional Pessoal**

| # | Lista | Função |
|---|---|---|
| 1 | 📥 **INBOX (Captura)** | Entrada de tudo. Também é a rota de segurança da automação: se a IA devolver um quadrante inesperado, o card cai aqui em vez de se perder. Meta: zerado ao fim do dia. |
| 2 | 🔴 **FAZER AGORA (Urgente e Importante)** | Incidente, prazo hoje, bloqueio de time. |
| 3 | 🟢 **AGENDAR (Importante, não urgente)** | Planejamento, estudo, documentação, melhoria de processo. É a lista que mais importa no médio prazo. |
| 4 | 🟡 **DELEGAR (Urgente, não importante)** | Demanda operacional com procedimento pronto, que não exige decisão técnica minha. |
| 5 | ⚪ **ELIMINAR / ALGUM DIA** | Newsletter, convite irrelevante, cópia informativa. Arquivado após 14 dias sem virar decisão. |
| 6 | 🔄 **EM EXECUÇÃO (WIP máx. 3)** | Trabalho em andamento agora. Limite rígido de três cards. |
| 7 | ✅ **CONCLUÍDO** | Fonte de dados da retrospectiva semanal. |
| 8 | 📊 **RETROSPECTIVAS (Métricas semanais)** | Histórico de análises geradas pela IA, uma por semana. |

Os identificadores reais dessas listas aparecem nos prints dos módulos de Trello das seções 5 e 6, porque a automação roteia por ID e não por nome.

![Quadro POS no Trello](images/24-trello-board.png)

*Print do quadro. As duas últimas listas, CONCLUÍDO e RETROSPECTIVAS, ficam à direita e não aparecem neste enquadramento. O contador ao lado do nome de cada lista é o painel que a retrospectiva semanal reproduz automaticamente no Discord.*

![Listas do quadro em detalhe](images/25-trello-board-zoom.png)

*Print aproximado das seis primeiras listas. O critério da matriz está escrito no nome de cada lista e o limite de trabalho em andamento está escrito no nome da lista EM EXECUÇÃO, para que a regra seja visível e não apenas combinada.*

![Matriz de Eisenhower aplicada](images/21-diagrama-matriz-eisenhower.png)

*Diagrama elaborado pelo autor.*

---

## 4. Fluxo de organização

```
                        ┌──────────────────────────┐
   E-mail (Gmail) ─────►│  Make · Cenário 1        │
                        │  Triagem a cada 15 min   │
   Captura manual ──┐   │  OpenAI classifica       │
                    │   └───────────┬──────────────┘
                    │               │
                    │               ▼
                    │      ┌────────────────────────────────────┐
                    └─────►│  TRELLO · painel POS               │
                           │  INBOX                             │
                           │  FAZER AGORA / AGENDAR /           │
                           │  DELEGAR / ELIMINAR                │
                           └───────────┬────────────────────────┘
                                       │  bloco de organização, 9h
                                       ▼
                           ┌────────────────────────────────────┐
                           │  EM EXECUÇÃO (WIP máx. 3)          │
                           │  Pomodoro 25 min · pausa 5 min     │
                           │  pausa final de 30 min por ciclo   │
                           │  bloco de foco na agenda           │
                           └───────────┬────────────────────────┘
                                       │
                                       ▼
                           ┌────────────────────────────────────┐
                           │  CONCLUÍDO                         │
                           └───────────┬────────────────────────┘
                                       │  sexta, 17h
                                       ▼
                        ┌──────────────────────────┐
                        │  Make · Cenário 2        │
                        │  Retrospectiva semanal   │
                        └───┬──────────────────┬───┘
                            ▼                  ▼
                    Card em RETROSPECTIVAS   Discord
```

**Rotina diária.** Às 9h abro o quadro no bloco de organização. Nesse momento a triagem automática já rodou várias vezes e os e-mails da noite e da manhã já estão classificados. Meu trabalho é apenas confirmar ou corrigir a classificação, decidir os no máximo três cards que vão para EM EXECUÇÃO e checar se algo do quadrante AGENDAR precisa de bloco na agenda. O que sobra em FAZER AGORA depois disso é sinal de que eu aceitei mais urgência do que caberia no dia.

**Rotina semanal.** Sexta às 17h, sem eu fazer nada, o sistema me devolve o que entreguei, um alerta se o volume ficou acima de dez ou abaixo de três entregas, uma sugestão de ajuste para a semana seguinte e a contagem atual de cards por lista.

---

## 5. Cenário 1 · Triagem de e-mail com IA

**Nome no Make:** `POS - Triagem de E-mail (Eisenhower)`
**Agendamento:** a cada 15 minutos, intervalo configurável
**Módulos:** 5

![Diagrama do cenário de triagem no Make](images/01-c1-diagrama-completo.png)

*Print do editor do Make. O agendamento "Every 15 minutes" aparece na barra inferior. A URL do webhook do Discord foi tarjada.*

![Módulos do cenário de triagem](images/02-c1-diagrama-modulos.png)

*Print aproximado da sequência de módulos: Gmail (2) para OpenAI (3) para JSON (4) para Trello (5) para HTTP (9).*

Os números entre parênteses são identificadores internos do Make e não são sequenciais, porque módulos foram descartados durante a montagem do cenário. Na ordem de execução são cinco etapas: a primeira captura o e-mail no Gmail; a segunda entrega o e-mail para a IA classificar pela matriz de Eisenhower; a terceira converte a resposta em campos estruturados; a quarta cria o card na lista do quadrante correspondente no Trello; a quinta publica o relatório no Discord.

### Módulo 2 · Gmail · Watch emails

![Módulo Gmail](images/03-c1-mod2-gmail.png)

| Parâmetro | Valor no print |
|---|---|
| Connection | Unifecaf email |
| Filter type | Simple filter |
| Folder | Inbox |
| Criteria | Only unread messages |
| Mark email as read when fetched | Yes |
| Limit | 5 |

Marcar como lido é o que garante idempotência: um e-mail nunca é classificado duas vezes. O limite de cinco por ciclo evita que uma enxurrada de mensagens estoure a cota de operações em uma única execução.

### Módulo 3 · OpenAI · Create a completion

![Módulo OpenAI com o prompt de classificação](images/04-c1-mod3-openai-prompt.png)

*Print com Connection, Select Method, Model e o início do prompt de sistema.*

| Parâmetro | Valor |
|---|---|
| Select Method | Create a Chat Completion (GPT and o1 models) |
| Model | `gpt-4o-mini` |
| Temperatura | `0.2` |
| Máximo de tokens | `2048` |
| Response format | `json_object` |
| Message 1 · Role | Developer / System |

**O que a mensagem de sistema exige** (texto iniciado no print e continuado abaixo):

- Devolver **apenas** um objeto JSON válido, sem markdown e sem texto fora do JSON.
- Classificar pela matriz de Eisenhower, com definição explícita de cada quadrante no contexto de infraestrutura de TI.
- Regra de desempate: na dúvida entre `FAZER_AGORA` e `AGENDAR`, escolher `AGENDAR`, porque superestimar urgência é o erro mais caro do sistema.
- E-mail que não pede ação nenhuma do destinatário é `ELIMINAR`.
- `titulo` com no máximo 70 caracteres, começando por verbo no infinitivo.
- `resumo` com no máximo 300 caracteres.
- `prazo_sugerido` em ISO 8601 UTC. Sem prazo explícito no e-mail: 24 horas para `FAZER_AGORA`, 2 dias para `DELEGAR`, 3 dias para `AGENDAR`.

**Mensagem de usuário (dados enviados ao modelo):**

```
Remetente: {{2.fromName}} <{{2.fromEmail}}>
Assunto: {{2.subject}}
Data de recebimento: {{2.internalDate}}
Corpo do e-mail:
{{2.fullTextBody}}
```

**Formato de saída exigido:**

```json
{
  "titulo": "",
  "resumo": "",
  "quadrante": "FAZER_AGORA",
  "justificativa": "",
  "prazo_sugerido": "",
  "tempo_estimado_min": 0,
  "proxima_acao": ""
}
```

Três decisões de projeto vivem nesse módulo. A **temperatura em 0.2** faz a classificação ser reprodutível: o mesmo e-mail cai no mesmo quadrante em execuções diferentes. O **`json_object` forçado** elimina a classe de erro mais comum em automações com IA, que é o modelo devolver texto explicativo em volta do JSON e quebrar o parser. E o **campo `justificativa`** existe para que eu possa auditar a decisão da IA: se ela errar de forma sistemática, o texto da justificativa mostra qual parte do prompt precisa mudar.

### Módulo 4 · JSON · Parse JSON

![Módulo JSON](images/05-c1-mod4-json.png)

Converte a string devolvida pela IA em campos que os módulos seguintes conseguem referenciar individualmente.

| Parâmetro | Valor no print |
|---|---|
| Data structure | `POS_Triagem_Eisenhower` |
| JSON string | `3. Result` |

O uso de uma estrutura de dados nomeada, em vez de deixar o Make inferir o formato durante a primeira execução, é o que garante que os sete campos existam com os mesmos nomes em toda execução.

### Módulo 5 · Trello · Create a Card

![Módulo Trello com o roteamento por quadrante](images/06-c1-mod5-trello-switch.png)

*Print do campo List ID, onde a função `switch` faz o roteamento, e do corpo do card.*

O `switch` opera sobre o quadrante devolvido pela IA, com normalização por `upper(trim())` para tolerar variação de caixa e espaço:

| Quadrante devolvido pela IA | ID de lista no print | Lista de destino |
|---|---|---|
| `FAZER_AGORA` | `6a9061f2c5d497a7c8fdc989` | 🔴 FAZER AGORA |
| `AGENDAR` | `6a9061f3cd21cac64ec97a45` | 🟢 AGENDAR |
| `DELEGAR` | `6a9061f42609cd22b85e8187` | 🟡 DELEGAR |
| `ELIMINAR` | `6a906201fadf241e3ed0e33d` | ⚪ ELIMINAR / ALGUM DIA |
| qualquer outro valor | `6a9061f14cfa0be1cd55db3e` | 📥 INBOX (rota de segurança) |

O último caso é o que impede perda de demanda. Se o modelo devolver um valor inesperado, o card não desaparece e o cenário não trava: ele cai no INBOX para triagem manual.

Corpo do card, também visível no print:

```
Resumo: {{4.resumo}}

Quadrante: {{4.quadrante}}
Justificativa: {{4.justificativa}}
Prazo sugerido: {{4.prazo_sugerido}}
Tempo estimado: {{4.tempo_estimado_min}} min
```

### Módulo 9 · HTTP · POST no Discord

![Módulo HTTP do cenário de triagem](images/07-c1-mod9-http-discord.png)

*Print com a URL do webhook tarjada. Authentication type: No authentication. Method: POST. Body content type: application/json. Body input method: JSON string.*

O corpo da requisição monta a mensagem que aparece no Discord:

- **Cor da borda** definida por `switch` sobre o quadrante, para leitura em menos de um segundo: vermelho para FAZER AGORA, verde para AGENDAR, amarelo para DELEGAR, cinza para ELIMINAR.
- **Emoji no título** seguindo a mesma lógica de cor.
- **Prazo** convertido para contagem relativa nativa do Discord (`<t:timestamp:R>`), que mostra "em um dia" em vez de uma data crua.
- **Esforço** como barra visual construída por `if` encadeado sobre `tempo_estimado_min`: cinco blocos preenchidos acima de 120 minutos, quatro acima de 90, três acima de 60, dois acima de 30, um acima de zero. Quando a IA não consegue calcular o esforço, porque isso depende de variáveis que o e-mail não traz, o campo volta zerado e a barra sai vazia: o card chega sem tempo em vez de chegar com um número inventado. A seção 9 registra por que esse comportamento, apesar de ser o mais honesto dos dois, ainda conta como ponto a corrigir.
- **Próxima ação** e **justificativa** vindas direto da IA, com `replace` removendo aspas e quebras de linha que quebrariam o JSON do webhook, e `ifempty` como reserva para campo vazio.
- **Dois botões:** "Abrir no Trello" apontando para a URL do card recém-criado (`{{5.url}}`) e "Ver e-mail" apontando para a thread original no Gmail.

Os botões são o detalhe que mais mudou a rotina na prática. A notificação deixa de ser aviso e passa a ser ponto de partida: da mensagem no Discord eu chego no card ou no e-mail original em um clique.

---

## 6. Cenário 2 · Retrospectiva semanal

**Nome no Make:** `POS - Retrospectiva Semanal`
**Agendamento:** semanal, sexta-feira às 17h00
**Módulos:** 8, em uma única cadeia, organizados em duas etapas lógicas

![Diagrama do cenário de retrospectiva no Make](images/08-c2-diagrama-completo.png)

*Print do editor do Make. O indicador "Custom schedule" na barra inferior corresponde ao agendamento semanal.*

![Módulos do cenário de retrospectiva](images/22-c2-modulos-zoom.png)

*Print aproximado da cadeia de módulos. Etapa A: Trello (3), Tools (4), OpenAI (5), Trello (6). Etapa B: Trello (10), Tools (13), Tools (15), HTTP (16). Os oito módulos rodam em sequência dentro do mesmo fluxo, e não em ramos paralelos.*

### Etapa A · o que eu entreguei nesta semana

#### Módulo 3 · Trello · Search for Cards

![Módulo de busca dos cards concluídos](images/09-c2-mod3-trello-search.png)

| Parâmetro | Valor no print |
|---|---|
| Board | `6a90618f1e82e782006bc91d` |
| Query | `list:CONCLUÍDO edited:7` |
| Limit | 50 |
| Partial | No |

Traz tudo que foi movido para CONCLUÍDO nos últimos sete dias.

#### Módulo 4 · Tools · Text aggregator

![Módulo agregador de texto](images/10-c2-mod4-text-aggregator.png)

| Parâmetro | Valor no print |
|---|---|
| Source Module | Trello · Search for Cards [3] |
| Row separator | New row |
| Text | `3. Name` |

Junta os nomes dos cards em um texto único, um por linha. Sem esse agregador, o cenário faria uma chamada de IA por card, o que multiplicaria custo e produziria análises fragmentadas em vez de uma leitura da semana.

#### Módulo 5 · OpenAI · Create a completion

![Configuração do módulo OpenAI da retrospectiva](images/11-c2-mod5-openai-config.png)

*Print com Model `gpt-4o-mini` e Max Output Tokens `2048`.*

![Prompt da retrospectiva](images/12-c2-mod5-openai-prompt.png)

*Print do prompt de sistema da retrospectiva.*

O prompt exige, nesta ordem:

1. Resumo de duas a três frases sobre o volume e o padrão de entregas da semana.
2. Alerta de possível sobrecarga se houver mais de dez tarefas concluídas, ou de possível ociosidade se houver menos de três.
3. Uma sugestão concreta de ajuste de rotina para a semana seguinte.

O prompt proíbe elogio genérico e proíbe repetir os dados brutos que já aparecem no card, com limite de 800 caracteres. Isso é deliberado: uma retrospectiva que só parabeniza não muda comportamento nenhum.

Mensagem de usuário: `Tarefas concluidas nesta semana: {{4.text}} (se vazio, nenhuma tarefa foi concluida nesta semana)`

#### Módulo 6 · Trello · Create a Card

![Módulo de criação do card de retrospectiva](images/13-c2-mod6-trello-card.png)

| Parâmetro | Valor no print |
|---|---|
| List ID | `6a9062045a0e292383088db6` (📊 RETROSPECTIVAS) |
| Name | `📊 Retrospectiva semanal` |
| Description | `5. Result`, a análise da IA |

O histórico de avaliações fica no mesmo lugar do trabalho, e não em uma ferramenta separada.

### Etapa B · como está o painel agora

#### Módulo 10 · Trello · Search for Cards

![Módulo de censo do painel](images/14-c2-mod10-trello-search.png)

| Parâmetro | Valor no print |
|---|---|
| Board | `6a90618f1e82e782006bc91d` |
| Query | `is:open` |
| Limit | 100 |

Fotografia do quadro inteiro no momento do fechamento.

#### Módulo 13 · Tools · Numeric aggregator

![Módulo agregador numérico](images/15-c2-mod13-numeric-aggregator.png)

| Parâmetro | Valor no print |
|---|---|
| Source Module | Trello · Search for Cards [10] |
| Aggregate function | `COUNT` |
| Group by | `10. List: Name` |

O agrupamento por nome de lista é o que produz a contagem de cards por lista do quadro, sem precisar de oito buscas separadas.

#### Módulo 15 · Tools · Text aggregator

![Módulo de formatação do painel](images/16-c2-mod15-text-aggregator.png)

| Parâmetro | Valor no print |
|---|---|
| Source Module | Tools · Numeric aggregator [13] |
| Row separator | New row |
| Text | `13. Key` seguido de `13. result` |

Formata cada grupo como `NOME DA LISTA: n`, uma linha por lista.

#### Módulo 16 · HTTP · POST no Discord

![Módulo HTTP do cenário de retrospectiva](images/23-c2-mod16-http-discord.png)

*Print com o rótulo do webhook tarjado.*

| Parâmetro | Valor no print |
|---|---|
| Body content type | `application/json` |
| Body input method | Data structure |
| Body structure | `Discord Message` |
| Body content · content | título, `5. Result`, painel e `15. text` |

Diferença em relação ao módulo HTTP do Cenário 1: aqui o corpo é montado por **estrutura de dados** nomeada (`Discord Message`), e não por JSON escrito à mão. A vantagem é que o Make escapa automaticamente os caracteres reservados do JSON, o que importa muito quando o conteúdo vem de um texto livre gerado por IA. O corpo montado é este:

```
📊 Retrospectiva Semanal do POS

{{5.result}}          ← análise da IA

📋 Painel atual (Trello):
{{15.text}}           ← contagem por lista
```

Essa segunda etapa é o que transforma a retrospectiva em dashboard de acompanhamento. Um número em INBOX que cresce semana após semana significa captura sem triagem. Muitos cards em FAZER AGORA significa que estou aceitando urgência demais. Nada em CONCLUÍDO significa semana sem entrega fechada, mesmo que tenha sido uma semana cheia. Nenhuma dessas leituras exige planilha ou anotação manual.

---

## 7. Resultados do sistema em produção

### Os dois cenários no Make

![Cenários no Make](images/17-make-lista-cenarios.png)

*Print da lista de cenários, com operações consumidas e volume de dados transferidos.*

### Card de triagem publicado no Discord

![Card de triagem no Discord](images/18-discord-triagem-card.png)

*Saída real do Cenário 1. E-mail sobre servidor de arquivos fora do ar, classificado como FAZER AGORA, com prazo, barra de esforço, próxima ação e a justificativa da IA.*

Vale notar o que essa mensagem entrega em relação ao e-mail original. O e-mail dizia apenas que o servidor estava fora do ar. A mensagem do sistema traz o quadrante, o prazo, a estimativa de esforço, a próxima ação técnica e a razão pela qual aquilo é prioridade. A informação bruta virou decisão pronta.

### Retrospectiva semanal publicada no Discord

![Retrospectiva no Discord](images/19-discord-retrospectiva.png)

*Saída real do Cenário 2, com a análise da IA e a contagem de cards por lista do Trello.*

Esta retrospectiva é um bom exemplo de que o sistema funciona mesmo quando o resultado não é elogioso. A semana registrou zero tarefas concluídas, e a IA apontou ociosidade e sugeriu metas diárias para a semana seguinte. Um sistema que só produz mensagens positivas não serve para ajustar rotina.

---

## 8. Como utilizar a solução

### Uso diário

1. **Não organize nada de manhã cedo.** A triagem roda a cada 15 minutos, e esse intervalo é configurável no próprio cenário. Quando você abrir o quadro, o trabalho de classificação já foi feito.
2. **Bloco de organização às 9h.** Abra o quadro POS e faça três coisas, nessa ordem: confirme ou corrija a classificação dos cards novos, escolha no máximo três cards para EM EXECUÇÃO e reserve bloco na agenda para os cards de AGENDAR que precisam de hora marcada.
3. **Execute em Pomodoro.** Blocos de 25 minutos, um card por vez, no máximo três cards no ciclo, pausa de 5 minutos ao fim de cada bloco e pausa final de 30 minutos ao fechar o ciclo.
4. **Respeite o WIP.** Três cards em execução. Um quarto card só entra quando um sai.
5. **Regra dos 2 minutos.** Se resolve em menos de dois minutos, resolva agora. Não vire card.
6. **Zere o INBOX ao fim do dia.** Card que ficou no INBOX é decisão que você não tomou.
7. **Ignore a notificação do Discord se estiver em foco.** O aviso não é ordem. Ele existe para você não precisar checar o e-mail.

### Uso semanal

Sexta-feira às 17h a retrospectiva é publicada sozinha. Reserve dez minutos para ler a análise e responder duas perguntas: o alerta de sobrecarga ou ociosidade faz sentido, e qual das listas cresceu sem motivo. A sugestão de ajuste da IA é insumo, não ordem.

### Se você quiser reconstruir o sistema

1. **Trello.** Crie o quadro com as oito listas da seção 3. Anote o ID de cada lista, porque a automação roteia por ID e não por nome.
2. **Make · conexões.** Conecte Gmail, OpenAI e Trello. O Discord não precisa de conexão: entra como requisição HTTP para um webhook de canal.
3. **Cenário 1.** Monte os cinco módulos da seção 5, na ordem, usando os prints como referência de cada campo. No módulo 5, substitua os IDs das listas pelos seus. Rode com **Run once** antes de ativar, para conferir se a classificação está caindo na lista certa.
4. **Cenário 2.** Monte os oito módulos da seção 6. Atenção ao módulo 3: a consulta usa o nome exato da lista, com acento (`list:CONCLUÍDO edited:7`). Configure o agendamento como semanal, sexta, 17h.
5. **Discord.** Crie dois canais, um para triagem e um para a retrospectiva semanal, e gere um webhook para cada. Cole cada URL no módulo HTTP do cenário correspondente.
6. **Teste de ponta a ponta.** Envie um e-mail para você mesmo simulando um incidente e confira se o card aparece em FAZER AGORA e se a notificação chega com os botões funcionando.

> **Atenção com as URLs de webhook.** Quem tem a URL pode publicar no canal. Não versione essas URLs em repositório público e tarje-as em qualquer print. Nos prints deste documento elas foram tarjadas.

---

## 9. Limites conhecidos e próximos passos

Documentar só o que funciona deixa a documentação incompleta. Estes são os pontos frágeis já identificados.

**O campo `tempo_estimado_min` volta zerado quando a IA não consegue calcular o esforço.** O prompt pede o campo, mas não obriga valor mínimo nem faixa padrão. Quando o e-mail não traz elementos para dimensionar a tarefa, e em infraestrutura isso é frequente porque o esforço real depende do que se encontra no host, o modelo devolve `0` em vez de arriscar um número. Esse é o comportamento demonstrado no vídeo-pitch, e ele é preferível a um palpite: o card chega sem tempo e a barra de esforço no Discord sai vazia, o que sinaliza que aquele card ainda precisa ser dimensionado por mim. Do ponto de vista de planejamento do dia continua sendo uma lacuna, porque card sem estimativa não entra no cálculo de quanto cabe no dia. Correção prevista: manter a ausência de estimativa como resposta válida, mas exigir no prompt uma faixa padrão por quadrante, entre 15 e 240 minutos, marcando explicitamente quando o valor é estimativa e quando é padrão.

**O campo `proxima_acao` também volta vazio em parte dos casos.** Mesma causa e mesma correção.

**O ciclo Pomodoro não é medido pelo sistema.** Os blocos de 25 minutos, a pausa de 5 minutos ao fim de cada bloco e a pausa final de 30 minutos são conduzidos por mim, fora das ferramentas. O Trello registra que o card esteve em execução, mas não quantos blocos foram gastos nele. Correção prevista: registrar o tempo real de cada card a partir dos blocos, que é o mesmo dado que falta no item de métrica abaixo.

**A consulta do módulo 3 do Cenário 2 depende do nome da lista com acento.** Se a lista CONCLUÍDO for renomeada, o cenário passa a devolver zero cards e a retrospectiva vira um texto sobre ociosidade que não corresponde à realidade. Correção prevista: trocar a busca por nome pela busca por ID de lista, como já é feito nos módulos de criação de card.

**O agendamento automático do cenário de triagem fica desligado entre os testes.** O mecanismo de notificação está ativo e validado, com execuções manuais bem-sucedidas registradas no Make: quando o cenário roda, o card é criado e o relatório chega no Discord. O que permanece desligado é o gatilho de 15 minutos, para não consumir cota de operações fora dos testes. Em uso contínuo esse gatilho precisa ser ativado, e é isso que a rotina descrita na seção 8 pressupõe.

**Não existe tratamento de erro explícito.** Se a API da OpenAI falhar, o e-mail já foi marcado como lido e a demanda não vira card. Correção prevista: adicionar um manipulador de erro no módulo 3 que crie o card no INBOX com o assunto do e-mail, mesmo sem classificação.

**Não há métrica de tempo real gasto.** O sistema mede tarefas concluídas, não horas trabalhadas. A comparação entre esforço estimado e esforço real é o próximo dado que falta.

### Próximos passos

1. Corrigir o prompt de triagem para tornar obrigatórios o esforço estimado e a próxima ação, preservando a ausência de estimativa como resposta válida e explícita.
2. Substituir a busca por nome de lista por busca por ID nos dois cenários.
3. Adicionar rota de erro no módulo de IA, para que nenhuma demanda seja perdida por falha de API.
4. Registrar o tempo real de cada card a partir dos blocos Pomodoro, para comparar estimativa e realidade.
5. Incluir na retrospectiva a contagem de cards parados há mais de 14 dias, que é o principal indicador de acúmulo silencioso.
6. Ativar o gatilho de 15 minutos do cenário de triagem para uso contínuo.

---

## 10. O que o vídeo-pitch demonstra

**▶️ Assista:** https://youtu.be/UP2s2ZuXWD8

O vídeo tem cerca de três minutos e quarenta segundos e apresenta o sistema em funcionamento. Esta seção existe para que não haja divergência entre o que é dito na apresentação e o que está escrito aqui.

| Momento do vídeo | O que é demonstrado | Onde está documentado |
|---|---|---|
| Diagnóstico | O desafio nunca foi técnico. Quase nada que chega no dia chega organizado: e-mail, chamado, mensagem e pedido informal no corredor, tudo com a mesma cara de urgente. O gargalo não é executar, é decidir. | Seção 1 e seções 2 e 3 da parte teórica |
| Os dois cenários | `POS - Triagem de E-mail (Eisenhower)` e `POS - Retrospectiva Semanal`, ambos montados no Make. | Seções 5 e 6 |
| Captura pelo GTD | Todas as tarefas que ficavam acumuladas na mente foram tiradas da mente e passadas para um sistema, que é o Trello. | Seção 1, camada de captura, e seção 2 |
| Matriz de Eisenhower no Trello | Urgente e importante, faço agora. Importante e não urgente, agendo. Urgente e não importante, delego. Não importante e não urgente, elimino ou faço algum dia. | Seção 3 |
| Pomodoro na lista EM EXECUÇÃO | Blocos de 25 minutos, no máximo três cards, pausa de 5 minutos ao fim de cada bloco e pausa final de 30 minutos ao fechar o ciclo. | Seção 1, camada de execução, e seção 8 |
| Porta de entrada | O Gmail é a porta de entrada automática. No vídeo o e-mail é enviado e o cenário é disparado manualmente; o agendamento está em 15 minutos e é configurável. | Seção 5 |
| As etapas da triagem | O vídeo nomeia o primeiro módulo, que captura o e-mail, o segundo, que entrega o e-mail para a IA classificar pela matriz, e o terceiro, que devolve a classificação estruturada. Em seguida mostra o card criado no Trello e o relatório no Discord, que são as duas últimas etapas da mesma cadeia. | Seção 5, módulos 2, 3, 4, 5 e 9 |
| Resultado da triagem | O e-mail pedia execução até o dia seguinte, então o card foi criado em FAZER AGORA e movido para EM EXECUÇÃO para aplicar o Pomodoro. | Seções 3 e 5 |
| Relatório no Discord | Traz o quadrante FAZER AGORA e o prazo. Quando a IA não consegue calcular o esforço, porque depende de variáveis que o e-mail não traz, ela não coloca tempo nenhum. | Seção 5, módulo 9, e seção 9 |
| Retrospectiva semanal | Coleta os cards, agrega, envia para a IA, cria o card na lista RETROSPECTIVAS e notifica no Discord com o insight da semana e os pontos de melhoria. | Seção 6 |
| Ganhos | Antes o tempo era gasto decidindo o que havia para fazer. Agora existe de forma estruturada e clara o que deve ser feito, em um quadro do Trello, com notificações ativas e classificação por IA. | Seções 7 e 9, e seção 9.1 da parte teórica |
| Limites | O sistema ainda tem pontos a corrigir, e todos estão documentados. | Seção 9 |
| Fechamento | O aprendizado mais útil não foi o técnico: a maior parte do desgaste vinha de decidir e não de executar. O sistema devolve tempo e atenção, mas o trabalho continua sendo meu. | Seção 9.4 da parte teórica |

Duas falas do vídeo comprimem etapas por economia de tempo e valem uma precisão, para que não se leia nelas uma contradição com o resto da documentação. Ao descrever a retrospectiva, o vídeo diz que a IA cria o card no Trello; quem cria o card é o módulo 6 do Cenário 2, e a IA entrega apenas o texto da análise que vai na descrição dele. Ao descrever a triagem, o vídeo diz que o terceiro módulo entrega a classificação estruturada para que eu consiga criar um card; a criação é automática, feita pelo módulo 5 do Cenário 1, e é isso que o próprio vídeo mostra em seguida ao dizer que o card já havia sido criado em FAZER AGORA. Em nenhum dos dois cenários a IA executa ação fora de classificar e analisar, que é o limite definido na seção 6.3 da parte teórica.

---

## 11. Índice de imagens

| Arquivo | Conteúdo | Tipo |
|---|---|---|
| `20-diagrama-arquitetura.png` | Arquitetura do POS em cinco camadas | Diagrama do autor |
| `21-diagrama-matriz-eisenhower.png` | Matriz de Eisenhower aplicada à rotina | Diagrama do autor |
| `01-c1-diagrama-completo.png` | Cenário 1 no editor do Make, com agendamento | Print |
| `02-c1-diagrama-modulos.png` | Sequência de módulos do Cenário 1 | Print |
| `03-c1-mod2-gmail.png` | Módulo 2, Gmail Watch emails | Print |
| `04-c1-mod3-openai-prompt.png` | Módulo 3, OpenAI e prompt de classificação | Print |
| `05-c1-mod4-json.png` | Módulo 4, Parse JSON | Print |
| `06-c1-mod5-trello-switch.png` | Módulo 5, Trello e roteamento por quadrante | Print |
| `07-c1-mod9-http-discord.png` | Módulo 9, HTTP para o Discord, webhook tarjado | Print |
| `08-c2-diagrama-completo.png` | Cenário 2 no editor do Make | Print |
| `22-c2-modulos-zoom.png` | Cadeia de módulos do Cenário 2 | Print |
| `09-c2-mod3-trello-search.png` | Módulo 3, busca dos cards concluídos | Print |
| `10-c2-mod4-text-aggregator.png` | Módulo 4, agregador de texto | Print |
| `11-c2-mod5-openai-config.png` | Módulo 5, configuração do modelo | Print |
| `12-c2-mod5-openai-prompt.png` | Módulo 5, prompt da retrospectiva | Print |
| `13-c2-mod6-trello-card.png` | Módulo 6, criação do card de retrospectiva | Print |
| `14-c2-mod10-trello-search.png` | Módulo 10, censo do painel | Print |
| `15-c2-mod13-numeric-aggregator.png` | Módulo 13, contagem por lista | Print |
| `16-c2-mod15-text-aggregator.png` | Módulo 15, formatação do painel | Print |
| `17-make-lista-cenarios.png` | Lista de cenários no Make | Print |
| `18-discord-triagem-card.png` | Card de triagem publicado no Discord | Print |
| `19-discord-retrospectiva.png` | Retrospectiva publicada no Discord | Print |
| `23-c2-mod16-http-discord.png` | Módulo 16, HTTP para o Discord, webhook tarjado | Print |
| `24-trello-board.png` | Quadro POS aberto no Trello | Print |
| `25-trello-board-zoom.png` | Listas do quadro POS em detalhe | Print |

Todos os módulos dos dois cenários estão documentados com print da respectiva tela de configuração.

---

## 12. Referências

- Trello Guide, https://trello.com/guide
- Asana Academy, https://academy.asana.com
- Notion Guides, https://www.notion.so/help
- Make Help Center, https://www.make.com/en/help
- OpenAI Platform Documentation, structured outputs, https://platform.openai.com/docs
- Conteúdos da disciplina Produtividade e Gestão do Tempo (UniFECAF): gestão do tempo, comunicação, saúde mental e bem-estar no trabalho.
