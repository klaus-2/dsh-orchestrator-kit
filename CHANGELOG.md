# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!-- First-release link convention: no prior tag exists, so there is nothing to
     diff [0.1.0] against. [Unreleased] therefore compares HEAD, and [0.1.0]
     points at the v0.1.0 tree. After the next tagged release, switch to the
     standard compare form (compare/v0.1.0...v0.2.0). -->

## [Unreleased]

## [0.5.0] - 2026-11-30

### Added

- Per-role sampling temperature: role cards gain an optional `temperature` frontmatter key (a finite number from 0 to 2 inclusive) that the panel edits per role as a labelled number field on every card, in both densities, with a compact badge and a legend line in all three panel languages. The route save accepts `temperature` (`null` clears it, any other shape is refused with 400) and the value survives a route change and a route reset. At request time the plugin applies the card's temperature to that role's own subagent through the harness `agent/request` waterfall, reading the role binding from the agent's own events only, so a forked child never inherits its parent's binding; the hook is fail-open and never caches an unresolved binding. The roles summary, the audit trail and the routing profiles carry the value.
- Disabled-role gate reporting: the Orchestrator persona and the dev-flow skill now state that a card with `disabled: true` leaves the role catalog and the role tool refuses it, so a disabled role cannot be dispatched, and require the Lead to compare the roles actually dispatched against the dev-flow route (A/B/C/D) the task required — naming in the delivery report every required role that was missing, disabled or refused together with the gate it would have run, because a skipped gate is never reported as a passed gate.

### Fixed

- READMEs described the **Disabled** control wrongly: all three languages said it takes the role's route override off, but the field never touches the route — it removes the role from dispatch. The three rows now state that the role tool drops the card from the role catalog and refuses a direct call, and that the route is unchanged.

## [0.4.0] - 2026-11-23

### Added

