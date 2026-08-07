# Kanban-San — Improvement Backlog

A gap analysis against **Kanban Pro** (goodguyapps.com, r/vibecoding, ~5k downloads / ~200 DAU) and a prioritized list of what to build.

---

## The strategic read

Kanban Pro did not win on delight. It has no character, no animation, no personality — its board is a competent, conventional board. It won on **substrate and trust**:

- Data lives as **Markdown + YAML files on your disk**, not in a database or a browser cache.
- **No accounts, no server, no telemetry** — and it publishes a privacy policy, a security policy, and a GitHub release repo to prove it.
- **Folder sync** (Drive / iCloud / Dropbox) delivers multi-device and small-team collaboration with zero backend.
- It ships as a **real desktop app**, not a webpage.

Kanban-San currently has none of that, and has one thing Kanban Pro cannot buy: a character. The correct strategy is to **copy the substrate, not the feature list** — then spend the remaining budget on the mascot, which is the actual moat.

A concrete signal from that post worth acting on: users spontaneously adopted the board as a **long-run memory layer for local AI agents**. That is an unclaimed position, and it is a much better fit for a board with a narrating assistant than for a plain one.

---

## Tier 0 — Data trust (blocking)

Nothing else matters if people don't believe their work is safe. These are the changes that decide whether Kanban-San is a toy or a tool.

| # | Item | Why |
|---|---|---|
| 0.1 | **Replace localStorage with file-backed storage** | One Markdown file per card with YAML frontmatter, plus a `board.yaml` for columns. Human-readable, git-diffable, syncable through any cloud folder. This single change unlocks Tier 3 entirely and is the highest-leverage item on this list. |
| 0.2 | **Undo on delete** | The sword-slash is the best thing in the app and it is currently welded to irreversible data loss with no confirm. Add a 6-second `UNDO` toast and a hidden Trash lane holding the last 50 deletions. |
| 0.3 | **Export / import (JSON + Markdown)** | Cheap, table-stakes, and buys trust immediately. Ship before asking anyone to store real work here. |
| 0.4 | **Write integrity** | Debounced writes, write-to-temp-then-rename, `schemaVersion` on every file, and a migration path. The `_v1` key suffixes are the right instinct — follow through. |
| 0.5 | **Backup-on-reset** | `RESET` currently wipes everything behind a native `confirm()`. Auto-download a JSON snapshot first. |

## Tier 1 — Card model depth

Kanban-San cards have two fields: title and notes. Kanban Pro cards carry roughly ten. This is the most visible quality gap in a side-by-side screenshot.

- **1.1 Type badge** — TASK / FEATURE / BUG / CHORE, each with a 8×8 pixel icon.
- **1.2 Labels** — colored chips, reusing the existing 10-color `PALETTE`.
- **1.3 Dates** — due date and start date; overdue is a state the mascot can react to.
- **1.4 Priority, exposed** — `priority` already exists in the data model as sort order only. Surface it as P0–P3 with visual weight on the card's left border.
- **1.5 Estimate / story points** — small monospace chip.
- **1.6 Assignees** — as **pixel-art avatars**, not photo uploads. Reuses the mascot pipeline and is instantly differentiating.
- **1.7 Checklists / subtasks** — with a progress bar. Highest-value single card feature for real usage.
- **1.8 Cover images** — the reason Kanban Pro's Done column looks good in screenshots is that half its cards have art on them.
- **1.9 Rich text notes** — currently plain `textContent`. Minimum: markdown rendering. Better: a small editor (Tiptap is what they used).
- **1.10 Card detail panel** — the current inline-only editing can't hold ten fields. Needs a slide-over or modal.

## Tier 2 — Navigation and scale

The board breaks past roughly 50 cards. Kanban Pro ships six view modes; Kanban-San ships one.

- **2.1 Global search (⌘K)** — fuzzy, across title/notes/labels. MiniSearch or FlexSearch, ~10KB.
- **2.2 Filter bar** — by label, type, assignee, due window.
- **2.3 List view** — dense, sortable, keyboard-navigable.
- **2.4 Calendar view** — month grid with cards on their due dates.
- **2.5 Notes view** — free-form notes that live alongside the board, not as cards.
- **2.6 Backlog drawer** — collapsible side panel, so the backlog stops competing with active lanes for horizontal space.
- **2.7 WIP limits** — per-column caps. Required before the planned "WIP overload → sweatdrop" reaction can exist at all.
- **2.8 Multiple boards / workspaces.**
- **2.9 Keyboard-first control** — `N` new card, `/` search, arrows to move, `⌘Z` undo, `⌘K` command palette. A pixel-game aesthetic with full keyboard control is a strong, coherent identity.
- **2.10 Zoom control** — Kanban Pro has one at 110%; density preference matters on a board.

## Tier 3 — Shell and distribution

This is the part that produced 5,000 downloads, and it is almost entirely non-feature work.

