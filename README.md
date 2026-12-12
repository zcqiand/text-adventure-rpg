# Text Adventure RPG Game

English | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md)

A single-process, zero-external-dependency command-line text adventure RPG with an optional Web/API layer. Companion to Volumes 1 and 2 of *Harness Engineering: Building Reliable Systems around Claude Code*.

## Quick Start

```bash
pip install -e .          # Install dependencies (Python 3.10+)
text-rpg                  # Core exploration edition (Book 1 case)
text-full-rpg             # Combat-integrated edition (historical entry; originally the Book 2 Volume 3 case; that book has since been rebound away from this repo and the entry point is kept)
LLM_MODE=mock text-rpg-web  # Web/API layer (FastAPI, defaults to 127.0.0.1:8805)
pytest -q                 # Full test suite
```

## Web Frontend

`frontend/` is a React 18 + Vite + TS single-page app (the combat edition brought to the web: pick a class → explore → battle → save/load, with a phosphor-CRT terminal look):

```bash
cd frontend
npm install --registry=https://registry.npmmirror.com
npm run build             # tsc strict + vite build gate
npm run dev               # vite dev on 5805, /api proxied to 8805
```

The frontend code only makes same-origin relative `/api` requests; in dev the vite proxy handles them. For backend `.env` configuration see `.env.example` (with `LLM_MODE=live`, an OpenAI-compatible narrative endpoint is used; keys stay only in the local `.env` and are never committed).

## Features

- **Dual entry points in parallel**: `text-rpg` core exploration edition / `text-full-rpg` combat-integrated edition, sharing scene data
- **Web/API layer**: FastAPI wraps the combat-edition state machine (`text-rpg-web`); the React frontend plays all three states; the CLI entry keeps zero third-party dependencies, and the API depends only on fastapi+uvicorn
- **Scene exploration**: `go <direction>` / `look`; you cannot leave while enemies are present
- **Turn-based combat**: normal attacks + skills (consume MP, deal more damage; auto-downgrades when MP is insufficient)
- **Three classes**: Warrior (high HP) / Mage (high MP) / Rogue (high attack)
- **Multi-slot saves**: manual `save`/`load` + automatic checkpoint every 5 turns (ring buffer keeps the latest 3)
- **Undo**: `undo` rolls the player back the last 10 steps
- **Dynamic narrative**: optional LLM rendering, local deterministic template by default (zero network dependency)

## Tech Stack

| Technology | Version |
| :--- | :--- |
| Python | 3.10+ |
| Standard library first | — |
| Test framework | pytest |

> Dependency versions match the `version_lock` in `version-lock.json`; no libraries outside the lock are introduced.

## Companion Book and Chapter Mapping

### Book 1: *Harness Engineering: Building Reliable Systems around Claude Code* (Volumes 1–2)

Companion version: `v2.0.0-20260625` (Chapters 1–10 of this book reference source files based on this tag; `v2.0.1-20261005` restored the Chapter 5 artifact `.claude/settings.json` and added tests, without changing the referenced file contents)

| Chapter | Topic | Source Files |
| :--- | :--- | :--- |
| 1 Origin of the Harness | Case introduction | Repository layout as a whole |
| 4 Context governance | Project-level context | `CLAUDE.md` |
| 5 Permissions and sandbox | Real-world permission/sandbox/Hooks examples | `.claude/settings.json` |
| 6 Think-act check | Agent Loop main loop | `src/text_adventure_rpg/__main__.py` |
| 7 Complex problem decomposition | Task decomposition | `src/text_adventure_rpg/engine.py` |
| 8 Multi-file modification | Multi-file collaboration | `src/text_adventure_rpg/{scenes,items,npcs}.py` |
| 9 AI error correction | Error recovery | `src/text_adventure_rpg/engine.py` |
| 10 Cross-session recovery | Persistence | `src/text_adventure_rpg/persistence.py` |

## Quick Links

- [CLAUDE.md](CLAUDE.md) — development conventions and coding standards
- [功能规格.md](docs/功能规格.md) — feature names, descriptions, and acceptance criteria
