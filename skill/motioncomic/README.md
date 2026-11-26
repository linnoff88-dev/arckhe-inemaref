# skill: motioncomic

**Quadrinho em VÍDEO com zoom** (motion comic, `../../docs/02`). A câmera dá **zoom em cada quadro
durante a sua narraçêo**; voz via `inemavox`, balêo/SFX em camada, narraçêo é voz-off.

> **Construída (V1).** Entrada: [`SKILL.md`](SKILL.md). Pipeline: quadro textless (flux2-klein) →
> balêo/SFX → narraçêo (TTS) → `ffmpeg zoompan` (push-in) → MP4 16:9. Reusa `imgclient`/`render`/
> `artes` do `folder`. Pré-req: `inemaimg` (:8000) + daemon `inemavox` (:7860).

Demo gerada: *"A Escada Invisível de Lia"* (Pirâmide de Maslow) — 10 páginas / 50 quadros / ~4m47s.
