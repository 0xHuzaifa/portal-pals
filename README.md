# Portal Pals

A single-file browser endless runner built at **GDG DevFest 2026**.

**Play live:** https://mascot-dash-hz26.web.app

## Demo

<a href="https://mascot-dash-hz26.web.app">
  <img src="https://res.cloudinary.com/dnanaysnp/video/upload/w_640,fps_8,du_10,f_gif,q_40/v1797874742/portal-pals-demo_adreob.gif" width="100%" alt="Portal Pals Demo">
</a>

[▶ Watch full HD video](https://res.cloudinary.com/dnanaysnp/video/upload/v1797874742/portal-pals-demo_adreob.mp4)

## Features

- **Shout Mode (Voice Control):** Turn on your microphone (`🎤 SHOUT MODE` or `M`) to jump by shouting, using Web Audio API `AnalyserNode` with adaptive background noise gating.
- **Mid-Run Portal Swaps:** Portals appear during your run and swap both your world and character:
  - **Rex** (*Neon City*) — Double jump + Slam to smash bugs
  - **Bolt** (*Circuit Valley*) — Shield + Star magnet
  - **Pip** (*Sky Reef*) — Flap forever + Dash through obstacles
  - **Digby** (*Lava Core*) — Burrow under obstacles
- **Zero Dependencies:** Everything lives in [`index.html`](index.html) using HTML5 Canvas, procedural Web Audio API synth sound (no audio files), local high-score/mission persistence, and Web Share API score cards.

## Controls

- **Jump:** `Space`, `W`, `ArrowUp`, tap/click, or shout in **Shout Mode**
- **Ability:** `Shift`, `X`, `ArrowDown`, right-click, or the on-screen `ABILITY` button
- **Toggle Shout Mode:** `M`
- **Pause / Menu:** `P` / `Esc`
