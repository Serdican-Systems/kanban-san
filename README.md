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
- **Keyboard control** — `Tab` to a card, then `Enter` to edit, `Space` for notes, `E` to edit them, `Delete` to slice
- **Custom lanes** — add, rename, recolor, resize, collapse, delete
- **Sword-cut delete, now undoable** — the card splits and falls, and a 6-second `UNDO` catches it. The last 50 deletions wait in the trash.
- **Export and import** — JSON round-trips the whole board; Markdown is for reading and for `git diff`. Import tells you what it is about to do and refuses to lose cards.
- **Kanban-San** — idle bob, blink, cheer, sleep when the board goes quiet, and a sweatdrop when a lane piles up
- **Sound** — synthesized SFX, one-tap mute
- **Responsive** — multi-column on desktop, swipeable tabs on mobile
- **Local persistence** — no network calls for your data, ever

## Running it

```bash
git clone https://github.com/Serdican-Systems/kanban-san.git
cd kanban-san
open index.html          # macOS
start index.html         # Windows
```

That's it. No build step, no dependencies, no install.

## Status

Early, but no longer fragile. Deleting a card is undoable, the board exports and imports without losing anything, and every write is debounced, versioned, staged before it overwrites, and gated behind a completed first read — so the app can't replace a real board with placeholder data, and an unreadable board is reported rather than painted over.

The one caveat left: data still lives in `localStorage`, so it is per-browser and a cleared cache takes it with it. **Export a JSON copy of anything you care about.** Moving storage to plain Markdown files on disk is [0.1 in the backlog](docs/IMPROVEMENTS.md), and it is waiting on the desktop-shell decision — a browser page cannot write to a folder on its own.

## Roadmap

The full prioritized backlog is in **[docs/IMPROVEMENTS.md](docs/IMPROVEMENTS.md)**. The short version:

| | |
|---|---|
| **Now** | ~~Undo · export/import~~ ✅ · file-backed storage (blocked on the desktop shell) |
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
