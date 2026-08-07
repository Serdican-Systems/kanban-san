<div align="center">

# ⚔ Kanban-San

**A kanban board with a pixel samurai living in the corner.**

Drag cards. Delete one and she slices it in half.
No account, no server, no subscription. Your data never leaves your machine.

<!-- TODO: replace with a GIF of the sword-slash delete. This is the single most important asset in this README. -->

[**Live demo**](https://serdican-systems.github.io/kanban-san/) · [Improvements backlog](docs/IMPROVEMENTS.md) · [Mascot spec](docs/MASCOT-SPEC.md)

</div>

---

## What it is

A single-file kanban board built around one idea: **the boring parts of task management should feel good.** Kanban-San is the assistant who lives on your board — she idles, blinks, cheers when you ship something, dozes when the board goes quiet, and draws a katana when you delete a card.

Everything runs in the browser. Open `index.html` and it works.

## Features

- **Drag and drop** — cards between columns, columns between columns
- **Inline editing** — click any title or note to edit in place
- **Custom lanes** — add, rename, recolor, collapse, delete
- **Sword-cut delete** — the card splits, falls, and sparks
- **Kanban-San** — idle bob, blink, cheer, sleep, and a bank of quips
- **Sound** — synthesized SFX, one-tap mute
- **Responsive** — multi-column on desktop, swipeable tabs on mobile
- **Local persistence** — saved to `localStorage`, no network calls for your data

## Running it

```bash
git clone https://github.com/Serdican-Systems/kanban-san.git
cd kanban-san
open index.html          # macOS
start index.html         # Windows
```

That's it. No build step, no dependencies, no install.

## Status

Early. It works and it's fun, but it is not yet somewhere to keep work you can't afford to lose — data lives in `localStorage`, and deleting a card is currently permanent.

Both of those are the top of [the backlog](docs/IMPROVEMENTS.md), along with the plan to move storage to plain Markdown files on disk.

## Roadmap

The full prioritized backlog is in **[docs/IMPROVEMENTS.md](docs/IMPROVEMENTS.md)**. The short version:

| | |
|---|---|
| **Now** | File-backed storage · undo · export/import |
| **Next** | Richer cards (labels, dates, checklists) · search · list & calendar views |
| **Later** | Desktop build (Tauri) · folder sync for multi-device · MCP server so local AI agents can drive the board |
| **Always** | Kanban-San herself — see [docs/MASCOT-SPEC.md](docs/MASCOT-SPEC.md) |

## Privacy

Kanban-San does not phone home, collect telemetry, or upload anything. There is no account system and no server. See [PRIVACY.md](PRIVACY.md).

## Contributing

Issues and PRs welcome. If you're proposing a feature, it helps to say which tier of [IMPROVEMENTS.md](docs/IMPROVEMENTS.md) it belongs to and why.

Pixel artists especially welcome — [MASCOT-SPEC.md](docs/MASCOT-SPEC.md) is a complete brief.

## License

MIT — see [LICENSE](LICENSE).
