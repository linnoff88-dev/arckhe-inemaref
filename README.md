# inemaref â€” fÃ¡brica de conteÃºdo a partir de referÃªncia

> **Escopo (lÃª isto primeiro):** `inemaref` Ã© uma **fÃ¡brica de conteÃºdo a partir de uma referÃªncia de pessoa real**.
> Entro com **uma foto + uma histÃ³ria** â†’ saem artefatos com a **mesma pessoa consistente**:
> **ficha de personagem (folder) â†’ pÃ¡gina de quadrinho â†’ sÃ©rie/episÃ³dios â†’ filme.**
> O **ativo central Ã© a referÃªncia** (a pessoa real travada) â€” ela atravessa todos os artefatos. Por isso
> "ref" no nome: tudo aqui *cria* ou *consome* essa referÃªncia. **NÃ£o Ã© gaveta genÃ©rica** â€” se nÃ£o envolve
> referÃªncia de pessoa â†’ personagem â†’ histÃ³ria, nÃ£o entra aqui.

## Por que existe

Fazer **histÃ³rias em quadrinhos com pessoas reais** esbarra sempre no mesmo nÃ³: **manter o personagem igual**
entre quadros, pÃ¡ginas e episÃ³dios. A soluÃ§Ã£o Ã© tratar a **referÃªncia** (o *model sheet* da pessoa) como o
passo 0 que trava tudo. A partir dela, montar pÃ¡ginas, sÃ©ries e â€” reusando o ecossistema de vÃ­deo que jÃ¡
existe â€” motion comics narrados e filmes.

## O fluxo

```
1 FOTO (pessoa real) + HISTÃ“RIA
  â†’ FOLDER       (skill: ficha de referÃªncia â€” o model sheet que trava a pessoa)
  â†’ QUADRINHO    (skill: monta a pÃ¡gina â€” quadros sem texto + texto/balÃµes em camada)
  â†’ [estÃ¡tico]   pÃ¡gina pronta (texto baked OU camada) â€” 2 estilos: foto e cartoon
  â†’ [dinÃ¢mico]   motion comic: cÃ¢mera abre na prancha â†’ viaja pelos quadros + narraÃ§Ã£o
  â†’ SÃ‰RIE        (V2: vÃ¡rias pÃ¡ginas, carrossel, episÃ³dios de um canal)
  â†’ FILME        (V3: vira vÃ­deo â€” reusa o videoprodutor)
```

## Estado

**V1 + V2 construÃ­das; primeira sÃ©rie completa produzida.** As skills `folder`, `quadrinho`, `motioncomic` (V1) e `serie` (V2 â€” criador de sÃ©rie) estÃ£o **construÃ­das e testadas** (suÃ­te verde). A V2 jÃ¡ gerou uma **sÃ©rie inteira de exemplo** â€” *A Escada InvisÃ­vel de Lia* (a PirÃ¢mide de Maslow), 20 episÃ³dios Ã— 10 pÃ¡ginas em vÃ­deo (bÃ­blia + roteiros versionados em [`conteudo/`](conteudo/)). Filme (V3) permanece Ã  frente. PÃ¡gina do projeto (landing + guia): [`index.html`](index.html).

