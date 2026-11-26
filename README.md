ï»¿# ARCKHÉref ê¢â¬â fêÂ¡brica de conteêÂºdo a partir de referêÂªncia

> **Escopo (lêÂª isto primeiro):** `ARCKHÉref` êÂ© uma **fêÂ¡brica de conteêÂºdo a partir de uma referêÂªncia de pessoa real**.
> Entro com **uma foto + uma histêÂ³ria** ê¢â â saem artefatos com a **mesma pessoa consistente**:
> **ficha de personagem (folder) ê¢â â pêÂ¡gina de quadrinho ê¢â â sêÂ©rie/episêÂ³dios ê¢â â filme.**
> O **ativo central êÂ© a referêÂªncia** (a pessoa real travada) ê¢â¬â ela atravessa todos os artefatos. Por isso
> "ref" no nome: tudo aqui *cria* ou *consome* essa referêÂªncia. **NêÂ£o êÂ© gaveta genêÂ©rica** ê¢â¬â se nêÂ£o envolve
> referêÂªncia de pessoa ê¢â â personagem ê¢â â histêÂ³ria, nêÂ£o entra aqui.

## Por que existe

Fazer **histêÂ³rias em quadrinhos com pessoas reais** esbarra sempre no mesmo nêÂ³: **manter o personagem igual**
entre quadros, pêÂ¡ginas e episêÂ³dios. A soluêÂ§êÂ£o êÂ© tratar a **referêÂªncia** (o *model sheet* da pessoa) como o
passo 0 que trava tudo. A partir dela, montar pêÂ¡ginas, sêÂ©ries e ê¢â¬â reusando o ecossistema de vêÂ­deo que jêÂ¡
existe ê¢â¬â motion comics narrados e filmes.

## O fluxo

```
1 FOTO (pessoa real) + HISTêâRIA
  ê¢â â FOLDER       (skill: ficha de referêÂªncia ê¢â¬â o model sheet que trava a pessoa)
  ê¢â â QUADRINHO    (skill: monta a pêÂ¡gina ê¢â¬â quadros sem texto + texto/balêÂµes em camada)
  ê¢â â [estêÂ¡tico]   pêÂ¡gina pronta (texto baked OU camada) ê¢â¬â 2 estilos: foto e cartoon
  ê¢â â [dinêÂ¢mico]   motion comic: cêÂ¢mera abre na prancha ê¢â â viaja pelos quadros + narraêÂ§êÂ£o
  ê¢â â Sêâ°RIE        (V2: vêÂ¡rias pêÂ¡ginas, carrossel, episêÂ³dios de um canal)
  ê¢â â FILME        (V3: vira vêÂ­deo ê¢â¬â reusa o videoprodutor)
```

## Estado

**V1 + V2 construêÂ­das; primeira sêÂ©rie completa produzida.** As skills `folder`, `quadrinho`, `motioncomic` (V1) e `serie` (V2 ê¢â¬â criador de sêÂ©rie) estêÂ£o **construêÂ­das e testadas** (suêÂ­te verde). A V2 jêÂ¡ gerou uma **sêÂ©rie inteira de exemplo** ê¢â¬â *A Escada InvisêÂ­vel de Lia* (a PirêÂ¢mide de Maslow), 20 episêÂ³dios êâ 10 pêÂ¡ginas em vêÂ­deo (bêÂ­blia + roteiros versionados em [`conteudo/`](conteudo/)). Filme (V3) permanece êÂ  frente. PêÂ¡gina do projeto (landing + guia): [`index.html`](index.html).