- **3.1 Ship a desktop app.** Recommend **Tauri over Electron**: a 3–8MB binary versus 80–120MB, and Kanban-San is a single HTML file with no Node dependency, so Electron's main-process advantages are unused. A downloadable binary reads as "real product" in a way a webpage does not.
- **3.2 Folder sync as the multi-device story.** No accounts, no server, no hosting cost, no liability. Kanban Pro proved this works. It also **deletes most of the "Later: accounts + cloud sync" epic** from the current roadmap — reorder around it.
- **3.3 Public GitHub repo with tagged releases.** Binaries attached to releases, not a link to a personal site.
- **3.4 Trust artifacts.** `README` with a GIF above the fold, `LICENSE`, `SECURITY.md`, `PRIVACY.md`. Roughly half the competitor's post was trust artifacts — that is why a privacy-skeptical audience downloaded an unsigned binary from a stranger.
- **3.5 Landing page** where the hero GIF is the **sword-slash delete**. It is the most screenshot-able three seconds in this entire product category.
- **3.6 Code signing / notarization** eventually; until then, document the "unidentified developer" bypass in the README.
- **3.7 Live web demo** (GitHub Pages) so people can try it before downloading anything.

## Tier 4 — Where Kanban-San actually wins

Everything in Tiers 1–3 is commodity work that closes a gap. This tier is the reason anyone picks this over Kanban Pro. Budget accordingly.

- **4.1 Treat the character as the product, not the decoration.** The sprite work is a feature investment. See `MASCOT-SPEC.md`.
- **4.2 Mascot as the face of a local agent.** Kanban Pro stumbled into being an agent memory layer. Build for it deliberately: a documented on-disk schema plus a small **MCP server** so Claude Code and other local agents can read and write the board. Then the mascot narrates what the agent did while you were away. Nobody else has an anime assistant that reports on your agent's work — and it is only possible *because* of Tier 0.1.
- **4.3 A real reaction system** with genuine triggers: overdue card, WIP limit breached, column cleared, first card of the day, card stale >14 days, streak maintained, streak broken.
- **4.4 Character customization** — outfits, hair palettes, rename. This is the retention loop and also the natural monetization surface: **free app, paid cosmetic packs**. Never paywall function. That positioning survives contact with the "no paywalls, no subscriptions" audience that upvoted the competitor.
- **4.5 Sound design pass.** Current SFX are raw `OscillatorNode` beeps. A handful of real samples (slash, ship, blip, jingle) would raise perceived quality more than any single feature on this page.
- **4.6 Voice/quip bank with context.** The current five poke lines cycle randomly. Tie lines to state — time of day, board health, what you just did.

## Tier 5 — Cheap fixes in the current code

Small, same-day, worth doing before any refactor.

- **5.1** `moodCheck()` only fires when `cards.length === 0`, so the sleep state is effectively dead. Wire it to real board states.
- **5.2** `toggleCard()` sets `notesEl.style.display` inline *and* toggles the `.open` class, which CSS also keys on. Two sources of truth — will desync. Drop the inline style.
- **5.3** No focus states and no keyboard path to edit a card; `contenteditable`-on-click is the only editing affordance. Fails basic accessibility.
- **5.4** `.col-body { max-height: calc(100vh - 235px) }` assumes a single-line summary bar. It wraps on narrow desktop widths and clips the last card.
- **5.5** The mascot is inline SVG re-queried by element ID (`eyeL`, `m-mouth`, …) and mutated via `innerHTML`. It cannot scale past a handful of poses — replaced by the sprite-sheet approach in `MASCOT-SPEC.md`.
- **5.6** `esc()` is applied on render but `contenteditable` writes back raw `textContent`, so a card title containing `<` round-trips inconsistently between edit and re-render. Normalize on write, not on read.
- **5.7** Column `width` is stored per column but there is no resize handle in the UI — dead field, or a missing feature.
- **5.8** Fonts load from Google Fonts over the network; a local-first offline app should bundle them.

---

## Suggested sequence

1. **Weeks 1–2** — Tier 0 entirely, plus 5.1–5.6. Ship a version people can trust with real work.
2. **Weeks 3–4** — 1.1, 1.2, 1.3, 1.7, 1.10, 2.1. The card model and search, which together remove the "toy" impression.
3. **Weeks 5–6** — Tier 3. Tauri build, GitHub releases, trust artifacts, landing page, live demo.
4. **Ongoing in parallel** — Tier 4, starting with the mascot sprite production, because it has the longest lead time and it is the differentiator.

The temptation will be to chase Tier 1 and 2 to feature-parity. Resist it. Parity on a commodity board is not a reason to switch; a board with a character that reacts to your work is.

---

## Open question on monetization

The competitor's post is explicitly "100% free — no paywalls, no signups, no subscriptions," yet the product is named *Kanban Pro* and distributed from a commercial site. Worth verifying what the actual revenue model is before assuming the space is unmonetized — donations, a paid tier, a business license, and a loss-leader for other apps all look identical from a Reddit post.
