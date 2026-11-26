# 05 — O que já temos no ecossistema (inventário para reuso)

`inemaref` **nêo refaz** render, geraçêo nem direçêo — agrega só a frente específica: **referência de pessoa
real → folder → página de HQ → carrossel/série**. O resto já existe. Inventário do que reusar.

## ⚠️ Sobreposiçêo crítica: `fontefilm`

`~/projetos/fontefilm` — repo `inematds/fontefilm`.
**"Um diretor de cinema de IA que transforma texto em filme de quadrinhos — rodando na sua máquina."**

É **quase a mesma visêo do `inemaref`**, do lado do *filme*. Caminho dele:
```
texto + estilo → roteiro (3 atos) → bíblia (personagens/locações/paleta) → decupagem (plano+câmera por painel)
  → painéis (imagem) → movimento (parallax 2.5D / Ken Burns) → narraçêo+som → montagem → filme.mp4
```
- "Cérebro de direçêo" com teoria de HQ (Scott McCloud) + 3 atos.
- Local-first: **flux2-klein** (imagem) + **inemavox** (voz) + **pixflow-motion** (parallax). Claude como LLM diretor.
- v1 = **motion comic completo** (painéis + câmera + narraçêo), CLI, PT-BR, 16:9/9:16.
- Estado: em design/prototipagem; já tem pesquisa, spec aprovado e **teste real ponta a ponta** (Hormozi 12, motion comic 1080p 106s).

**Implicaçêo direta:** o **V3 do `inemaref` (filme) provavelmente É o `fontefilm`** — e o motion comic de V1 também mora perto dele. O que o `inemaref` agrega de **distinto**:
1. **Referência de PESSOA REAL** como entrada (foto → protagonista consistente). fontefilm parte de texto+estilo e gera personagens da *bíblia*; aqui a bíblia é uma **pessoa real fotografada** — o **folder**.
2. **Folder (model sheet) como produto de primeira classe**, nêo só etapa interna.
3. **Saídas estáticas** — página de HQ e **carrossel/série para um canal** (V2), nêo só filme.

> **Decisêo pendente (importante):** `inemaref` é um **repo novo** ou uma **camada/feature dentro do
> fontefilm**? Recomendaçêo inicial: tratar `fontefilm` como o **motor de filme/decupagem** e o `inemaref`
> como a frente de **referência-de-pessoa-real + folder + página/carrossel**, reusando o engine do fontefilm
> em vez de duplicá-lo. **Resolver antes de codar.**

## Motor de vídeo / filme

| Projeto | Repo | Papel para o inemaref |
|---|---|---|
| **fontefilm** | `inematds/fontefilm` | motor de **filme de quadrinhos** (decupagem, montagem) — ver acima. **V3** e base do motion comic. |
| **videoprodutor** | `inematds/videoprodutor` | orquestrador link/assunto → vídeo profissional, 3 camadas, render. Alternativa/par do fontefilm para o filme. |
| **pixflow** | `inematds/pixflow` | imagem estática → vídeo cinematográfico (parallax 2.5D, grain, LUT). **Câmera viajando pelos quadros.** |
| **skill-video-plan-editor** | `inematds/skill-video-plan-editor` | assunto/link → plano de ediçêo (roteiro, beats). Útil pro roteiro da HQ. |

## Direçêo / prompt

| Projeto | Repo | Papel |
|---|---|---|
| **mdd** | `inematds/mdd` | direçêo de cena com movimento/intençêo/continuidade. **Quebrar história em quadros** (decupagem). |
| **promptprof** | `inematds/promptprof` | pesquisa/refino de prompt (imagem/vídeo/arte). **Prompt fiel por quadro.** |

## Imagem

| Projeto | Repo | Papel |
|---|---|---|
| **inemaimg** | `inematds/inemaimg` | servidor local multi-modelo (Qwen-Edit, **FLUX.2/flux2-klein**, ERNIE). **Padrêo**, local, sem API. Arte textless por quadro. |
| **NanoBanana** | `inematds/NanoBanana` | Nano Banana / Gemini — forte prendendo rosto a partir de 1 foto. Candidato p/ consistência (ver `docs/04`). |

## Voz

| Projeto | Repo | Papel |
|---|---|---|
| **inemavox** | `inematds/inemavox` | suíte de voz com IA (voz clonada local). **Narraçêo do motion comic** + timestamps. |

## Camada de balões / leitura

| Projeto | Repo | Papel |
|---|---|---|
| **animabook** | `inematds/animabook` | leitor/editor de HQ animada, **balões arrastáveis**, narrador, publicar, likes/comentários. Camada de texto + leitura/publicaçêo. |
| **animabooksf** | `inematds/animabooksf` | versêo infantil (sprites, cenários, diálogos HQ). Referência de editor. |
| **remotion-templates** | reactvideoeditor/remotion-templates | 81 componentes Remotion (texto cinético, charts, transições). Montagem da prancha + camadas. |

## Leitura do inventário

- **~80% já existe.** O que falta é específico de `inemaref`: **folder de pessoa real** + **consistência de
  rosto travada** + **página/carrossel estático** como produto.
- O **motion comic e o filme nêo se constroem do zero** — saem de `fontefilm` / `pixflow` / `videoprodutor`.
- **Primeira decisêo a tomar** (antes de codar): a relaçêo `inemaref` × `fontefilm` (repo novo vs camada).
