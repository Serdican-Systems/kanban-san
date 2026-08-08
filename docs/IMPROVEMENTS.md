# Kanban-San — Improvement Backlog

A prioritized list of what to build, drawn from two sources:

- **Kanban Pro** (goodguyapps.com, r/vibecoding, ~5k downloads / ~200 DAU) — a competitor gap analysis.
- **The sync-backed collaborative board** (`kanban-feature-spec.md`) — a sibling implementation with a remote document store, an owner/collaborator model, and several hard-won lessons about data loss. Its §1–4, §11 and §12 are already implemented in Kanban-San; what is folded in below is everything that isn't.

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

| # | Item | Status | Why |
|---|---|---|---|
| 0.1 | **Replace localStorage with file-backed storage** | **blocked** | One Markdown file per card with YAML frontmatter, plus a `board.yaml` for columns. Human-readable, git-diffable, syncable through any cloud folder. This single change unlocks Tier 3 entirely and is the highest-leverage item on this list. **Blocked on the 3.1/3.2 decision** — a browser cannot write to a folder without either Tauri or the File System Access API. The `store` adapter in `index.html` is the seam it drops into; everything above it speaks in whole documents. |
| 0.2 | **Undo on delete** | **done** | The sword-slash is the best thing in the app and it is currently welded to irreversible data loss with no confirm. Add a 6-second `UNDO` toast and a hidden Trash lane holding the last 50 deletions. |
| 0.3 | **Export / import (JSON + Markdown)** | **done** | Cheap, table-stakes, and buys trust immediately. Ship before asking anyone to store real work here. Details in 0.6. |
| 0.4 | **Write integrity** | **done** | Debounced writes (~500ms, so a drag doesn't fire a write per frame), write-to-temp-then-rename, `schemaVersion` on every file, and a migration path. The `_v1` key suffixes are the right instinct — follow through. |
| 0.5 | **Backup-on-reset** | **done** | `RESET` currently wipes everything behind a native `confirm()`. Auto-download a JSON snapshot first. |
| 0.6 | **Import that refuses to lose cards** | **done** | Export to JSON *and* to clipboard, with a card count so you know it worked. Import must report what it is about to do, **warn about cards whose column is missing from the payload** (they would land invisible), require confirmation, and accept both the export envelope and a bare `{columns, cards}`. Without export, the only copy of a board is a cache the next save overwrites — meaning opening the board destroys your last backup. |
| 0.7 | **The three write guards** | **done** | See below. Non-negotiable, and much harder to retrofit than to build in. |

**On 0.4's atomicity, honestly:** localStorage has no rename, so `store.write()` stages the document to a scratch key before overwriting the live one. That is not atomic — nothing in localStorage is — but an oversized write throws on the staging key while the live document is still intact, which is the failure that actually happens. Real atomicity arrives with 0.1.

### 0.7 — the three write guards *(implemented)*

These apply to **any** persistence layer that replaces a whole document: a remote doc store, and equally the file-backed storage in 0.1, where a Chokidar-style watcher plus a whole-file rewrite has the identical failure mode. The failure is silent, instant, and unrecoverable without 0.6.

1. **Never write before the first read completes.** If the app writes while it still believes the board is empty, it replaces the real board with placeholder data. One boolean (`firstSnapshot`) gating every write is the entire fix.
2. **Never render seed data into an empty cache.** On a device that has never opened the board the cache is empty by definition. Painting defaults there makes seed content look like the board. Show a loading state; seed only when the stored board is *confirmed absent*.
3. **Gate batch mutations on the same flag.** Anything that bulk-adds or bulk-edits must wait too, or it merges into placeholder data and reports success for changes that are about to be discarded.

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
- **1.11 Provenance fields on every card** *(done)* — `addedBy`, `movedBy: {by, from, to, at}`, `updatedAt`, `updatedBy`. Store `movedBy` as column **labels, not ids**, so the record stays readable after a column is renamed or deleted. Cheap to add now, impossible to backfill later, and it is the prerequisite for both 4.7 and Tier 6. Stored and exported; nothing renders them yet beyond a hover tooltip, which is the point — they cannot be backfilled, so they go in before anything reads them.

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
- **2.11 Touch drag on mobile.** The board uses HTML5 drag events, which are fine on desktop and effectively non-functional on touch — so on phones the board is currently read-only. Move to Pointer Events with capture. Caveat: transforming the dragged element moves it out from under the pointer, which restarts the gesture; offset a proxy instead of transforming the original.
- **2.12 Column resize handles.** *(done — see 5.7)* `width` is already stored per column with no way to change it. A wide "In Progress" beside a narrow "Done" is worth having.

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
- **4.7 Change awareness — "what happened while I was away."** Every mutation stamps `updatedAt` / `updatedBy` (1.11). Cards changed since you last looked get a dot; the header shows `N new since your last visit — mark seen`. Four rules that make it work rather than annoy:
  - **Last-seen is per person *and* per device**, stored locally. "Since *I* last looked" is not a property of the shared board.
  - **Cleared on demand, never on sight.** Opening the board and getting pulled away must not silently consume the list.
  - **A change you made yourself is never new to you.**
  - The dot is a **separate visual axis** from labels and provenance marks, which already mean *who* and *what*.

  This is worth building even single-player, and it becomes essential the moment 4.2 lands: when a local agent has been editing the board overnight, "Kanban-San: three cards moved while you were asleep" is the entire product experience. It is the natural thing for her to narrate.
- **4.8 Batch proposals — one action, a curated set of cards.** The mechanism behind templates, recurring checklists, issue-tracker import, and agent writes. Four properties it must have:
  - **Idempotent by id** — running it twice adds nothing.
  - **Each addition names its target column**, falling back to a catch-all column if that column was renamed or deleted, so nothing lands invisibly.
  - **Additions arrive badged and stay badged wherever they're dragged**, so a proposal filed into a real column is still visibly unreviewed.
  - **Bulk retags match by title, not id** (ids are generated and unknowable from outside) and land as *suggestions*, never silent rewrites.

  This is the correct write path for 4.2. An agent should propose a batch, not mutate the board directly — and Kanban-San presenting a batch for approval is a far better interaction than discovering it after the fact.

## Tier 5 — Cheap fixes in the current code

Small, same-day, worth doing before any refactor.

- **5.1** *(done)* `moodCheck()` only fires when `cards.length === 0`, so the sleep state is effectively dead. Wire it to real board states. — Now maps board state to a *base* mood (empty or 20 min idle → sleep; any column at 10+ cards → a new `worry` pose with a sweatdrop), and transient emotes fall back to that base rather than to a hardcoded idle.
- **5.2** *(done)* `toggleCard()` sets `notesEl.style.display` inline *and* toggles the `.open` class, which CSS also keys on. Two sources of truth — will desync. Drop the inline style.
- **5.3** *(done)* No focus states and no keyboard path to edit a card; `contenteditable`-on-click is the only editing affordance. Fails basic accessibility. — A card is now one tab stop that owns its controls: `Enter`/`F2` edits the title, `Space` toggles notes, `E` edits them, `Delete` slices, `Escape` abandons an edit and hands focus back. Making each card a composite widget rather than four nested tab stops took the board from 137 tab stops to 56.
- **5.4** *(done, with 5.9)* `.col-body { max-height: calc(100vh - 235px) }` assumes a single-line summary bar. It wraps on narrow desktop widths and clips the last card.
- **5.5** The mascot is inline SVG re-queried by element ID (`eyeL`, `m-mouth`, …) and mutated via `innerHTML`. It cannot scale past a handful of poses — replaced by the sprite-sheet approach in `MASCOT-SPEC.md`. **Not done — waiting on sprite art.** The `worry` pose added in 5.1 makes the ceiling more obvious, not less.
- **5.6** *(done)* `esc()` is applied on render but `contenteditable` writes back raw `textContent`, so a card title containing `<` round-trips inconsistently between edit and re-render. Normalize on write, not on read. — Cards are now built with `textContent` rather than `esc()` + `innerHTML`, so there is no escape/unescape pair to disagree. Every edit normalizes, writes, and then re-reads the stored value straight back into the DOM, and paste is forced to plain text.
- **5.7** *(done)* Column `width` is stored per column but there is no resize handle in the UI — dead field, or a missing feature. — It was a missing feature. Drag or `←`/`→` (hold Shift for coarse steps), clamped 180–680px. Also the clearest demonstration of why 0.4's debounce matters: the drag repaints every frame and writes once.
- **5.8** Fonts load from Google Fonts over the network; a local-first offline app should bundle them. **Not done** — needs the WOFF2 files committed to `assets/`, which is a binary-asset decision rather than a code change. Worth pairing with 3.1.
- **5.9** *(done)* **Sticky bars are pinned at hardcoded offsets** — `.summary { top: 63px }` and `.tab-bar { top: 99px }` assume one exact header height. The header is content-driven: add two buttons, it wraps, and the bars stick *underneath* it and overlap. Wrap the entire chrome in **one** sticky container instead — correct at any height, permanently. Same root cause as 5.4, and fixing both together is the right move. — Done, and one step further: the body is a full-height flex column, chrome on top and board taking the remainder. No sticky offsets, no measured height, no `ResizeObserver` to be throttled. Verified by adding six extra header buttons at 375px wide: the chrome grew from 172px to 215px, the board shrank to match, overlap stayed at zero and the last card stayed reachable.
- **5.10** *(done)* Any control strip that would wrap should **scroll horizontally instead** (`flex-wrap: nowrap; overflow-x: auto`, children `flex-shrink: 0`), and the page body should never scroll sideways — only the board should. — The header buttons and the summary bar both scroll; the page scrolls in neither axis.
- **5.11** *(done)* Don't nest interactive elements. `.col-hdr-title` carries an `onclick` and contains a double-click-editable `.col-name`; the two gestures compete and the markup is invalid. Make overlapping controls absolutely-positioned siblings rather than children. — `.col-hdr-title` is gone; the drag grip, name, count, collapse button and delete button are five siblings. Collapse moved onto the arrow, which is now a real `<button>`.

---

## Tier 6 — Collaboration (conditional)

**Only build this if the answer to Tier 3.2 is "accounts" rather than "folder sync."** Folder sync gives multi-device for free with no backend, no liability, and no login; it does not give real-time multi-user. Decide that first — Tier 6 is a different product, not an increment.

If you do go multi-user:

### 6.1 Access control

- **The board renders nothing before authentication.** Not "renders behind an overlay" — an overlay is not access control while the markup is still in the DOM. The local cache holds a full copy of the board, so painting before auth hands it to anyone who opens that browser.
- **Allowlist** of permitted accounts. Keep the authoritative list server-side; a client-side list only decides what the app bothers to draw.
- **Sign-out tears down** — detach the subscription *and* remove the board from the DOM.
- **Permission errors return to the gate** with an explanation, instead of leaving a stale board on screen that silently fails every write.

### 6.2 Owner / collaborator split

| Action | Collaborator | Rendered as |
|---|---|---|
| Add a card | immediate | `✦ Added by <name>` |
| Add a column | immediate | — |
| Move a card | immediate | `→ <name> moved this` (hover shows from → to) |
| Edit someone else's card | **becomes a suggestion** | `✎ Edit suggested by <name>` |
| Delete someone else's card | **becomes a suggestion** | `🗑 Delete suggested` — title struck through, card stays |
| Edit or delete their own card | immediate | — |

Backed by `pendingEdit: {title, notes, by, at}` and `pendingDelete: {by, at}` on the card. The owner sees ✓ / ✕ on every suggestion; collaborators don't see those controls at all. A suggested edit renders the proposed wording directly beneath the current one so the two are comparable without clicking.

**Marks are additive.** A card can be added-by *and* moved-by *and* carry a pending edit simultaneously. Render them as a list, not a single badge slot.

**Moves are deliberately not gated.** Reordering is the point of a board, and "they think this should be next" is a signal worth having rather than a change worth blocking. Recording it is enough.

**Honest limitation:** with the whole board as one document, this split is enforced in the client only — server rules cannot practically prove a write merely *added* without diffing an array. Fine for a trusted team; it is not a permission system. To make it enforceable, put suggestions in a **separate document** the collaborator can write and the owner merges — then per-document rules do the job. Note that 0.1's one-file-per-card layout makes this substantially easier than a single-document board would.

### 6.3 The mascot angle

If collaboration ships, suggestions are the best possible mascot hook: Kanban-San holding a scroll, waiting for you to approve or reject. It turns a review queue into a character interaction. Same mechanism as 4.8 — an agent proposal and a teammate proposal should flow through one system.

---

## Suggested sequence

> **Where this stands:** step 1 is complete except for 0.1, 5.5 and 5.8, each of which is blocked on a decision or an asset rather than on effort — see their rows above. 2.12 came along for free with 5.7. Step 2 is next.

1. ~~**Weeks 1–2**~~ **— done, less 0.1 / 5.5 / 5.8.** Tier 0 entirely (including the 0.7 guards and 0.6 orphan-safe import), plus 5.1–5.6 and 5.9–5.11. Ship a version people can trust with real work. Add 1.11's provenance fields in this pass even though nothing reads them yet — they cannot be backfilled.
2. **Weeks 3–4** — 1.1, 1.2, 1.3, 1.7, 1.10, 2.1, 2.11. The card model, search, and a board that works on a phone; together these remove the "toy" impression.
3. **Weeks 5–6** — Tier 3. Tauri build, GitHub releases, trust artifacts, landing page, live demo. **Decide folder-sync vs accounts here** — it determines whether Tier 6 exists at all.
4. **Ongoing in parallel** — Tier 4, starting with the mascot sprite production, because it has the longest lead time and it is the differentiator. 4.7 and 4.8 are cheap once 1.11 exists and they are what make 4.2 feel like a product rather than a integration.

The temptation will be to chase Tier 1 and 2 to feature-parity. Resist it. Parity on a commodity board is not a reason to switch; a board with a character that reacts to your work is.

---

## Open question on monetization

The competitor's post is explicitly "100% free — no paywalls, no signups, no subscriptions," yet the product is named *Kanban Pro* and distributed from a commercial site. Worth verifying what the actual revenue model is before assuming the space is unmonetized — donations, a paid tier, a business license, and a loss-leader for other apps all look identical from a Reddit post.
