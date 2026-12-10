# Frank — Claude Code Context

## What This Is
A local-first collaboration layer. Point it at any URL — localhost, staging, production — or drop a PDF, image, or canvas, and Frank wraps it with commenting, async review, live multiplayer canvas collaboration, feedback curation, AI routing, and a complete data trail of how the thing was built.

PolyForm Shield 1.0.0 license (source-available; prohibits competing products — see `LICENSE` + `THIRD-PARTY-LICENSES.md`). Mac-first. Browser-based (no native app).

Per-version shipping log lives in `PROGRESS.md` and `git log` — not here.

## Scope

**Live share is canvas-only as a user-facing feature.** Image, PDF, and URL projects share the transport infrastructure but surface as static share + commenting.

**URL share auto-deploys to the user's own Vercel.** Frank points at a local project directory, builds a preview with safe-dummy env, injects a same-origin comment overlay, and the reviewer interacts with the running app. Snapshot-only async share was too lossy for interactive apps (hovers, modals, client state don't survive a static dump). Design: [`docs/url-share-auto-deploy-design.md`](docs/url-share-auto-deploy-design.md). Guard patterns: [`docs/share-guards.md`](docs/share-guards.md).

**Phase 4b (PDF.js rendering migration) was dropped** — its only justification was PDF live sync, which isn't a feature.

Direction doc: [`docs/frank-v3-direction.md`](docs/frank-v3-direction.md).

---

## Architecture — Non-Negotiable Decisions

### Browser-Based, Daemon-Driven
- Node.js daemon at `localhost:42068` (HTTP) + `:42069` (WebSocket) serves the UI, handles file I/O, proxies content. **No Tauri, no native app.**
- **Daemon is sole file writer.** UI never touches the filesystem; all I/O goes through WebSocket.
- Projects in `~/.frank/projects/{id}/` — JSON files + `source/` (uploads) + `assets/` (canvas image drops + comment attachments, content-addressed by sha256).

### Content Wrapping
- Frank loads any URL in a controlled iframe with a transparent commenting overlay on top.
- For sites that block embedding (X-Frame-Options, CSP) the daemon proxies the content, stripping only iframe-restrictive headers.
- The iframe content is the real running page — Frank never modifies or re-renders it.

### Self-Hosted Cloud
- Sharing talks to a backend **the user hosts**. There is no Anthropic-run cloud.
- Contract documented in [`CLOUD_API.md`](CLOUD_API.md) (read it before porting the backend to another host): `/api/health`, `GET+POST+DELETE /api/share`, `POST /api/comment`, `POST /api/share/:id/state`, `GET /api/share/:id/stream`, `GET /api/share/:id/author-stream`, `POST /api/share/:id/ping`.
- `frank-cloud/` is the **reference implementation** — Vercel functions + Vercel Blob (durable share payloads) + Upstash Redis (live presence, pubsub, rolling 60s diff buffer). Deploy guide: [`frank-cloud/DEPLOYMENT.md`](frank-cloud/DEPLOYMENT.md).
- Required env: `FRANK_API_KEY`, `KV_REST_API_URL` + `KV_REST_API_TOKEN` (Vercel Marketplace) OR `UPSTASH_REDIS_REST_URL` + `UPSTASH_REDIS_REST_TOKEN` (direct Upstash; `lib/redis.ts` reads either), `BLOB_READ_WRITE_TOKEN`.
- Runtime split: `api/health.ts` and `api/tick.ts` run on Vercel **edge** (Fetch-API, no Blob deps). All blob-touching handlers run on **nodejs** with classic `(req, res)` signatures — edge rejects `@vercel/blob` at build time.
- Configure via Settings modal (cog in home header) or `frank connect <url> --key <key>` (writes `~/.frank/config.json`, mode 0600). `cloudConfiguredAt` ISO timestamp drives the Settings "Already configured on <date>" hint.
- **Cloud is optional** — everything except sharing works offline. Until configured, Share warns.
- Canvas share payload is self-contained: canvas state + every referenced asset as inline data URLs. Cloud viewer renders with Konva from CDN alone.
- Live share opens a long-lived SSE connection to `/api/share/:id/author-stream` per active live share, POSTs state with monotonic revisions to `/api/share/:id/state`. Viewers open `/api/share/:id/stream` and get either a full state (cold open or 30s stale) or diff replay from the 60s buffer. All three per-project-type controllers (canvas/image/pdf) share the transport; only canvas surfaces it as a user-facing feature.

