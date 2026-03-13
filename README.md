# 🐍 Retro Snake

A classic Snake game with a Nokia 3310 aesthetic — single HTML file, no dependencies, works offline. Just download and open in any modern browser.

## Play

Download `snake-game.html` and open it in Chrome, Edge, or Firefox. No installation required.

## Controls

| Key | Action |
|-----|--------|
| Arrow keys | Move snake |
| Enter | Select mode / Restart |

## Game Modes

| Mode | Grid | Feel |
|------|------|------|
| Noob | 20×20 | Lots of room to breathe |
| Easy | 20×15 | Slightly tighter, wider than tall |
| Classic | 18×12 | Authentic Nokia proportions |
| Hard | 10×10 | Very little room to manoeuvre |
| Extreme | 8×8 | Genuinely unpleasant |

High scores are tracked per mode during your session.

## Technical Notes

- Single `.html` file — all HTML, CSS, and JavaScript inline
- HTML5 Canvas with `requestAnimationFrame` for smooth interpolated movement
- Input queue (3 slots) for responsive multi-turn direction changes
- No `eval()`, no external requests, no cookies, no storage
- Content Security Policy header included
- ~14KB total

## The Experiment

This game was built as a test of the **BMADS** pipeline — a structured agentic development workflow:

| Stage | Role | Model |
|-------|------|-------|
| B — Blueprint | Product Manager | Claude Opus 4.6 |
| M — Manifest | Architect | Claude Opus 4.6 |
| A — Assemble | Developer | Qwen 3.5:27B (local, via Ollama) |
| D — Debug | QA Engineer | GPT-5.3-Codex |
| S — Secure | Security Engineer | Claude Opus 4.6 |

Each stage produced a structured artefact (`docs/bmad/`) that fed into the next. A human reviewed and approved each handoff. Bug fixes and iterations looped back through the Developer stage.

The interesting finding: using a free local model (Qwen 3.5:27B running on an RTX 3090) for the actual code generation worked well for a project of this complexity. The expensive models handled the thinking — requirements, architecture, and security reasoning — while Qwen handled the implementation.

Total cloud cost for this project: a handful of Opus and Codex tokens across 5 sub-agent runs.

## License

MIT — see [LICENSE](LICENSE).
