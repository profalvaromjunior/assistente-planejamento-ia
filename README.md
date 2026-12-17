# Assistente de Planejamento com IA (Planner no Notion + habilidades reutilizáveis)

Projeto final da Trilha de Planejamento com IA (DIO), por **Prof. Álvaro Machado Júnior**.

Este repositório documenta um **assistente de planejamento**: um **Planner no Notion** para organizar qualquer objetivo e um conjunto de **habilidades** (instruções reutilizáveis para a IA) que conduzem cada etapa do método, sem precisar reescrever os prompts a cada conversa.

> Todos os dados deste documento são fictícios. Nenhum objetivo pessoal, planner real ou informação confidencial foi usado.

---

## Índice

1. [O problema que ele resolve e o diferencial](#1-o-problema-que-ele-resolve-e-o-diferencial)
2. [Recursos do Notion e do ChatGPT usados, e por quê](#2-recursos-do-notion-e-do-chatgpt-usados-e-por-que)
3. [As instruções aplicadas (as habilidades)](#3-as-instrucoes-aplicadas-as-habilidades)
4. [A estrutura do Planner: bases, propriedades e relações](#4-a-estrutura-do-planner-bases-propriedades-e-relacoes)
5. [Demonstração prática](#5-demonstracao-pratica)
6. [Como usar o assistente](#6-como-usar-o-assistente)
7. [Evidências](#7-evidencias)

---

## 1. O problema que ele resolve e o diferencial

Muita gente tem objetivos e até começa a planejar, mas o plano morre em duas situações: ou ele nunca sai do "quero", vago demais para virar ação, ou ele é feito uma vez e esquecido, porque nada o mantém vivo na semana corrida.

Este assistente ataca os dois pontos. Ele **transforma um objetivo vago em um plano concreto** e, principalmente, **mantém o plano andando**, com revisões e ajustes. O **diferencial** está nas habilidades: em vez de pedir ajuda solta à IA ("me ajuda a estudar"), cada etapa do método tem uma instrução pronta e testada. A IA sabe **quando** usar cada uma e **como** responder, com o mesmo padrão sempre. O resultado sai organizado, comparável entre objetivos, e o método serve para **qualquer** meta: estudo, carreira ou negócio. Montado o método uma vez, o próximo objetivo já começa com ele pronto.

---

## 2. Recursos do Notion e do ChatGPT usados, e por quê

**Notion (a estrutura e a memória do plano)**
- **Bases de dados (databases)**: guardam objetivos, marcos, tarefas, rotina, obstáculos e revisões. Escolhi bases, e não uma página de texto, porque permitem filtrar, ordenar e relacionar os dados.
- **Relações (relations)**: ligam tarefas a marcos, e marcos a objetivos. É o que permite ver, de um objetivo, tudo que depende dele.
- **Propriedades (Status, Datas, Seleção)**: dão o estado de cada item (a fazer / fazendo / feito), os prazos e as áreas, sem texto solto.
- **Visões (views)**: a mesma base aparece como tabela, calendário ou quadro, conforme o que a pessoa precisa olhar.

Usei o Notion porque ele é a **memória** do plano: fica salvo, organizado e dá para acompanhar ao longo do tempo. Funciona no plano gratuito.

**ChatGPT (o raciocínio do método)**
- **Instruções reutilizáveis (as habilidades)**: cada habilidade é um conjunto de instruções que ensina a IA a conduzir uma etapa. É o cérebro do método.
- **Conversa guiada**: a IA pergunta o contexto antes de sugerir, uma coisa por vez, em vez de despejar um plano genérico.

Usei o ChatGPT porque ele é o **raciocínio**: pega o objetivo, aplica o método e devolve o plano estruturado, que a pessoa registra no Notion. A IA tem limite de uso no plano gratuito, então as habilidades pedem **um pedido detalhado** em vez de muitas mensagens curtas.

Resumindo a divisão: **o ChatGPT pensa o plano, o Notion guarda e acompanha o plano.**

---

## 3. As instruções aplicadas (as habilidades)

O método tem seis habilidades. As cinco primeiras vêm da Trilha; a sexta eu acrescentei. Cada uma é um arquivo em [`skills/`](skills/), com nome, quando usar e as instruções completas.

| # | Habilidade | O que faz | Arquivo |
|---|-----------|-----------|---------|
| 1 | **esclarecer-objetivo** | Transforma um desejo vago em objetivo claro, com prazo e critério de sucesso | [1-esclarecer-objetivo.md](skills/1-esclarecer-objetivo.md) |
| 2 | **objetivo-em-plano** | Quebra o objetivo em marcos e tarefas, planejando de trás para frente | [2-objetivo-em-plano.md](skills/2-objetivo-em-plano.md) |
| 3 | **adaptar-rotina** | Encaixa as tarefas nos dias e horários reais da pessoa | [3-adaptar-rotina.md](skills/3-adaptar-rotina.md) |
| 4 | **antecipar-obstaculos** | Prevê o que pode dar errado e define um plano B para cada caso | [4-antecipar-obstaculos.md](skills/4-antecipar-obstaculos.md) |
| 5 | **revisar-progresso** | Revisão semanal: o que avançou, o que travou e o ajuste da próxima semana | [5-revisar-progresso.md](skills/5-revisar-progresso.md) |
| 6 | **priorizar-tarefas** (extra) | Ordena tarefas por impacto e esforço quando tudo parece urgente | [6-priorizar-tarefas.md](skills/6-priorizar-tarefas.md) |

**A habilidade extra e por quê:** as cinco da Trilha montam e acompanham o plano, mas não ajudam no momento em que a lista cresce e a pessoa **trava sem saber por onde começar**. Essa paralisia é uma das maiores causas de um plano parar. A habilidade `priorizar-tarefas` resolve isso, ordenando as tarefas por impacto e esforço e terminando sempre com **uma** tarefa para começar.

Um princípio comum a todas: a IA **pergunta o contexto antes de sugerir**, faz **uma pergunta por vez** e termina com um **próximo passo pequeno e claro**. É isso que mantém o plano andando.

---

## 4. A estrutura do Planner: bases, propriedades e relações

O Planner tem seis bases de dados ligadas. As quatro partes exigidas pelo desafio (plano de ação, rotina, obstáculos e acompanhamento) estão cobertas, mais Objetivos e Tarefas que as amarram.

### Bases e propriedades

**Objetivos** (o topo de tudo)
- Nome (título)
- Área (seleção: Estudo / Carreira / Negócio)
- Por quê (texto - a motivação)
- Prazo (data)
- Critério de sucesso (texto)
- Status (seleção: Ativo / Pausado / Concluído)
- Marcos (relação -> Plano de Ação)

**Plano de Ação** (os marcos, as etapas grandes)
- Nome (título)
- Objetivo (relação -> Objetivos)
- Ordem (número)
- Prazo (data)
- Status (seleção: A fazer / Fazendo / Feito)
- Tarefas (relação -> Tarefas)

**Tarefas** (o que fazer no dia a dia)
- Nome (título)
- Marco (relação -> Plano de Ação)
- Data (data)
- Duração estimada (número, em minutos)
- Energia (seleção: Alta / Média / Baixa - o foco que a tarefa exige)
- Status (seleção: A fazer / Fazendo / Feito)

**Rotina** (os blocos de tempo disponíveis)
- Bloco (título, ex.: "Estudo da manhã")
- Dia da semana (seleção)
- Horário (texto, ex.: "06:30-07:30")
- Tipo (seleção: Foco / Leve / Folga)

**Obstáculos** (o que pode dar errado e o plano B)
- Obstáculo (título)
- Objetivo (relação -> Objetivos)
- Probabilidade (seleção: Baixa / Média / Alta)
- Plano B (texto)

**Acompanhamento** (as revisões semanais)
- Data (título ou data)
- Objetivo (relação -> Objetivos)
- Avançou (texto)
- Travou (texto)
- Ajuste (texto)

### As relações (o que faz o Planner funcionar)

```
Objetivos  --<  Plano de Ação  --<  Tarefas
    |
    +--<  Obstáculos
    |
    +--<  Acompanhamento
```

Lendo a partir de um **Objetivo**, a pessoa vê todos os seus marcos; de cada **marco**, todas as tarefas; e, no mesmo objetivo, os obstáculos previstos e o histórico de revisões. É essa amarração que transforma seis listas soltas em um assistente.

### As visões sugeridas

- **Tarefas -> Calendário**: o que fazer em cada dia.
- **Tarefas -> Quadro por Status**: A fazer / Fazendo / Feito (estilo kanban).
- **Plano de Ação -> Tabela por Objetivo**: o mapa das etapas.
- **Acompanhamento -> Lista por data**: o diário do progresso.

Veja o mockup do Planner em [`images/`](images/).

---

## 5. Demonstração prática

**Objetivo escolhido (fictício):** o estudante fictício Rafael quer **ser aprovado no concurso de Técnico Judiciário em 6 meses**. Abaixo, o método rodando, habilidade por habilidade. A conversa completa com a IA respondendo está nos prints em [`images/`](images/).

### Habilidade 1 - esclarecer-objetivo

Entrada vaga: *"quero passar num concurso"*. Depois das perguntas da IA, o objetivo ficou registrado assim:

```
OBJETIVO
Nome:    Ser aprovado no concurso de Técnico Judiciário
Área:    Carreira
Por quê: estabilidade e um trabalho ligado à minha área
Prazo:   6 meses (prova em junho)
Sucesso: gabaritar os simulados de Português e Informática e passar na nota de corte
```

### Habilidade 2 - objetivo-em-plano (planejando de trás para frente)

```
PLANO DE AÇÃO - Aprovação no concurso
Marco 1: Edital estudado e cronograma montado (semana 1)
  - Ler o edital e listar as matérias com peso
  - Montar o cronograma por matéria
Marco 2: Base das matérias de maior peso (mês 1-3)
  - Estudar Português, Informática e Direito Administrativo pela teoria
  - Fazer exercícios ao fim de cada tópico
Marco 3: Revisão e simulados (mês 4-5)
  - Refazer os pontos fracos
  - Um simulado completo por semana
Marco 4: Reta final (mês 6)
  - Revisão por resumos
  - Ajuste de tempo de prova

PRIMEIRA TAREFA DA SEMANA: ler o edital e marcar as 3 matérias de maior peso
```

### Habilidade 3 - adaptar-rotina

Rafael (fictício) tem 2h por dia, de segunda a sábado, melhor foco de manhã:

```
SEMANA-MODELO
Segunda  06:00-07:00 Português (foco) | 20:00-21:00 exercícios
Terça    06:00-07:00 Informática (foco) | 20:00-21:00 exercícios
Quarta   06:00-07:00 Direito Adm. (foco) | 20:00-21:00 exercícios
Quinta   06:00-07:00 Português (foco) | 20:00-21:00 exercícios
Sexta    06:00-07:00 Informática (foco) | leitura leve à noite
Sábado   08:00-10:00 simulado / revisão da semana
FOLGA/REPOSIÇÃO: domingo, se algo ficou para trás
```

### Habilidade 4 - antecipar-obstaculos

```
OBSTÁCULOS E PLANOS B
Obstáculo:     Semana de trabalho puxada, sem a 1h da manhã
Probabilidade: Alta
Plano B:       Fazer 20 min de revisão no transporte, em vez de pular o dia

Obstáculo:     Desânimo no meio do caminho (mês 3-4)
Probabilidade: Média
Plano B:       Rever o "por quê" do objetivo e baixar a meta da semana, sem parar

Obstáculo:     Mudança na data da prova
Probabilidade: Baixa
Plano B:       Reencaixar o cronograma com a habilidade adaptar-rotina
```

### Habilidade 5 - revisar-progresso (fim da semana 1)

```
REVISÃO DA SEMANA - semana 1
Avançou: edital lido, cronograma montado, 4 dos 5 blocos de estudo feitos
Travou:  quinta à noite não rendeu (cansaço)
Ajuste:  manter o plano; usar o plano B dos 20 min nos dias puxados
Foco da próxima semana: começar Português pela teoria + 1 bloco de exercícios por dia
```

### Habilidade 6 - priorizar-tarefas (quando a lista cresceu)

```
PRIORIDADES
Faça agora (alto impacto, baixo esforço): refazer os erros do último simulado
Agende um bloco (alto impacto, alto esforço): estudar a teoria de Direito Adm.
Se sobrar tempo (baixo impacto, baixo esforço): organizar os resumos
Pode cortar (baixo impacto, alto esforço): refazer resumos bonitos de matéria já dominada
COMECE POR: refazer os 5 erros do último simulado
```

Ao final, o objetivo de Rafael não está concluído (não precisava estar), mas está **estruturado e andando**: um plano claro, encaixado na rotina, com planos B e um ciclo de revisão rodando.

---

## 6. Como usar o assistente

1. **Monte o Planner no Notion** com as seis bases e as relações da seção 4 (funciona no plano gratuito).
2. **Guarde as habilidades** de [`skills/`](skills/) onde você usa a IA (no ChatGPT, como instruções/GPT; no Notion AI; ou em qualquer assistente).
3. **Rode o método na ordem**: esclarecer o objetivo, virar plano, encaixar na rotina, prever obstáculos. Registre cada saída no Planner.
4. **Toda semana**, rode `revisar-progresso`. Quando travar na lista, rode `priorizar-tarefas`.
5. Para um novo objetivo, repita: o método já está pronto.

---

## 7. Evidências

Prints com dados fictícios na pasta [`images/`](images/):

| Arquivo | O que mostra |
|---------|--------------|
| `01-planner-notion.png` | Mockup do Planner no Notion: as bases Objetivos, Plano de Ação e Tarefas com dados de exemplo |
| `02-skill-objetivo-em-plano.png` | A habilidade objetivo-em-plano respondendo: o plano de ação gerado para o objetivo de exemplo |
| `03-skill-revisar-progresso.png` | A habilidade revisar-progresso respondendo: a revisão da semana |

---

## Estrutura do repositório

```
assistente-planejamento-ia/
├── README.md                      Este documento
├── skills/
│   ├── 1-esclarecer-objetivo.md
│   ├── 2-objetivo-em-plano.md
│   ├── 3-adaptar-rotina.md
│   ├── 4-antecipar-obstaculos.md
│   ├── 5-revisar-progresso.md
│   └── 6-priorizar-tarefas.md     Habilidade extra
└── images/                        Mockup do Planner e prints das habilidades
```

---

Autor: **Prof. Álvaro Machado Júnior** - [prof.alvaromjunior.com](https://prof.alvaromjunior.com)
Ferramenta do desafio: [Notion](https://www.notion.com/). Dados fictícios, para fins educativos.