### v0 Platform API integration (Send-to-v0)
- Account-level token in `~/.frank/config.json` under `v0.apiKey` + `v0ConfiguredAt` ISO timestamp (mode 0600). Per-project chat targets in `ProjectV2.v0Chats: V0ChatTarget[]` — `{ chatId, label, lastUsedAt, addedAt }`. `addedAt` is minted by the daemon, never trusted from the caller.
- Save validates with `/v1/user` (free, no credits) before storing — bad keys never persist. Test button removed because Save is now the validation moment.
- `parseChatUrl` strips v0's `<title-slug>-<id>` URL prefix because the API at `/v1/chats/{chatId}` accepts only the bare ID. Pasting `https://v0.app/chat/hello-v5OwxWmtD8F` → stored chatId is `v5OwxWmtD8F`.
- `sendMessage` uses `responseMode: 'async'` so the WS request returns sub-second; v0 generates the response asynchronously and the user follows `webUrl` to read it. Sync mode would block 30–60s and exceed the WS timeout.
- Curation panel renders three button states: no-token → deep-link fallback (opens `v0.dev/chat?q=...` in new tab); token + no chats → ellipsis paste button → inline form; token + chats → split button (`Send to v0 (N) → <label>` + `⌄` chevron picker). Picker supports switch / add / remove. Most-recently-used wins on subsequent sends. Switching projects switches chat lists automatically — no global state.
- Errors mapped through stable `V0ErrorCode` (`invalid_token`, `chat_not_found`, `rate_limit`, `network`, `unknown`); plus `'no_token'` emitted only by the daemon WS handler when no key is saved (never raised by the API client).

