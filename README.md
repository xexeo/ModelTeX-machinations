<p align="center">
  <img src="logo.svg" alt="ModelTeX-machinations logo" width="440">
</p>

# ModelTeX-machinations

> **Status:** In development (WIP)

**Machinations game economy diagrams (Dormans 2010 / Adams & Dormans 2012) for LaTeX / TikZ** — part of the [ModelTeX](https://xexeo.github.io/ModelTeX/) family, built natively on the OMG Diagram Definition 1.1 (`modeltex-base`) core.

- **Web page (EN):** https://xexeo.github.io/ModelTeX-machinations/
- **Página Web (PT-BR):** https://xexeo.github.io/ModelTeX-machinations/pt/

## Planned Scope

- **Core Nodes:** `\MSource` (triangle up), `\MPool` (circle with graphical/numeric tokens), `\MDrain` (triangle down), `\MConverter` (triangle right with bar), `\MTrader` (opposing triangles), `\MGate` (diamond: deterministic/random), `\MDelay` (circle with hourglass/clock mark), `\MRegister` (octagon/box formula register), and `\MEndCondition` (double-ring stop node).
- **Activation Modes:** `passive` (default), `interactive` (double outline), `automatic` (`*`), and `onstart` (`s`).
- **Connections:** `\MResource` (solid resource flow with rate/random labels like `1`, `D6`, `all`), `\MState` (dashed state modifier with `+1`, `-2`, `>5`), `\MTrigger` (dashed `*` trigger), and `\MActivator` (conditional gate/activator).
- **OMG DD 1.1 & Monochrome:** Full ID/endpoint validation via `modeltex-base`, global/scoped `\ModelTeXSetStyle`, and strict black-and-white `[monochrome]` output verified on both `pdfLaTeX` and `LuaLaTeX`.

## Repository Structure

- `modeltex-machinations.dtx` / `modeltex-machinations.ins` — Single literate source (manual, package, and executable test suite).
- `examples/` — Standalone TikZ example sources (see [`examples/README.md`](examples/README.md)).
- `docs/` — GitHub Pages site, compiled PDF manual, and rendered PNG gallery (see [`docs/README.md`](docs/README.md)).

## Author & License

Geraldo Xexéo — Programa de Engenharia de Sistemas e Computação, COPPE, Universidade Federal do Rio de Janeiro.
Licensed under LPPL 1.3c or later.