- Duplicate-fallback guard: a fallback that repeats the primary provider/model is flagged on the card (both densities) and blocks Save; the route handler answers 409 when a route or fallback write would leave the pair identical, while disabled-only and effort-only saves stay accepted for existing cards
- No-fallback badge: routed, enabled roles without a fallback carry a "No fallback" badge, and the header summary adds the count of those roles when it is above zero
- Copy installed-card diagnostics: a button under the diagnostics list copies the report as Markdown ready for an issue (one line per problem, the redacted parse error of each invalid card); when the clipboard is unavailable the text appears in a read-only box
- Copy route between roles: a "Copy route from…" select on each card fills the draft with another role's provider, model, reasoning effort and fallback; nothing is written until Save, and the disabled flag is never copied
- Ready-made profiles: Economy, Balance and Rigorous review build a routing profile from a fast and a strong model picked from the live catalog (Balance sends deep-tier roles to the strong model, the other model becomes each role's fallback); Review shows a confirmation and Apply runs the existing profile-import loop, keeping each role's disabled flag and resetting effort to auto
- Subagent limits card: the panel reads the DeepSeek Harness `subagent` settings (max depth, parallel subagents) through the host `configForms` service; when either is below what the orchestrator needs (depth 8, 16 in parallel) it offers "Apply recommended limits" behind a confirmation, raising only the low fields in one mutation and never lowering a value, plus "Restore Harness defaults" when an override exists; the card is hidden on hosts without that section

### Changed

- `client.js` byte budget: the versioned ceiling rises from 147456 bytes (144 KiB) to 172032 bytes (168 KiB) for the panel features above, measured at 164110 bytes (7922 bytes of headroom)

## [0.3.0] - 2026-11-23

### Added

- Role description i18n: the 20 shipped role descriptions are translated into Português (BR) and 简体中文 in a new `roles` object in `locale/<lang>.json` (`locale/en.json` mirrors the card frontmatter byte-for-byte, suite-enforced). The roles route attaches `descriptionI18n` only while a card's description is identical to the shipped English text, so edited and custom cards always show their own words; the panel picks the text for the active language (override or Auto) with the raw description as fallback, and search matches both the translated and the raw text. Descriptions in the `[phase] Does: … / Skip: …` shape render structured: a phase badge in the phase colour, then green "What it does" and red "What it doesn't do" lines with localized labels; inline `` `code` `` and `**bold**` render, and dotted paths (`.devflow/plans/*.md`) and snake_case identifiers show as code. Any other description renders as plain text.
- Recommended model badge: each of the 20 shipped roles carries a recommended model profile — Fast & cheap (repo-scout, docs-scout, browser-qa, docs-sync), Balanced (implementer, test-writer, run-conductor, media-analyst, tech-writer and the test/error/perf/debt auditors) or Deep reasoning (planner, arch-advisor, scope-analyst, plan-auditor, debugger, diff-reviewer, security-auditor). The roles summary exposes it as `recommendedTier` (`fast` | `balanced` | `deep`, keyed by shipped role id; `null` for custom roles) and the card header shows it as a localized coloured badge next to the status. The badge is advice only: it never changes a route.
- Agent Skills ecosystem distribution: the dev-flow skill ships mirrored at `skills/dev-flow/` (byte-identical to `craft/skills/dev-flow`, suite-enforced) so `npx skills add klaus-2/dsh-orchestrator-kit` discovers and installs it into Claude Code, Cursor, Codex and other compatible agents. The npm tarball grows to the 109-entry frozen contract.

### Changed

- What's-new dialog rework: a wider card (`min(520px, 100%)`, viewport-bounded height) over the host `Modal`; multi-line notes render as a list (leading `-`/`*`/`•` marks and blank lines dropped), single-line notes as a paragraph; the release-notes link moves to the start of the footer with an external-link mark and Close becomes the primary action; the star prompt is a contained callout whose link turns it into an in-dialog thank-you state (no repeat question) while "Don't ask again" removes it at once; focus moves into the notes on open, Tab/Shift+Tab stay inside the dialog and focus returns to the opener on close; reduced-motion users get no animation.
- `client.js` byte budget: the versioned ceiling rises from 139264 bytes (136 KiB) to 147456 bytes (144 KiB) for the dialog rework, measured at 146785 bytes (671 bytes of headroom) after the dialog rework, role description i18n and the recommended model badge; the 140 KiB step would have left negative headroom.
- Publish workflow: the `npm publish` step runs only when the repository variable `NPM_PUBLISH_VIA_CI` is `true`; until then the tag push still runs the suite, the coverage gate and the pack whitelist, and releases are published manually from the owner session.

### Fixed

- What's-new dialog rendered unstyled: its stylesheet only shipped inside the settings section, but the dialog mounts in `shell.overlay` at start-up, before that section exists, so links fell back to browser defaults, note line breaks collapsed and the dismiss control showed as a native grey button. The dialog now carries its own stylesheet.
- Agent Teams default listener: a host that exposes no Agent Teams service (`undefined` rather than `null`) no longer throws when the team-mode default is applied; the listener treats it as a no-op.

## [0.2.0] - 2026-11-22

### Added

- Zero-step install: plugin activation now installs the Craft bundle automatically — the 20 role cards into the agents directory and the dev-flow skill with its playbooks into `<agents home>/skills/dev-flow/` — with skip-existing semantics (user edits and pre-existing files are never overwritten), per-file locked atomic writes, fail-closed readonly-mode skipping, and an opt-out via `autoInstallCraft: false` in the plugin config row. The manual `node scripts/install-craft.js` keeps the same never-overwrite rule for recovery runs.
- Team mode default for new sessions: a panel checkbox ("Start new sessions in Agent Teams mode") backed by a settings store beside the audit trail (`.orchestrator-settings.json`, versioned shape, fail-closed 400 on unknown fields or non-boolean values, 403 in readonly mode, corrupt files degrade to defaults with a warn). Server-side, an `agent/created` listener mirrors the harness `defaultEnabled` semantics exactly: only startup root agents with no saved `team/mode` selection are enabled, an explicit OFF selection is never overridden, an unusable projection or an absent Agent Teams service fails closed to a no-op, and the per-session Use Agent Teams toggle keeps its authority.
- Getting-started section on the settings page: above the support banner, it carries the team-mode default checkbox plus two one-time reminders — making Orchestrator the new-chat default via the preset picker's "Set as new task default" (a choice the plugin never changes itself) and what the team-mode checkbox does versus the per-session toggle — in all three panel languages.
- Per-role fallback route for quota-resilient dispatch: role cards gain an optional `fallback: { provider, model }` frontmatter pair — the one-shot retry route the Lead applies when a role dispatch or its child dies from a model-availability failure (quota exhaustion, concurrency or rate limits, provider outage). When the card declares no fallback, the retry runs without a route so the child inherits the session default; a second model-availability failure ends retries and is reported. The panel edits the pair per role (provider + model selects with a "None — session default" reset), the route save validates it fail-closed against the live catalog (409/503 like any route), reset-route saves leave it untouched, the roles summary exposes `fallbackProvider`/`fallbackModel`, the audit trail records it in previous/next summaries, routing profiles export/import it, diagnostics flag fallback pairs outside the live catalog, and the Orchestrator persona + dev-flow skill prescribe the one-fallback-attempt retry discipline (declared degradation on a second failure). Task-level failures, user aborts and refusals are not route failures.
- `Server-Timing` header on successful responses when a timing metric was measured — roles reads, catalog reads, route validation and writes (durations only); an unchanged save with no route validation carries no header. A panel legend line shows the last load timings.
- Invalid-card surfacing: the roles listing reports parse-failed cards in an `invalid` list with redacted errors, and the panel shows a warning banner naming the cards that cannot be edited until their frontmatter is fixed.
- Unchanged-save indicator: a save identical to the card's current settings answers `unchanged: true` without acquiring a lock or writing, and the panel shows an "Already up to date" notice.
- Panel i18n in English, Português (BR) and 简体中文: a header select switches the panel between Auto (host language), English, Português (BR) and 简体中文, defaulting to the harness language. The override is panel-scoped and remembered for the browser session (best-effort `localStorage`; it may not survive a Desktop app restart). While the plugin is active, `pt-BR` becomes a selectable harness language (removed on deactivation), and generic `pt` resolves to the pt-BR dictionary.
- Locale parity and sync tests: the three `locale/*.json` files must carry identical panel key sets against a frozen 72-key schema, and the dictionaries embedded in `client.js` must deep-equal the JSON `panel` sections.
- Structural t-usage gate: a sentinel-bind render matrix proves every panel string flows through the locale system and all 72 dictionary keys are exercised.
- `npm pack` guard: the dry-run file list must match a frozen 69-entry contract, and every file extracted from a real tarball is scanned for forbidden tokens.
- View controls on the settings panel: a search box (role name or description), a status filter (All statuses / Routed / Inherits chat / Disabled), a sort select (by name, routed first, inherits first — applied within each section) and a density select (cards or compact one-line rows). All compose AND-style with the phase tabs, and a filtered-out view shows a distinct no-match state. Each tab shows its routed / inherit / disabled breakdown in saved state.
- Unsaved-changes protection: editing a card marks it unsaved (amber border and an " (unsaved)" name suffix), leaving the page with dirty drafts triggers the browser's leave confirmation, Ctrl+S / Cmd+S saves the focused card, and unsaved drafts survive section remounts via mtime-keyed hoisting — kept only while the card's server mtime still matches the stored base, discarded when an external edit changed the card. The plain Refresh button still resets drafts.
- Undo last save: every successful save offers a per-card Undo that restores the pre-save settings; one level per card, session-only, never persisted. The undo request carries the recorded post-save `mtimeMs`, so a card changed on disk in between answers `409` with the conflict message.
- Corrective actions on save errors: a `409` conflict message gains a "Reload saved state, keep edits" action that re-reads the saved state and reapplies the draft without ever resending the stale `mtimeMs`; a `409` on a save that set a reasoning effort adds a hint pointing at the effort select. The 503 lock-timeout response keeps its server-provided guidance.
- Accessible save feedback: a shared polite live region announces the last save or undo outcome, the header counts act as a polite live region, and a saved card keeps a green border until the next change (cleared by interaction, not timers).
- Effective-route hint on inherit cards (shows the chat-default provider / model when the harness catalog exposes one) and `content-visibility` space reservation on comfortable grid cards.
- Same-session panel prefs: tab choice, legend state and density persist through best-effort `localStorage` with the same semantics as the language override; search and sort are transient.
- Per-phase batch apply: on a phase tab, each section header carries an "Apply to phase" button that copies the source card's draft route/effort to every other card in the section as its own validated save (per-card expected `mtimeMs`). Per-card results: `409` conflicts continue and are reported, a non-409 failure stops the run, and a Cancel button stops after the in-flight card — never atomic.
- Routing profiles: "Export profile" writes the saved routes of all roles to a versioned JSON (`version: 1`, generator, roles keyed by id, no mtimes); "Import profile" validates every entry before writing anything (unsupported version, half-written routes or malformed ids reject the whole file), skips ids unknown locally, refreshes the card list for fresh mtimes, then applies each entry as a normal save.
- Append-only change log: every successful save appends one JSONL record (time, role id, previous/next route, origin — no secrets, no absolute paths) to `.orchestrator-audit.jsonl` beside the cards, written inside the existing write lock. Best-effort: an audit-write failure never fails or rolls back the save. A new `GET /api/dsh-orchestrator-kit.events` route returns the last 50 records (malformed lines counted as skipped, empty list when the file does not exist), and the panel's Recent changes section shows them on demand.
- Installed-card diagnostics: a new read-only `GET /api/dsh-orchestrator-kit.diagnostics` route reports roles missing versus the `craft/` sources, cards with invalid frontmatter, routes outside the live catalog, and cards whose body differs from the craft source. Computed on demand, never cached, and it degrades gracefully when `craft/` is absent (`craftAvailable: false`, still `200`); the outside-catalog list requires a live catalog and is omitted when it is unavailable. The panel shows the report in a legend section.
- Craft install script: `node scripts/install-craft.js [--dry-run]` copies the 20 role cards into the agents root and the dev-flow skill tree into `<agents home>/skills/dev-flow/`. It always skips existing files (no overwrite mode, no backups), verifies path containment, prints relative paths only, and turns a held writer lock into actionable retry/operator guidance with exit code 1.
- Read-only mode: `DSH_ORCHESTRATOR_READONLY=1` (or `true`) makes the server answer every save with `403` (`code: 'readonly'`) before reading the body or touching disk, and the roles bootstrap carries the flag; the panel disables every mutating control and shows a read-only notice, keeping export available.
- Native V8 coverage gate: `NODE_V8_COVERAGE` JSON is aggregated by an own-source parser (URL-to-filesystem containment, `node_modules` excluded) and enforced at 70% statements / 60% functions. Coverage data and report output go to separate external directories; the gate is runnable locally with the two commands in [CONTRIBUTING.md](CONTRIBUTING.md) and is mirrored in CI and the publish workflow.
- Support banner in the settings panel: under the header, a dedicated banner asks for a GitHub star ("Enjoying Orchestrator Kit? — a star helps other people discover the plugin") with a gold call-to-action that opens the repository. The star twinkles with a soft glow, two sparkles drift around it, the button lifts on hover and pops when clicked, and the animations ship as a `<style>` element inside the panel. Answering is remembered in the panel prefs: starring thanks the user for a few seconds and the banner never returns; the dismiss button hides it for good.
- `client.js` byte budget: an in-suite assertion enforces the versioned 139264-byte (136 KiB) ceiling against the measured 138853 bytes (411 bytes of headroom). Raising the ceiling requires an explicit commit with a measured rationale; the assertion never self-adjusts. The 100 KiB → 128 KiB bumps cover the support banner and the update system additions, the 128 KiB → 132 KiB bump covers the fallback-route UI and its three-language panel strings, and the 132 KiB → 136 KiB bump covers the getting-started section and its strings while keeping the panel bundle small. Until that explicit commit, `client.js` is byte-frozen at 138853 bytes — even an in-budget edit must update the recorded measurement in the same commit.
- Six durable reference documents in `docs/`: `api.md` (the seven routes), `architecture.md`, `glossary.md`, `recipes.md`, `role-card.md` and `troubleshooting.md` — all shipped in the npm tarball.
- Documentation guards: `scripts/docs-parity.mjs` checks that the three READMEs share headings, table rows and fenced blocks, and an in-runner checker resolves every relative Markdown link and heading anchor without network access.
- Promotional motion-graphics demo (`assets/demo.gif` and `assets/demo.mp4`) featured in the three READMEs.
- Update system: about 15 seconds after every startup the panel checks GitHub releases for a newer version through a seventh route, `GET /api/dsh-orchestrator-kit.update` — read-only outbound GETs (GitHub releases API, npm registry as the installability double gate `newer: npm.ok`), no credentials, 10-second timeout, `502 { ok: false, error }` when the GitHub probe fails, and a zero-network `?current=1` mode serving the shipped per-language notes. Nothing installs automatically: an Updates row between the support banner and the message banners offers one button that installs through the harness plugin manager (with an exact-tarball fallback when the manager answers `already-installed`), covering the current, available, manual (non-npm copies are manual-update-only), restart-required, installing and error states, and it shows an `installed` version when the disk is newer than the running code. A What's-new dialog (shell overlay) shows the installed version's release notes per language with English fallback, once per version, fed by the shipped `release-notes.json`; its star line reuses the support-banner prefs state. The manifest injects `@deepseek-ai/dsh-api-remotes` so the panel can reach the plugin manager.

### Changed

- Redesigned the settings panel: responsive card grid, a segmented phase filter (All roles / three Craft phases / Other) with keyboard-navigable tabs, a collapsible legend explaining every setting, per-role status badges (Routed / Inherits chat / Disabled), header summary counts, and per-field help text. Contrast and narrow-layout overflow fixed; theme tokens used throughout.
- Strict frontmatter write gate: anchors, aliases and custom YAML tags are refused on writes, with a 65536-byte frontmatter cap and a nesting limit. Anchored, tagged or deeply nested cards stay listed but read-only (writes return 400) until cleaned; aliased or oversized cards fail the listing parse and appear only in the invalid-card warning banner.
- Route-save request limits: bodies above 65536 bytes are rejected with 413 before any disk read, and only known fields are accepted (unknown fields return 400).
- Role-card listing now uses bounded parallel reads (8 workers); the sorted response order is unchanged.
- A held writer lock now returns an actionable 503 error (`code: 'lock-timeout'`) naming the relative lock file with retry and operator guidance, instead of a generic 500; lock files are never removed automatically.
- Panel strings (labels, badges, notices, banners, legend, empty states) resolve through the locale system and re-translate live on language switch; role, catalog and effort names and counts remain untranslated data. Phase tabs and sections are keyed by stable ids (`discovery` / `planning` / `verification` / `other`); rendered English text is unchanged.
- The English-only test policy is replaced by trilingual parity: locale key parity, registered-dictionary sync and the structural t-usage gate (user decision).
- Remounting the settings panel skips the catalog refetch while a cached catalog exists (roles always refetch; an explicit refresh always refetches both).
- The panel now disables every mutating control when the server is in read-only mode (`DSH_ORCHESTRATOR_READONLY`), mirroring the flag from the roles bootstrap; the server `403` remains the authoritative gate.
- The panel now talks to six routes: the four original ones plus the new `GET /api/dsh-orchestrator-kit.events` and `GET /api/dsh-orchestrator-kit.diagnostics` read-only routes.
- CI and publish workflows gained a mirrored `Coverage gate` step: the emit run writes V8 data to an external directory under `runner.temp` and the report run writes to a separate one, reading the data through `--coverage-dir` (both outside the checkout).

### Security

- Secrets and user-home paths are redacted to `[redacted]` and `[home]` markers in server logs and HTTP error bodies; error codes and context are preserved. Data fields in successful responses are never redacted; error text inside a success envelope (`invalid[].error`) is redacted like any error.
- The change log stores role ids and route values only — never secrets, never absolute paths, never card contents — and both new routes redact error text like every other error path. The readonly gate answers `403` before reading the request body or touching the filesystem, so a read-only server performs no work for save attempts. The install script verifies path containment before any write, prints only agent-root-relative paths, and never creates backups.

## [0.1.0] - 2026-11-18

### Added

- Settings control panel **Settings → Orchestrator**: the 20 pipeline roles grouped in the three Craft phases, with per-role Disabled toggle, Provider, Model, lazily loaded Reasoning effort and Save.
- Fail-closed validated HTTP routes: `GET /api/dsh-orchestrator-kit.roles`, `.catalog` and `.efforts`, plus `POST /api/dsh-orchestrator-kit.route` — unknown role, model or effort returns 409; unavailable catalog returns 503.
- Atomic locked writes of role-card frontmatter: file lock, TOCTOU guard, post-write revalidation and expected-`mtimeMs` concurrency check.
- Orchestrator preset persona with the 20-role dev-flow pipeline included.
- Craft bundle: 20 role cards, the dev-flow skill and 9 playbooks, copyable to `~/.agents/agents` and `~/.agents/skills/dev-flow`.
- CI workflow and trusted-publishing release workflow.
- Animated showcase (`docs/showcase.svg`).

[Unreleased]: https://github.com/klaus-2/dsh-orchestrator-kit/compare/v0.5.0...HEAD
[0.5.0]: https://github.com/klaus-2/dsh-orchestrator-kit/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/klaus-2/dsh-orchestrator-kit/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/klaus-2/dsh-orchestrator-kit/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/klaus-2/dsh-orchestrator-kit/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/klaus-2/dsh-orchestrator-kit/tree/v0.1.0