### URL Share Auto-Deploy
- URL shares are not static snapshots — Frank deploys a real preview to the user's own Vercel; reviewer interacts with the running app.
- Pipeline (`daemon/src/share/`): envelope check → preflight build + 30s smoke tail → encoder registry generates safe-dummy env → overlay injected into root layout on a COPY → Vercel Deployments API upload + poll → frank-cloud share record → revoke contract.
- **Allowlist bundler is P0** (`share/bundler.ts`). Hardcoded positive list: framework source dirs, `package.json`, one lockfile, `public/`, known configs, middleware/proxy/instrumentation, exactly `.env.share`. Everything else refused — including explicit user request to ship `.env.local`. No flag overrides this.
- **Refuse-to-guess.** If a detected SDK has no registry encoder and no `.env.share` coverage, Share is refused with an actionable message. No silent dummies. Overclaiming is a trust failure.
- **User's working tree is never modified.** Overlay injection happens on a COPY in `~/.frank/share-builds/<shareId>/`. Each Share click picks up a fresh copy.
- **Overlay is bundled into each deployment**, not loaded cross-origin. `frank-overlay.js` ships into `public/` (or `static/` for SvelteKit) — same-origin, attaches a shadow-DOM pill, connects to frank-cloud via SSE for comments. Frank-cloud offline → overlay still renders, shows "comments unavailable" banner.
- **Vercel token is account-scoped** (Vercel PATs aren't permission-scoped — disclosed in Settings UI and design doc §6.1). SSO+password auto-disabled on the per-share Vercel project.
- **Revoke is two-step.** Cloud flag flips synchronously (link 404s within ms), Vercel DELETE fires after with a retry queue (`share/revoke-queue.ts` + `share/revoke-worker.ts`, 1m/5m/30m/1h/6h/24h backoff, drained on daemon startup + re-armed on enqueue).
- For paste-ready encoder outputs per SDK, read the `project_frank_calibration_sweep` memory — don't reverse-engineer from tests.
- Static-HTML projects supported (no framework needed — denylist bundler, skip preflight, inject overlay at root).
- FastAPI/Jinja URL-share support is additive and strict. Supported v1 shape is LoCA-style: `requirements.txt` or `pyproject.toml`, `app/main.py`, Python source under `app/`, base template at `app/web/templates/partials/base.html`, and static assets under `app/web/static/`. Preflight creates an isolated temp venv, installs Python deps there, boots `uvicorn app.main:app`, and smoke-probes the copied share build before upload. Vercel upload appends a generated `vercel.json` that routes `/(.*)` to `app/main.py`.

### Plain JS Frontend
- **No build step.** `ui-v2/` is served as-is by the daemon's HTTP server.
- **No framework.** Plain DOM — innerHTML for static renders, event listeners for interaction. Plain CSS with custom properties — no Tailwind, no CSS-in-JS.
- **Konva** loaded via `<script>` tag in `index.html` (unpkg CDN), accessed as `window.Konva`. Powers the canvas view.
- **jsPDF + svg2pdf** and **pdfmake** load on demand (jsPDF/svg2pdf from CDN on first use; pdfmake is a daemon dep).

---

## Tech Stack

Beyond the daemon, UI, and cloud described above:

| Layer | Technology |
|---|---|
| Canvas | [Konva](https://konvajs.org/) 9 via `<script>` tag |
| AI | BYO — MCP server (stdio, `frank mcp`), v0 Platform API (opt-in token, posts into existing v0 chat), clipboard "Copy as prompt", JSON / MD / PDF export. **No in-app AI chat.** |
| Comment anchoring | CSS selector + DOM path + visual coords (URL/PDF/image); shape ID + last-known position (canvas) |
| Canvas export | Raster PNG (Konva) · Vector SVG (Konva→SVG translator) · Vector PDF (jsPDF + svg2pdf.js) |
| Report export | Markdown + PDF (pdfmake w/ Roboto) |
| Bundle export | Zip (JSZip) — JSON + reports + snapshots + source + assets |
| URL share auto-deploy | `daemon/src/share/` (see Architecture). `semver` for encoder version checks. |

---

## Where things live

`ui-v2/` is the browser UI, `daemon/src/` the daemon (`share/` is the URL share pipeline, `mcp/` the MCP server), `frank-cloud/` the reference cloud backend. File names are descriptive; read the files rather than relying on a listing here.

---

## Key Rules

- **URL-first or canvas-first.** Input is a URL, file (PDF/image), or blank canvas — not a JSON schema.
- **All data local by default.** Nothing leaves the machine unless the user hits Share or Send-to-v0. AI routing is clipboard + export + MCP + v0 (opt-in token). Frank still doesn't host an AI chat surface — v0 sends append into a chat the user owns and reads in v0 itself.
- **Triple-anchor comments** for DOM targets; **shape-anchor comments** for canvas (pin follows on drag; orphaned pins survive at last-known position).
- **Vector exports.** PDF and SVG go through Konva→SVG → svg2pdf for PDF. Raster only for PNG. *A PDF needs to be vector.*
- **Security first.** Sensitive content detection before sharing, input validation, upload allowlists + size caps, secret-aware config writes (0600 for API keys).
- **No silent failures.** Every user-facing error surfaces as a toast or inline error card with retry/action path.
- The daemon-as-sole-writer, no-build-step, self-hosted-cloud, and URL share rules (working tree untouched, allowlist bundler, refuse-to-guess) are under Architecture above.

---

## Coding Conventions

- Frontend: plain JS ES modules (no TypeScript), plain DOM (see Plain JS Frontend); functions return HTML strings for rendering. CSS custom properties for all design tokens.
- Daemon TypeScript: strict mode, atomic writes for all file operations.
- Keyboard actions get `:focus-visible` rings; non-trivial focusables get `role` / `tabindex` / `aria-label`.
- **One design system.** One button system (`.btn-primary` / `.btn-secondary` / `.btn-ghost` / `.btn-destructive` + `.btn-sm`); one input system (`.input` + `textarea.input`); checkboxes use `.ui-checkbox`. Radii via `var(--radius-round)` / `var(--radius-sm)` — no hardcoded `border-radius`.
- **Use `confirm.js`** (Frank-styled confirm dialog) instead of `window.confirm()`. Sharp corners, focus-trapped, Escape/overlay-click resolve false.

---

## Views

| View | What it shows |
|---|---|
| **Home** | Project list + URL/file entry. Tabs (Recent / Archived / Deleted). Search/sort/type-filter chips. Inline rename (F2), archive, soft-delete (30-day trash), restore, permanent delete. Cards surface red pulsing **LIVE · N** pill (active live sessions) + muted **Shared** chip (active share record). Keyboard: ↑/↓, Enter, Delete, F2. Header: Settings cog + Help. |
| **Viewer** | iframe (URL/proxy/PDF/image) + commenting overlay + curation sidebar. Commenting works as described under Commenting below; feedback-row click → pin pulses. X in feedback drawer top-right closes it + exits comment mode (toolbar comment button toggles too). Proxy failures → inline error card with Retry. |
| **Canvas** | Konva sketching (select, basic and flowchart shapes, arrow, elbow, pen, text, sticky). Pan (space+drag), zoom (wheel). Intent pill, shape-anchored comments, **Bookmark moment** (camera — captures state + thumbnail), Share, Download (bundle zip), Export (PNG/SVG/PDF/JSON), undo (button + Cmd+Z), timeline. Cmd+C/V/D for shapes; V/R/T/P/N/A/Esc tool shortcuts. Drag-and-drop images → content-addressed asset. State at `~/.frank/projects/{id}/canvas-state.json`. |
| **Timeline** | Chronological view of comments + bookmarks + curations + AI instructions. Canvas bookmarks show Canvas badge + thumbnail. Show folder + Export (JSON/MD/PDF). |

---

## Commenting — unified across canvas, viewer, and reviewer overlay

Every commenting surface uses the same UX: a reviewer on a Vercel-deployed share sees the same composer as the user inside Frank. **Changes to commenting UX must land in all three places.**

- **Shared composer** (`ui-v2/components/comment-composer.js`) — 260px floating `.canvas-comment-input` at the click point, `⋮⋮` drag-grip + textarea + Cancel/Post. Cmd/Ctrl+Enter submits; Escape cancels; drag clamps so 40px stays visible. Used by canvas (`canvas/comments.js`) and viewer (`overlay/overlay.js`). Reviewer overlay (`daemon/src/share/overlay-source.ts`) ships a visual twin in its shadow DOM since the shadow root can't reach Frank's stylesheet.
- **Cursor** — `COMMENT_CURSOR` from `ui-v2/canvas/cursors.js` is plain `'crosshair'`. Canvas stage container, viewer `.overlay.comment-mode`, and reviewer `.intercept` layer all use it.
- **Click-anywhere pinning** — every click drops a free pin (no element detection, no hover dashed outline, no selection rectangle). Canvas emits `{ type: 'pin', x, y }` in world coords (or `{ type: 'shape', shapeId, ... }` if the click hits an existing shape — shapes are first-class on canvas). Viewer + reviewer emit pins with x/y as viewport percentages.
- **Pin rendering** — canvas uses Konva circles on `uiLayer`; viewer uses absolutely-positioned HTML buttons; reviewer uses shadow-DOM buttons. All three share `PIN_PALETTE` (10 hues, cycled by index). Stale canvas pins (deleted shape) go dashed/grey.
- **Read popover** — `.canvas-comment-popover` on canvas + viewer; draggable, viewport-clamped. Edit dispatches `frank:edit-comment` → feedback panel scrolls + enters inline edit. Reviewer uses `.read-popover` in shadow DOM with Close only (reviewers don't edit/delete).
- **Feedback drawer** — `renderCuration` mounts in viewer sidebar + canvas curation host. Status toggles are two-way (clicking active status → `reset` → pending).
- **Data flow** — daemon broadcasts `project-loaded` after every curate/delete/remix; `app.js` calls `projectManager.setFromLoaded()` (re-renders feedback + pins). `syncCloudComments` pulls reviewer comments from both `project.activeShare.id` AND every record in `share-records.json` (URL auto-deploy shares write there) and runs once on `load-project` so the author sees fresh state without waiting for the 30s tick.

Surface-specific features (canvas undo/export/inspector/shapes; viewer URL proxy / multi-page) are intentional — different tools, not visual drift.

---

## AI routing (BYO tool — no in-app chat)

Frank does not bundle an in-app AI chat. That would lock users into one provider and force Frank to host a chat surface. Four handoff paths instead — three bring AI to the user's data, one delivers Frank's data into the user's existing AI chat:

- **MCP server** (`daemon/src/mcp/`) — AI connects directly to Frank. User adds a config snippet (Settings → MCP Setup) that spawns `frank mcp` as a subprocess; stdio↔WebSocket bridge (`bridge.ts`) forwards calls to the running daemon. **15 tools** — reads (list_projects, load_project, get_intent, get_comments, get_canvas_state, list_snapshots, get_timeline, export_bundle), canvas writes (add_shape, add_text, add_path, add_connector, insert_template, add_comment), create_share. Canvas writes broadcast `canvas-state-changed` so open browser tabs re-render live.
- **v0 Platform API** (`daemon/src/v0.ts` + `daemon/src/server.ts` v0 handlers + `ui-v2/components/curation.js` Send-to-v0) — opt-in. The key is never sent to the browser. User pastes a v0 chat URL once per Frank project; Send-to-v0 then POSTs an action-led, anchor-led prompt to `POST /v1/chats/{chatId}/messages`. Details (validation, async mode, chat picker, error codes) are under Architecture § v0 Platform API integration.
- **Clipboard** (`ai-routing.js`) — "Copy as prompt" puts a structured prompt on the clipboard (including project intent if set). Paste anywhere.
- **Export** (`daemon/src/export.ts` + `report.ts` + `bundle.ts`) — hand off the entire project at once.

`daemon/src/ai-chain.ts` logs every Copy-as-prompt action so exports include the decision trail.

**Intentionally not exposed as MCP tools:** revoke share, live-share start/resume/pause, delete project, curation actions, **Send-to-v0 (and chat list mutations)**. These are humans' calls — an AI shouldn't be deciding which v0 chat to post curated feedback into, or burning the user's v0 credits autonomously.

**MCP projectId discipline:** `activeProjectId` on the daemon tracks the browser's current view. MCP tools always pass an explicit `projectId` so an AI writing to project B never clobbers what the user is looking at in project A.

---

## Data shape

### `ProjectV2` lifecycle + metadata
- `archived?` / `trashed?` — ISO timestamps. Trashed projects auto-purge after 30 days at startup (`purgeExpiredTrash`).
- `intent?` — free-text project brief, ≤ 2000 chars (trimmed; empty deletes the field). Prepended to Copy-for-AI prompts; included in JSON/MD/PDF exports under "Project brief".

### Comment anchor coordinates
- Viewer anchors (`element`, `pin`) store visual coords as **percentages of the iframe viewport** (plus optional `pageNumber` for PDF); canvas anchors (`pin`, `shape`) use absolute world coords.
- `shape` anchors keep `shapeLastKnown: { x, y }`, updated on every `dragmove`, so deleted-shape pins survive at their final position.

### Curation `reset`
`reset` sets a comment back to pending; toggle-style status buttons use it.

### Snapshots vs. bookmarks
Canvas "Bookmark moment" is stored as a snapshot (`canvasState: true` on meta, `canvas-state.json` + optional 0.5× `thumbnail.png`). The UI says "bookmark" to keep capture-a-point-in-time distinct from the Download bundle; on disk it follows the v2 "snapshot" layout.

---

## Error surfaces

- `toast.js` — transient: info auto-dismisses 4s (green ✓), warn 6s, error persists. Actions supported (e.g. "Retry now").
- `error-card.js` — inline: replaces failed content (viewer proxy failure, future upload-heavy surfaces).

Wired: viewer proxy failure (error card), canvas save double-failure (toast + retry), canvas export failure, project-creation failure, WebSocket disconnect/reconnect, snapshot save, cloud settings test/save.

---

## Testing

```bash
cd daemon
npm test           # unit tests
npm run test:watch # watch mode

# Opt-in cloud integration harness — skipped on plain `npm test`.
FRANK_CLOUD_BASE_URL=http://localhost:3000 \
  FRANK_CLOUD_API_KEY=<key> \
  npm test -- cloud-integration
```

- Tests live alongside source: `daemon/src/*.test.ts`. Each mocks `./protocol.js` to redirect `PROJECTS_DIR` to a temp dir; `inject.test.ts` also mocks `os.homedir()` via `vi.hoisted()`. **Unit tests never touch real `~/.frank/`.**
- Integration harness setup: [`frank-cloud/INTEGRATION_TESTING.md`](frank-cloud/INTEGRATION_TESTING.md).
- For CLI + MCP changes: `node daemon/frank-audit.mjs` (end-to-end harness — spawns `frank mcp` over stdio, runs assertions across every subcommand and tool).

---

## Shipping a phase

A phase isn't complete when `daemon/npm test` passes. It's complete when the end-to-end flow works against a real deployment.

For any phase that touches the daemon ↔ cloud contract:
1. **Daemon unit tests pass** — `cd daemon && npm test`.
2. **Cloud integration harness passes** — see [`frank-cloud/INTEGRATION_TESTING.md`](frank-cloud/INTEGRATION_TESTING.md).
3. **Manual smoke of the user-visible flow in a browser.**

Steps 1+2 are table stakes; step 3 catches UI-layer bugs neither set of tests can see. Skipping any of the three invalidates the "phase complete" claim.

This rule exists because v3.0's smoke test surfaced five categorical cloud bugs that survived Phases 1–5 — only step 1 was being enforced. Stronger enforcement (preflight script, pre-merge hook, plan checkbox) is v3.x follow-up.

---

## After changing code

- **`ui-v2/`** — refresh the browser at `localhost:42068`. No build step.
- **`daemon/src/`** — `cd daemon && npm run build && npm test`, then restart the daemon (kill, then `frank start`). Node does not hot-reload — a running daemon executes what it loaded at startup, not the rebuilt `dist/`.