**VersêÂ£o atual: `v1.07.001`** ê¢â¬â esquema e histêÂ³rico no [Changelog](#changelog).

## Skills

- `skill/folder/` ê¢â¬â ê¢Åâ¦ **construêÂ­da** ê¢â¬â **cria a referêÂªncia**: a ficha do personagem (retrato + bio + traêÂ§os + grid), a partir de 1 foto ou texto. 2 layouts êâ 2 artes.
- `skill/quadrinho/` ê¢â¬â ê¢Åâ¦ **construêÂ­da** ê¢â¬â monta a **pêÂ¡gina de HQ/mangêÂ¡** (6 quadros textless + balêÂ£o/SFX/legenda em camada, colocaêÂ§êÂ£o de texto consciente de rosto), 2 modelos de pêÂ¡gina.
- `skill/motioncomic/` ê¢â¬â ê¢Åâ¦ **construêÂ­da** ê¢â¬â quadrinho em **vêÂ­deo** (TTS), em **duas formas**:
  - **Forma A ê¢â¬â slideshow** (`build_motion`): uma imagem por vez com zoom + narraêÂ§êÂ£o voz-off.
  - **Forma B ê¢â¬â cêÂ¢mera sobre a pêÂ¡gina de papel** (`build_travel`): monta a prancha real (grade 2êâ3) e a cêÂ¢mera viaja sobre ela, mergulhando em cada quadro durante a narraêÂ§êÂ£o, afastando e encaixando no prêÂ³ximo (`docs/02`). êâ° o modo "quadrinho de verdade".
- `skill/serie/` ê¢â¬â ê¢Åâ¦ **construêÂ­da (V2)** ê¢â¬â **criador de sêÂ©rie ponta a ponta**: assunto ê¢â â bêÂ­blia (folder + elenco + estilo + outline) ê¢â â apêÂ³s aprovar, gera todos os episêÂ³dios em texto/HQ/vêÂ­deo (reusa as skills acima) ê¢â â arquivos nomeados + `manifesto.json` numa pasta de destino. Defaults em `config.yaml`; runner hêÂ­brido (inline | mkivideos).
- `skill/referencias/` ê¢â¬â nêÂºcleo comum: estilos (foto/cartoon/mangêÂ¡), regra de consistêÂªncia, schema da referêÂªncia.

## Formatos de vêÂ­deo e o ecossistema (A / B / C)

O `motioncomic` entrega vêÂ­deo em **formas**, nomeadas no arquivo como `<serie>-a/-b/-c-epNN-ê¢â¬Â¦mp4` (a letra vem antes do `epNN`; A e B convivem na mesma pasta da sêÂ©rie):

- **Forma A ê¢â¬â slideshow** (ê¢Åâ¦): uma imagem (textless) por vez, push-in + narraêÂ§êÂ£o voz-off; balêÂ£o/SFX opcionais na imagem.
- **Forma B ê¢â¬â cêÂ¢mera sobre a pêÂ¡gina** (ê¢Åâ¦): monta a prancha real e a cêÂ¢mera viaja sobre a cêÂ³pia **textless** (voz-off), mergulhando em cada quadro.
- **Forma C ê¢â¬â filme cARCKHÉtogrêÂ¡fico** (ê°Å¸âÅ planejada): a versêÂ£o "filme" dos painêÂ©is. **Reusa o skill externo `diretor-animacao` como MOTOR** ê¢â¬â nêÂ£o reinventamos a direêÂ§êÂ£o nem falamos com o pixflow na mêÂ£o.

**Como a Forma C funciona (decisêÂ£o registrada):** reaproveita os **painêÂ©is textless + as narraêÂ§êÂµes** jêÂ¡ gerados pela Forma A (sem regerar imagem nem voz) e os entrega ao `diretor-animacao`, que **VêÅ ** cada imagem, **DECIDE** a cêÂ¢mera por quadro seguindo gramêÂ¡tica cARCKHÉtogrêÂ¡fica (18 movimentos + framing `from/to`, transiêÂ§êÂµes **nêÂ£o-uniformes**, curva de 3 atos, multi-shot em imagens ricas), aplica **look/grain/vinheta** e renderiza via **pixflow**. Para **desenho/ilustraêÂ§êÂ£o** (nosso caso), **`parallax = 0`** (regra de ouro do diretor) ê¢â¬â o "filme" vem da **cêÂ¢mera dirigida + transiêÂ§êÂµes + look**, nêÂ£o do 2.5D. Numa sêÂ©rie, roda **direto** (sem portêÂ£o de decupagem) episêÂ³dio a episêÂ³dio.

**Por que NêÆO os outros skills de vêÂ­deo do ecossistema, aqui:**
- **`videoprodutor`** ê¢â¬â orquestrador amplo (link/assunto ê¢â â vêÂ­deo do zero: plano + imagem + voz + render). Redundante para a Forma C: jêÂ¡ temos painêÂ©is textless e voz prontos; falta sêÂ³ a **direêÂ§êÂ£o** ê¢â¬â papel do `diretor-animacao`.
- **`video-plan-editor`** (plano de cena) ê¢â¬â plano de vêÂ­deo viral/estratêÂ©gia (beat sheet, presets). PropêÂ³sito diferente; nêÂ£o dirige imagens prontas.
- **`pixflow`** ê¢â¬â êÂ© o **motor de render de baixo nêÂ­vel** (parallax/efeitos/cêÂ¢mera via spec YAML `pixflow.movie/v1`). A Forma C **nêÂ£o** fala com ele direto: fala com o `diretor-animacao`, que decide a decupagem e gera o spec.

## Como usar

Cada skill êÂ© um pipeline Python rodado da raiz do repo; a saêÂ­da cai em `output/<id>/` (gitignorado).
PrêÂ©-requisitos: `ARCKHÉimg` (flux2-klein) em `localhost:8000`; para vêÂ­deo, `ARCKHÉvox` em `127.0.0.1:7860`; e `ffmpeg`/Chromium.

```python
# 1) referêÂªncia (folder)
import sys, json; sys.path.insert(0, "skill/folder/scripts")
from build_folder import build_folder
build_folder(json.load(open("ficha.json")),
             template_dir="skill/folder/templates/editorial-revista", arte="cartoon", modo="texto")

# 2) pêÂ¡gina de HQ (quadrinho) ê¢â¬â roteiro com exatamente 6 painêÂ©is
sys.path.insert(0, "skill/quadrinho/scripts")
from build_pagina import build_pagina
build_pagina(json.load(open("roteiro.json")),
             template_dir="skill/quadrinho/templates/grade-uniforme", arte="manga")

# 3) vêÂ­deo ê¢â¬â cêÂ¢mera sobre a pêÂ¡gina (motioncomic, Forma B); pêÂ¡ginas de 6 quadros
sys.path.insert(0, "skill/motioncomic/scripts")
from build_travel import build_video_travel
build_video_travel(json.load(open("roteiro.json")), voice="bella", arte="manga")
```

Guia completo, com exemplos e prêÂ©-requisitos: abra [`index.html`](index.html) (tambêÂ©m publicêÂ¡vel no GitHub Pages).
Cada `skill/<nome>/SKILL.md` traz a entrada esperada (schema do JSON) e os detalhes.

## Instalar como skills (Claude Code)

As skills sêÂ£o **instaladas individualmente** em `~/.claude/skills/` por **symlink** apontando pro `skill/<nome>` do repo, com **nome prefixado `ARCKHÉref-<nome>`** (evita conflito com skills de nome genêÂ©rico; o diretêÂ³rio no repo continua `skill/<nome>`).

### 1. PrêÂ©-requisitos
- **Python 3.10+** com `pyyaml`, `opencv-python`, `numpy` (`pip install pyyaml opencv-python numpy`).
- **ffmpeg** e **Chromium** (o render HTMLê¢â âPNG acha o Chromium do Playwright/sistema; ou defina `CHROMIUM_BIN`).
- **ServiêÂ§os locais** (conforme o que for usar): `ARCKHÉimg` (flux2-klein) em `http://localhost:8000` para imagem; `ARCKHÉvox` em `http://127.0.0.1:7860` para voz (TTS) nos tipos de vêÂ­deo.
- O **repo clonado** em algum lugar ê¢â¬â ex.: `~/projetos/ARCKHÉref`.

### 2. Instalar (symlinks)
```bash
REPO=~/projetos/ARCKHÉref            # caminho do repo clonado
for x in referencias folder quadrinho motioncomic serie; do
  ln -sfn "$REPO/skill/$x" ~/.claude/skills/ARCKHÉref-$x
done
# (opcional) atalho de descoberta ê¢â¬â util se rodar fora da arvore do repo:
export ARCKHÉREF_HOME="$REPO"        # ponha no seu ~/.bashrc para persistir
```
Instale **sêÂ³ as que quiser** ê¢â¬â mas respeite as **dependêÂªncias** (cada skill acha as irmêÂ£s em `~/.claude/skills/ARCKHÉref-<x>` por descoberta):

| skill | depende de |
|---|---|
| `ARCKHÉref-folder` | `ARCKHÉref-referencias` |
| `ARCKHÉref-quadrinho` | `ARCKHÉref-folder`, `ARCKHÉref-referencias` |
| `ARCKHÉref-motioncomic` | `ARCKHÉref-folder`, `ARCKHÉref-quadrinho`, `ARCKHÉref-referencias` |
| `ARCKHÉref-serie` | `ARCKHÉref-folder`, `ARCKHÉref-quadrinho`, `ARCKHÉref-motioncomic`, `ARCKHÉref-referencias` |

### 3. Verificar
```bash
ls -la ~/.claude/skills/ARCKHÉref-*          # devem ser symlinks pro repo
python3 -c "import sys; sys.path.insert(0,'$HOME/.claude/skills/ARCKHÉref-serie/scripts'); import build_serie; print('OK')"
```

Cada skill responde a **`/ARCKHÉref-<nome> help`** (folder, quadrinho, motioncomic, serie) com o resumo de uso e opêÂ§êÂµes.

> **Erro de referêÂªncia** ao usar uma skill sozinha = uma dependêÂªncia nêÂ£o encontrada (ex.: `folder`/`referencias`). SoluêÂ§êÂ£o: instale a skill irmêÂ£ (tabela acima) **ou** `export ARCKHÉREF_HOME=<caminho-do-repo>`.

## Documentos

- [`docs/00-escopo-e-visao.md`](docs/00-escopo-e-visao.md) ê¢â¬â o que êÂ©, e a visêÂ£o V1 / V2 / V3.
- [`docs/01-tipos-de-artefato.md`](docs/01-tipos-de-artefato.md) ê¢â¬â folder, pêÂ¡gina foto, pêÂ¡gina cartoon (com exemplos em `assets/exemplos/`).
- [`docs/02-motion-comic.md`](docs/02-motion-comic.md) ê¢â¬â a cêÂ¢mera que abre na prancha e viaja pelos quadros + narraêÂ§êÂ£o.
- [`docs/03-decisao-painel-a-painel.md`](docs/03-decisao-painel-a-painel.md) ê¢â¬â por que gerar quadro-a-quadro (caminho B), nêÂ£o a pêÂ¡gina num shot.
- [`docs/04-consistencia-pessoa-real.md`](docs/04-consistencia-pessoa-real.md) ê¢â¬â o nêÂ³ têÂ©cnico; Nano Banana êâ flux2-klein; o experimento a rodar.
- [`docs/05-reuso-ecossistema.md`](docs/05-reuso-ecossistema.md) ê¢â¬â pixflow / videoprodutor / mdd / ARCKHÉvox / ARCKHÉimg jêÂ¡ fazem ~80%.

## Exemplos

`assets/exemplos/` ê¢â¬â as 7 imagens de referêÂªncia feitas no ChatGPT que originaram este projeto
(3 folders, 1 pêÂ¡gina foto, 3 pêÂ¡ginas cartoon).

## Versionamento

Esquema **`v1.<recurso>.<bug>`** ê¢â¬â `major` fixo em **1** (linha V1 do produto); os outros dois sêÂ£o **contadores cumulativos**:

- **`<recurso>`** (2 dêÂ­gitos) ê¢â¬â **+1 a cada novo recurso/capacidade** entregue.
- **`<bug>`** (3 dêÂ­gitos) ê¢â¬â **+1 a cada correêÂ§êÂ£o de bug**.
- O nêÂºmero **sêÂ³ muda quando hêÂ¡ mudanêÂ§a real** de cêÂ³digo; **toda mudanêÂ§a entra no Changelog** abaixo (e vira uma tag git `vX.YY.ZZZ`). Doc/refactor sem efeito nêÂ£o bumpa.

## Changelog

- **`v1.07.001`** ê¢â¬â 2026-06-14 ê¢â¬â geraêÂ§êÂ£o **ancorada em imagem** (flux2-klein aceita 1ê¢â¬â4 referêÂªncias).
  - `[recurso]` **êâncora de imagem no gerador** ê¢â¬â validado que o `flux2-klein` **usa** `images=` (1ê¢â¬â4 refs; acima de 4 dêÂ¡ erro): a referêÂªncia carrega **identidade E estilo** do personagem, resolvendo o *drift* da geraêÂ§êÂ£o sêÂ³-texto. Removido o guard errado do `build_folder` (`model != "flux2-klein"`) ê¢â¬â `modo="foto"` agora manda a imagem ao klein.
  - `[recurso]` **Anchoring por quadro nos vêÂ­deos (opt-in)** ê¢â¬â `build_motion.build_video`, `build_travel.build_video_travel` e `quadrinho.build_pagina` aceitam `ancoras={entidade(lower)->caminho}` + `protagonista_id`; por quadro, juntam as refs do `quem`/`usa` (teto 4) e mandam `images=` ao gerador. `serie.build_serie` recebe `ancoras=` e repassa êÂ s Formas A/B. Default `None` = comportamento inalterado (texto puro).
  - `[nota]` `negative_prompt` êÂ© **ignorado** pelo flux2-klein (FLUX.2 nêÂ£o suporta); docstring do `imgclient` corrigida. *(Pendente p/ depois: derivar `ancoras` automaticamente da bêÂ­blia/folders no `serie` ê¢â¬â hoje o mapa vem do chamador.)*
- **`v1.06.002`** ê¢â¬â 2026-06-13 ê¢â¬â Forma C dirigida (aêÂ§êÂ£o) + correêÂ§êÂ£o do canon na Forma A.
  - `[recurso]` **Diretor determinêÂ­stico da Forma C** (`skill/motioncomic/scripts/forma_c_direcao.py`) ê¢â¬â gera `decupagem.json` + `miolo.movie.yaml` (spec pixflow) a partir do `forma-c.json`, **sem IA**: cêÂ¢mera variada por energia (look `acao-epico`, `crash_zoom`/`whip_pan`/`framing`, intensidade alta), `parallax 0`. Automatiza a Forma C com mais **aêÂ§êÂ£o** (atende o pedido de "menos sutil").
  - `[bug]` **Canon na Forma A** ê¢â¬â `build_motion.build_video` nêÂ£o dobrava a aparêÂªncia travada dos elementos `usa:[...]` (sêÂ³ a Forma B dobrava), fazendo personagens/objetos canêÂ´nicos (ex.: um cêÂ£o sêÂ£o-bernardo) sofrerem *drift* (virar golden/urso). Agora dobra igual êÂ  Forma B ê¢â â personagem recorrente consistente em A e C.
- **`v1.05.001`** ê¢â¬â 2026-06-13 ê¢â¬â QC de imagem tambêÂ©m no caminho de **vêÂ­deo**.
  - `[recurso]` `build_video_travel`/`build_video`/`_gen_image` passam a aceitar `generate_fn`; o `serie` injeta o QC (opt-in) tambêÂ©m nos vêÂ­deos (Formas A/B), nêÂ£o sêÂ³ na HQ ê¢â¬â fecha o follow-up de `v1.04.001`. Default off = inalterado.
- **`v1.04.001`** ê¢â¬â 2026-06-13 ê¢â¬â coerêÂªncia de imagem (personagem/bêÂ­blia + anatomia) e referêÂªncia por episêÂ³dio.
  - `[recurso]` **ReferêÂªncia efetiva por episêÂ³dio** ê¢â¬â quando um episêÂ³dio muda algo de um personagem/objeto canêÂ´nico (outra roupa, **uniforme**, estado) ou define um cenêÂ¡rio prêÂ³prio (`cenario_padrao`: estêÂ¡ no **riacho**, nêÂ£o na praia), o `serie` deriva `aparêÂªncia efetiva = canon da bêÂ­blia + delta do episêÂ³dio` (`variacoes`) e aplica em **todos** os painêÂ©is ê¢â¬â mantendo o canon. Persistido em `<ep>-referencias.json`. MêÂ³dulos: `folder/referencia.referencia_efetiva`, `serie/referencia_ep`.
  - `[recurso]` **QC da imagem por visêÂ£o (DESATIVADO por padrêÂ£o ê¢â¬â custo)** ê¢â¬â `folder/qc_imagem.gerar_revisado`: apêÂ³s gerar, **Claude vêÂª** e checa **personagem/cenêÂ¡rio/anatomia**; reprovou ê¢â â regenera (nova seed, atêÂ© N); reprovou tudo ê¢â â `flag` + `<img>.qc.json` e segue. Ativar: `ARCKHÉREF_QC=1` (+ `ANTHROPIC_API_KEY`). Default off = comportamento inalterado.
- **`v1.02.001`** ê¢â¬â 2026-06-13 ê¢â¬â revisêÂ£o da `motioncomic` (Formas B/C + narraêÂ§êÂ£o).
  - `[recurso]` **NarraêÂ§êÂ£o revisada antes do TTS** ê¢â¬â lêÂ©xico de pronêÂºncia editêÂ¡vel (`skill/motioncomic/scripts/pronuncias.json`: termo em inglêÂªs/outra lêÂ­ngua ê¢â â fonêÂ©tica PT) + normalizaêÂ§êÂ£o (espaêÂ§os/pontuaêÂ§êÂ£o) dentro de `tts.say`; lint opcional `tts.revisar_ortografia` (sinaliza acentuaêÂ§êÂ£o/pontuaêÂ§êÂ£o, nêÂ£o corrige).
  - `[recurso]` **Forma C dirigida com aêÂ§êÂ£o** ê¢â¬â `forma-c.json` passa a carregar `meta.direcao` (`energia` por gêÂªnero/tom + nota que instrui multi-shot 2ê¢â¬â4 por painel, `crash_zoom`/`whip_pan`, closes diretos via `framing.at`, `parallax 0`).
  - `[bug]` **Forma B ê¢â¬â navegaêÂ§êÂ£o clara** ê¢â¬â `HOLD_FILL` garante mergulho mêÂ­nimo por quadro (quadro grande do `manga-dinamico` nêÂ£o fica mais ~ pêÂ¡gina inteira/parado) + guarda `quadros êâ painêÂ©is` antes de renderizar.
- **`v1.00.000`** ê¢â¬â linha de base (inêÂ­cio do versionamento): `folder`, `quadrinho`, `motioncomic` (Formas A/B) e `serie` (V2) construêÂ­das e testadas; Forma C (coletor + wrapper de cards).

---

Projeto  - ARCKHÉe