**VersÃ£o atual: `v1.07.001`** â€” esquema e histÃ³rico no [Changelog](#changelog).

## Skills

- `skill/folder/` â€” âœ… **construÃ­da** â€” **cria a referÃªncia**: a ficha do personagem (retrato + bio + traÃ§os + grid), a partir de 1 foto ou texto. 2 layouts Ã— 2 artes.
- `skill/quadrinho/` â€” âœ… **construÃ­da** â€” monta a **pÃ¡gina de HQ/mangÃ¡** (6 quadros textless + balÃ£o/SFX/legenda em camada, colocaÃ§Ã£o de texto consciente de rosto), 2 modelos de pÃ¡gina.
- `skill/motioncomic/` â€” âœ… **construÃ­da** â€” quadrinho em **vÃ­deo** (TTS), em **duas formas**:
  - **Forma A â€” slideshow** (`build_motion`): uma imagem por vez com zoom + narraÃ§Ã£o voz-off.
  - **Forma B â€” cÃ¢mera sobre a pÃ¡gina de papel** (`build_travel`): monta a prancha real (grade 2Ã—3) e a cÃ¢mera viaja sobre ela, mergulhando em cada quadro durante a narraÃ§Ã£o, afastando e encaixando no prÃ³ximo (`docs/02`). Ã‰ o modo "quadrinho de verdade".
- `skill/serie/` â€” âœ… **construÃ­da (V2)** â€” **criador de sÃ©rie ponta a ponta**: assunto â†’ bÃ­blia (folder + elenco + estilo + outline) â†’ apÃ³s aprovar, gera todos os episÃ³dios em texto/HQ/vÃ­deo (reusa as skills acima) â†’ arquivos nomeados + `manifesto.json` numa pasta de destino. Defaults em `config.yaml`; runner hÃ­brido (inline | mkivideos).
- `skill/referencias/` â€” nÃºcleo comum: estilos (foto/cartoon/mangÃ¡), regra de consistÃªncia, schema da referÃªncia.

## Formatos de vÃ­deo e o ecossistema (A / B / C)

O `motioncomic` entrega vÃ­deo em **formas**, nomeadas no arquivo como `<serie>-a/-b/-c-epNN-â€¦mp4` (a letra vem antes do `epNN`; A e B convivem na mesma pasta da sÃ©rie):

- **Forma A â€” slideshow** (âœ…): uma imagem (textless) por vez, push-in + narraÃ§Ã£o voz-off; balÃ£o/SFX opcionais na imagem.
- **Forma B â€” cÃ¢mera sobre a pÃ¡gina** (âœ…): monta a prancha real e a cÃ¢mera viaja sobre a cÃ³pia **textless** (voz-off), mergulhando em cada quadro.
- **Forma C â€” filme cinematogrÃ¡fico** (ðŸ”œ planejada): a versÃ£o "filme" dos painÃ©is. **Reusa o skill externo `diretor-animacao` como MOTOR** â€” nÃ£o reinventamos a direÃ§Ã£o nem falamos com o pixflow na mÃ£o.

**Como a Forma C funciona (decisÃ£o registrada):** reaproveita os **painÃ©is textless + as narraÃ§Ãµes** jÃ¡ gerados pela Forma A (sem regerar imagem nem voz) e os entrega ao `diretor-animacao`, que **VÃŠ** cada imagem, **DECIDE** a cÃ¢mera por quadro seguindo gramÃ¡tica cinematogrÃ¡fica (18 movimentos + framing `from/to`, transiÃ§Ãµes **nÃ£o-uniformes**, curva de 3 atos, multi-shot em imagens ricas), aplica **look/grain/vinheta** e renderiza via **pixflow**. Para **desenho/ilustraÃ§Ã£o** (nosso caso), **`parallax = 0`** (regra de ouro do diretor) â€” o "filme" vem da **cÃ¢mera dirigida + transiÃ§Ãµes + look**, nÃ£o do 2.5D. Numa sÃ©rie, roda **direto** (sem portÃ£o de decupagem) episÃ³dio a episÃ³dio.

**Por que NÃƒO os outros skills de vÃ­deo do ecossistema, aqui:**
- **`videoprodutor`** â€” orquestrador amplo (link/assunto â†’ vÃ­deo do zero: plano + imagem + voz + render). Redundante para a Forma C: jÃ¡ temos painÃ©is textless e voz prontos; falta sÃ³ a **direÃ§Ã£o** â€” papel do `diretor-animacao`.
- **`video-plan-editor`** (plano de cena) â€” plano de vÃ­deo viral/estratÃ©gia (beat sheet, presets). PropÃ³sito diferente; nÃ£o dirige imagens prontas.
- **`pixflow`** â€” Ã© o **motor de render de baixo nÃ­vel** (parallax/efeitos/cÃ¢mera via spec YAML `pixflow.movie/v1`). A Forma C **nÃ£o** fala com ele direto: fala com o `diretor-animacao`, que decide a decupagem e gera o spec.

## Como usar

Cada skill Ã© um pipeline Python rodado da raiz do repo; a saÃ­da cai em `output/<id>/` (gitignorado).
PrÃ©-requisitos: `inemaimg` (flux2-klein) em `localhost:8000`; para vÃ­deo, `inemavox` em `127.0.0.1:7860`; e `ffmpeg`/Chromium.

```python
# 1) referÃªncia (folder)
import sys, json; sys.path.insert(0, "skill/folder/scripts")
from build_folder import build_folder
build_folder(json.load(open("ficha.json")),
             template_dir="skill/folder/templates/editorial-revista", arte="cartoon", modo="texto")

# 2) pÃ¡gina de HQ (quadrinho) â€” roteiro com exatamente 6 painÃ©is
sys.path.insert(0, "skill/quadrinho/scripts")
from build_pagina import build_pagina
build_pagina(json.load(open("roteiro.json")),
             template_dir="skill/quadrinho/templates/grade-uniforme", arte="manga")

# 3) vÃ­deo â€” cÃ¢mera sobre a pÃ¡gina (motioncomic, Forma B); pÃ¡ginas de 6 quadros
sys.path.insert(0, "skill/motioncomic/scripts")
from build_travel import build_video_travel
build_video_travel(json.load(open("roteiro.json")), voice="bella", arte="manga")
```

Guia completo, com exemplos e prÃ©-requisitos: abra [`index.html`](index.html) (tambÃ©m publicÃ¡vel no GitHub Pages).
Cada `skill/<nome>/SKILL.md` traz a entrada esperada (schema do JSON) e os detalhes.

## Instalar como skills (Claude Code)

As skills sÃ£o **instaladas individualmente** em `~/.claude/skills/` por **symlink** apontando pro `skill/<nome>` do repo, com **nome prefixado `inemaref-<nome>`** (evita conflito com skills de nome genÃ©rico; o diretÃ³rio no repo continua `skill/<nome>`).

### 1. PrÃ©-requisitos
- **Python 3.10+** com `pyyaml`, `opencv-python`, `numpy` (`pip install pyyaml opencv-python numpy`).
- **ffmpeg** e **Chromium** (o render HTMLâ†’PNG acha o Chromium do Playwright/sistema; ou defina `CHROMIUM_BIN`).
- **ServiÃ§os locais** (conforme o que for usar): `inemaimg` (flux2-klein) em `http://localhost:8000` para imagem; `inemavox` em `http://127.0.0.1:7860` para voz (TTS) nos tipos de vÃ­deo.
- O **repo clonado** em algum lugar â€” ex.: `~/projetos/inemaref`.

### 2. Instalar (symlinks)
```bash
REPO=~/projetos/inemaref            # caminho do repo clonado
for x in referencias folder quadrinho motioncomic serie; do
  ln -sfn "$REPO/skill/$x" ~/.claude/skills/inemaref-$x
done
# (opcional) atalho de descoberta â€” util se rodar fora da arvore do repo:
export INEMAREF_HOME="$REPO"        # ponha no seu ~/.bashrc para persistir
```
Instale **sÃ³ as que quiser** â€” mas respeite as **dependÃªncias** (cada skill acha as irmÃ£s em `~/.claude/skills/inemaref-<x>` por descoberta):

| skill | depende de |
|---|---|
| `inemaref-folder` | `inemaref-referencias` |
| `inemaref-quadrinho` | `inemaref-folder`, `inemaref-referencias` |
| `inemaref-motioncomic` | `inemaref-folder`, `inemaref-quadrinho`, `inemaref-referencias` |
| `inemaref-serie` | `inemaref-folder`, `inemaref-quadrinho`, `inemaref-motioncomic`, `inemaref-referencias` |

### 3. Verificar
```bash
ls -la ~/.claude/skills/inemaref-*          # devem ser symlinks pro repo
python3 -c "import sys; sys.path.insert(0,'$HOME/.claude/skills/inemaref-serie/scripts'); import build_serie; print('OK')"
```

Cada skill responde a **`/inemaref-<nome> help`** (folder, quadrinho, motioncomic, serie) com o resumo de uso e opÃ§Ãµes.

> **Erro de referÃªncia** ao usar uma skill sozinha = uma dependÃªncia nÃ£o encontrada (ex.: `folder`/`referencias`). SoluÃ§Ã£o: instale a skill irmÃ£ (tabela acima) **ou** `export INEMAREF_HOME=<caminho-do-repo>`.

## Documentos

- [`docs/00-escopo-e-visao.md`](docs/00-escopo-e-visao.md) â€” o que Ã©, e a visÃ£o V1 / V2 / V3.
- [`docs/01-tipos-de-artefato.md`](docs/01-tipos-de-artefato.md) â€” folder, pÃ¡gina foto, pÃ¡gina cartoon (com exemplos em `assets/exemplos/`).
- [`docs/02-motion-comic.md`](docs/02-motion-comic.md) â€” a cÃ¢mera que abre na prancha e viaja pelos quadros + narraÃ§Ã£o.
- [`docs/03-decisao-painel-a-painel.md`](docs/03-decisao-painel-a-painel.md) â€” por que gerar quadro-a-quadro (caminho B), nÃ£o a pÃ¡gina num shot.
- [`docs/04-consistencia-pessoa-real.md`](docs/04-consistencia-pessoa-real.md) â€” o nÃ³ tÃ©cnico; Nano Banana Ã— flux2-klein; o experimento a rodar.
- [`docs/05-reuso-ecossistema.md`](docs/05-reuso-ecossistema.md) â€” pixflow / videoprodutor / mdd / inemavox / inemaimg jÃ¡ fazem ~80%.

## Exemplos

`assets/exemplos/` â€” as 7 imagens de referÃªncia feitas no ChatGPT que originaram este projeto
(3 folders, 1 pÃ¡gina foto, 3 pÃ¡ginas cartoon).

## Versionamento

Esquema **`v1.<recurso>.<bug>`** â€” `major` fixo em **1** (linha V1 do produto); os outros dois sÃ£o **contadores cumulativos**:

- **`<recurso>`** (2 dÃ­gitos) â€” **+1 a cada novo recurso/capacidade** entregue.
- **`<bug>`** (3 dÃ­gitos) â€” **+1 a cada correÃ§Ã£o de bug**.
- O nÃºmero **sÃ³ muda quando hÃ¡ mudanÃ§a real** de cÃ³digo; **toda mudanÃ§a entra no Changelog** abaixo (e vira uma tag git `vX.YY.ZZZ`). Doc/refactor sem efeito nÃ£o bumpa.

## Changelog

- **`v1.07.001`** â€” 2026-06-14 â€” geraÃ§Ã£o **ancorada em imagem** (flux2-klein aceita 1â€“4 referÃªncias).
  - `[recurso]` **Ã‚ncora de imagem no gerador** â€” validado que o `flux2-klein` **usa** `images=` (1â€“4 refs; acima de 4 dÃ¡ erro): a referÃªncia carrega **identidade E estilo** do personagem, resolvendo o *drift* da geraÃ§Ã£o sÃ³-texto. Removido o guard errado do `build_folder` (`model != "flux2-klein"`) â€” `modo="foto"` agora manda a imagem ao klein.
  - `[recurso]` **Anchoring por quadro nos vÃ­deos (opt-in)** â€” `build_motion.build_video`, `build_travel.build_video_travel` e `quadrinho.build_pagina` aceitam `ancoras={entidade(lower)->caminho}` + `protagonista_id`; por quadro, juntam as refs do `quem`/`usa` (teto 4) e mandam `images=` ao gerador. `serie.build_serie` recebe `ancoras=` e repassa Ã s Formas A/B. Default `None` = comportamento inalterado (texto puro).
  - `[nota]` `negative_prompt` Ã© **ignorado** pelo flux2-klein (FLUX.2 nÃ£o suporta); docstring do `imgclient` corrigida. *(Pendente p/ depois: derivar `ancoras` automaticamente da bÃ­blia/folders no `serie` â€” hoje o mapa vem do chamador.)*
- **`v1.06.002`** â€” 2026-06-13 â€” Forma C dirigida (aÃ§Ã£o) + correÃ§Ã£o do canon na Forma A.
  - `[recurso]` **Diretor determinÃ­stico da Forma C** (`skill/motioncomic/scripts/forma_c_direcao.py`) â€” gera `decupagem.json` + `miolo.movie.yaml` (spec pixflow) a partir do `forma-c.json`, **sem IA**: cÃ¢mera variada por energia (look `acao-epico`, `crash_zoom`/`whip_pan`/`framing`, intensidade alta), `parallax 0`. Automatiza a Forma C com mais **aÃ§Ã£o** (atende o pedido de "menos sutil").
  - `[bug]` **Canon na Forma A** â€” `build_motion.build_video` nÃ£o dobrava a aparÃªncia travada dos elementos `usa:[...]` (sÃ³ a Forma B dobrava), fazendo personagens/objetos canÃ´nicos (ex.: um cÃ£o sÃ£o-bernardo) sofrerem *drift* (virar golden/urso). Agora dobra igual Ã  Forma B â†’ personagem recorrente consistente em A e C.
- **`v1.05.001`** â€” 2026-06-13 â€” QC de imagem tambÃ©m no caminho de **vÃ­deo**.
  - `[recurso]` `build_video_travel`/`build_video`/`_gen_image` passam a aceitar `generate_fn`; o `serie` injeta o QC (opt-in) tambÃ©m nos vÃ­deos (Formas A/B), nÃ£o sÃ³ na HQ â€” fecha o follow-up de `v1.04.001`. Default off = inalterado.
- **`v1.04.001`** â€” 2026-06-13 â€” coerÃªncia de imagem (personagem/bÃ­blia + anatomia) e referÃªncia por episÃ³dio.
  - `[recurso]` **ReferÃªncia efetiva por episÃ³dio** â€” quando um episÃ³dio muda algo de um personagem/objeto canÃ´nico (outra roupa, **uniforme**, estado) ou define um cenÃ¡rio prÃ³prio (`cenario_padrao`: estÃ¡ no **riacho**, nÃ£o na praia), o `serie` deriva `aparÃªncia efetiva = canon da bÃ­blia + delta do episÃ³dio` (`variacoes`) e aplica em **todos** os painÃ©is â€” mantendo o canon. Persistido em `<ep>-referencias.json`. MÃ³dulos: `folder/referencia.referencia_efetiva`, `serie/referencia_ep`.
  - `[recurso]` **QC da imagem por visÃ£o (DESATIVADO por padrÃ£o â€” custo)** â€” `folder/qc_imagem.gerar_revisado`: apÃ³s gerar, **Claude vÃª** e checa **personagem/cenÃ¡rio/anatomia**; reprovou â†’ regenera (nova seed, atÃ© N); reprovou tudo â†’ `flag` + `<img>.qc.json` e segue. Ativar: `INEMAREF_QC=1` (+ `ANTHROPIC_API_KEY`). Default off = comportamento inalterado.
- **`v1.02.001`** â€” 2026-06-13 â€” revisÃ£o da `motioncomic` (Formas B/C + narraÃ§Ã£o).
  - `[recurso]` **NarraÃ§Ã£o revisada antes do TTS** â€” lÃ©xico de pronÃºncia editÃ¡vel (`skill/motioncomic/scripts/pronuncias.json`: termo em inglÃªs/outra lÃ­ngua â†’ fonÃ©tica PT) + normalizaÃ§Ã£o (espaÃ§os/pontuaÃ§Ã£o) dentro de `tts.say`; lint opcional `tts.revisar_ortografia` (sinaliza acentuaÃ§Ã£o/pontuaÃ§Ã£o, nÃ£o corrige).
  - `[recurso]` **Forma C dirigida com aÃ§Ã£o** â€” `forma-c.json` passa a carregar `meta.direcao` (`energia` por gÃªnero/tom + nota que instrui multi-shot 2â€“4 por painel, `crash_zoom`/`whip_pan`, closes diretos via `framing.at`, `parallax 0`).
  - `[bug]` **Forma B â€” navegaÃ§Ã£o clara** â€” `HOLD_FILL` garante mergulho mÃ­nimo por quadro (quadro grande do `manga-dinamico` nÃ£o fica mais ~ pÃ¡gina inteira/parado) + guarda `quadros Ã— painÃ©is` antes de renderizar.
- **`v1.00.000`** â€” linha de base (inÃ­cio do versionamento): `folder`, `quadrinho`, `motioncomic` (Formas A/B) e `serie` (V2) construÃ­das e testadas; Forma C (coletor + wrapper de cards).

---

Projeto adaptado da comunidade INEMA TDS - Marca Arckhe