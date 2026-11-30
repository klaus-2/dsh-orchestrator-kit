# T7 — final gate summary: 3 consecutive suite runs

- Runs: 3 consecutive `node scripts/test.mjs` runs, each with its raw output written to a temporary file outside the checkout.
- Exit code run 1: `0`
- Exit code run 2: `0`
- Exit code run 3: `0`
- Labels per run: 133
- `FAIL` lines across the three runs: 0
- The three runs produced a byte-identical label set, so the list below is that set once.

## Label lines

ok accessible save confirmation: shared polite region announces success/failure/unchanged, saved-card highlight and live top summary
ok agent/created listener: the panel team default mirrors the stock defaultEnabled semantics
ok agentsRootOf: DSH_AGENTS_HOME wins, blank means unset, default is the home agents dir
ok all shipped files exist with UTF-8 no BOM and pure LF
ok applyCardSettings: canonical reasoning_effort, reset cleanup, route-change cleanup, disabled, CRLF/BOM
ok applyRouteToCard: BOM card parses and the result has no BOM
ok applyRouteToCard: card without frontmatter throws a clear message
ok applyRouteToCard: CRLF card keeps CRLF and a byte-identical body
ok applyRouteToCard: half-written route throws
ok applyRouteToCard: LF card keeps LF
ok applyRouteToCard: reset restores model inherit and removes provider
ok applyRouteToCard: round-trip preserves comments and unknown keys
ok applyRouteToCard: set writes provider and model
ok audit trail: append inside the write lock, relative-only records with no secrets, best-effort failure, and the bounded events route
ok audit trail: the record carries the card temperature in both the previous and the next summary
ok batch apply: per-phase loop reuses runCardLoop with the cancel hook, per-card results, 409 continue-and-report and abort on first 503
ok card temperature: applyCardSettings writes, clears and validates the key
ok card temperature: parse accepts a finite number from 0 to 2 and rejects every other shape
ok card temperature: survives a route change and a route reset while the effort keys still clear
ok cardPathOf: id with .. is barred before touching the disk
ok catalog 503 state: banner renders, provider/model selects disable, route saves block and disabled-only saves still work
ok client.js byte budget: measured size stays under the versioned 172032-byte ceiling with no self-adjustment
ok client.js pass-3 static markers: contentVisibility, undoSnapshots, prefs key and aria-live present in source
ok client.js registers under the exact package name (web-boot row id)
ok client.js static contract: phase grouping, save flow markers, and no old-name leftovers
ok client.js updater: full state machine, install flow with already-installed tarball fallback and row controls per state
ok client.js What's-new dialog: once-per-version seen gate, install-record consumption, host-absent restore, per-language notes with English fallback and star persistence
ok client.js: runtime module registration, phase grouping, save, 409, refresh failure retention, remount efforts, and catalog failure fallback
ok client.js: unchanged notice, invalid-card warning banner and server-timing legend line render through the VM harness
ok client.js: untrusted catalog and card strings render as text, never as HTML
ok codemap.mjs: CLI/API init, changes, update, removed files, gitignore, legacy migration, symlink rejection, error propagation, and ReDoS guard
ok coverage gate fails closed: empty directory, missing coverage root and below-floor ratios each fail with the specified message
ok craft bundle auto-install: first activation creates cards and the skill tree, later activations skip existing files
ok craft installer: tmp-home copy, skip-existing always, lock-timeout guidance, and path containment
ok craft-repo: 20 Craft role cards ship clean frontmatter, model: inherit on line 4, zero provider routing
ok craft-repo: craft/agents and craft/skills/dev-flow/agents mirror bodies byte-identically (20 roles)
ok craft-repo: dev-flow SKILL.md frontmatter and the exact 9 playbooks, zero leaks
ok craft-repo: the skills.sh container skills/dev-flow mirrors craft/skills/dev-flow byte-identically
ok craft-validators: fixture pass and negative drift/legacy/provider detection
ok density modes: compact one-line rows keep the same controls; grid cards reserve space via content-visibility; inherit hint shows the chat default
ok diagnostics: missing, invalid, outside-catalog and body-drift detection degrade gracefully when craft/ is unavailable
ok docs links and anchors: every relative markdown link resolves in-repo with no external fetch
ok docs-parity.mjs: three READMEs share headings, table rows and fenced blocks; importing has no side effects
ok fallback route: parse rules, write, reset and independence from the route pair
ok HTTP API: a held writer lock yields 503 lock-timeout with a relative lock name and is never auto-recovered
ok HTTP API: catalog failures and unreadable-directory errors redact secrets and home paths in bodies and logs
ok HTTP API: GET .catalog handles partial provider timeouts, degraded flag, failedProviders, llm:undefined default, and throwing currentSelection
ok HTTP API: GET .efforts validates params, handles 502/503/409/504 and returns efforts
ok HTTP API: GET .roles handles ENOENT, omits invalid cards, sorts alphabetically, returns reasoningEffort and mtimeMs
ok HTTP API: GET .roles surfaces parse-failed cards in invalid[] with redacted errors and keeps valid roles sorted
ok HTTP API: GET .roles surfaces the card temperature and reports null when the card has none
ok HTTP API: GET .roles with 40 cards returns every card sorted (bounded parallel reads)
ok HTTP API: GET .update serves the npm-gated release probe, zero-network ?current=1 and fail-closed 502
ok HTTP API: POST .route accepts a valid temperature, writes it to the card and audits it
ok HTTP API: POST .route answers unchanged:true for the current temperature and appends no audit record
ok HTTP API: POST .route clears the temperature with an explicit null and audits the reset
ok HTTP API: POST .route counts a temperature-only payload as a provided field
ok HTTP API: POST .route decoupled disabled, validation, effort 400/409/503, expectedMtimeMs 409 and TOCTOU 409
ok HTTP API: POST .route enforces the 65536-byte body cap and rejects unknown fields
ok HTTP API: POST .route fallback set/reset validates against the live catalog and audits the pair
ok HTTP API: POST .route identical payload answers unchanged:true without a write; stale expectedMtimeMs still 409 first
ok HTTP API: POST .route never consults the model catalog for a temperature save
ok HTTP API: POST .route refuses a temperature save in read-only mode
ok HTTP API: POST .route refuses anchored, aliased, tagged, deep or oversized frontmatter with 400 before any write
ok HTTP API: POST .route rejects every out-of-range or non-number temperature and leaves the card untouched
ok HTTP API: POST .route resets the route and sets the temperature in the same payload
ok HTTP API: POST .route temperature boundaries: 0 and 2 are accepted and a multi-decimal value survives
ok HTTP API: Server-Timing on roles/catalog/route success carries durations only
ok HTTP API: settings GET/POST roundtrip, validation, readonly and corrupt-file defaults
ok HTTP API: simultaneous POST .route on one role serializes to one 200 and one 409 with card integrity
ok i18n structural gate: every panel string renders through t (sentinel bind) and every frozen dictionary key is covered across driven states
ok isEntryName: accepts plain ids and rejects traversal, uppercase, backslash, empty
ok locale parity: en/pt-BR/zh panel key sets identical, values non-empty, frozen dictionary schema, meta preserved
ok locale registration: embedded dictionaries sync with locale JSON panel sections; pt mirrors pt-BR; addLanguage pt-BR; inject slots+locale
ok native V8 coverage: the hand-rolled reporter aggregates NODE_V8_COVERAGE JSON and enforces 70% statements / 60% functions on own sources
ok new surfaces render untrusted markup as text: batch summary, event entries and diagnostics lists
ok no-op save detects an external edit during the validation window
ok no-op save honors CRLF cards and the depth cap boundary
ok node --check passes on the shipped files
ok npm pack: dry-run file list matches the frozen 109-entry contract and packed content passes the forbidden-token scan
ok package.json: public npm contract (name, exports, files, dsh manifest, no private)
ok panel language switch: override renders pt-BR/zh from dictionaries, Auto follows host, best-effort localStorage persists and restores, storage failure degrades to host language
ok panel prefs: tab, legend and density persist same-session with best-effort localStorage and degrade silently
ok panel role descriptions: the active language picks descriptionI18n, raw text is the fallback, and search matches both
ok parseRoleCard: disabled coercion, reasoning_effort, alias, and conflict detection
ok pass-5 docs and static markers: six reference docs carry their sections and CI mirrors the coverage gate
ok persona: an explicit child route is bounded by the session model-selection policy
ok persona: Craft 20 roles, .devflow/ state, grilling, and zero legacy role or path leaks
ok persona: interrupt_agent is described accurately (present in the host, not mounted here)
ok persona: the final-stage adversarial verification workflow is task-type branched and DSH-compatible
ok persona: the role card fallback route is the sanctioned one-shot retry on model-availability failures
ok persona: the shared task board is conditional on Team mode being enabled
ok persona: the team API matches DSH 0.2.2-rc.2+ (no removed teammate tools)
ok preset rows: interrupt stays disabled and the Office row mirrors the shipped standard preset
ok readonly mode: the env flag returns 403 before any disk read, the roles envelope carries readOnly and the panel disables every mutating control
ok recommended model tier: every shipped role carries one tier, custom ids carry none, and the card renders the localized badge
ok redaction: adversarial secret shapes are fully redacted and linear
ok redactText: credential URLs, authorization headers, key assignments, key shapes and home paths become markers; codes and plain URLs survive
ok remount cache: a fresh catalog cache skips the catalog refetch while roles still refetch; explicit refresh always refetches both
ok rename completeness: no removed local plugin identity anywhere in the repo
ok repo hygiene: no backup artifacts and zero machine tokens in any repo file
ok request and frontmatter caps enforce UTF-8 bytes at the exact boundary
ok role description i18n: locale roles mirror the shipped cards, the roles route localizes only stock descriptions
ok role temperature (client wiring): export/import round-trip, preset null, copy-route carry, batch per-target rule and event summaries
ok role temperature (panel field): typed values save, clear, undo and carry through both densities
ok role temperature hook: a binding recorded as a user/message event is applied
ok role temperature hook: a card rewrite is picked up without a restart
ok role temperature hook: a card without temperature drops the stale persisted temperature
ok role temperature hook: a failing resolver or card warns once and fails open
ok role temperature hook: a root agent is never scanned
ok role temperature hook: a scan that throws mid-way still disposes the observation and fails open
ok role temperature hook: a subagent agent resolves at most once across requests
ok role temperature hook: an absent session query service degrades to a silent identity return
ok role temperature hook: an agent without any binding is decided once and stays untouched
ok role temperature hook: an inherited binding before the cut never reaches a forked child
ok role temperature hook: an unresolved resolution is never cached and a late binding is picked up
ok role temperature hook: an untrusted inherited cut is never guessed
ok role temperature hook: legacy agent/created and agent/disposed stubs are tolerated
ok role temperature hook: one agent resolves at most once and disposal prunes the entry
ok role temperature hook: read-only mode does not disable the role temperature
ok role temperature hook: several distinct own bindings warn once and never pick one
ok role temperature hook: the claim-window inbox shape applies the card temperature on the first request
ok role temperature hook: the claim-window log-only shape applies the card temperature on the first request
ok role temperature hook: the next() config is never mutated and the route controls are preserved
ok role view controls: search, status filter, sort selector and per-tab status breakdown compose with phase tabs
ok routing profiles: export carries version and no mtimes; import validates every entry before the first write, then refresh-then-applies
ok save error actions: 409 re-GET keeps the draft and never resends a stale mtime; effort hint; lock-timeout guidance renders
ok save safety: mtime-keyed draft hoisting, dirty seal on every section, warn-before-unload and Ctrl+S on the focused card
ok server and client agree on the /api/<name>.* route surface
ok strict frontmatter: parseRoleCard strict mode rejects anchors, aliases, explicit tags, deep nesting and oversized blocks; lenient mode unchanged
ok undo last save: reverse POST of the pre-save summary with the post-save mtime, snapshot lifecycle and loop-helper guards
ok update helpers: parseVersion, newer, releaseNotes, shippedNotes, installedUpdate and checkUpdate contracts
ok yaml-ok: cordis.patch.yml parses with the plugin row, preset row, portable customSkillDirs, and fixed subagent config

## Final summary line (each of the three runs)

- ALL TESTS PASSED
