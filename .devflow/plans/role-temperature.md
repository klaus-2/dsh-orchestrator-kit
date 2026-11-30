# Role temperature — executable plan (per-role `temperature`, applied end to end)

> **Execution:** `run-conductor` executes this plan task-by-task after a
> `plan-auditor` `OKAY` verdict. Workers have ZERO interview history: everything
> needed is in this file. Repo rules: `AGENTS.md` (read it first). This plan and
> everything written under `.devflow/` is scanned by the suite for machine
> tokens: cite the installed DeepSeek Harness (DSH) only by package-relative
> paths such as `dsh-agent/src/runtime-types.ts:374`, never by an install path.

## 0. Product decisions (frozen by the human — do not re-ask)

1. `temperature` is allowed while the role route is `model: inherit` (it is
   provider-agnostic, unlike reasoning effort). It applies to whatever model the
   chat default resolves to.
2. `temperature` SURVIVES a route reset (`route: null` → `model: inherit`) and a
   route change (provider/model switch). Unlike `reasoning_effort` it is never
   cleared by route edits; only an explicit `temperature: null` clears it.
3. Accepted range: a finite number in `[0, 2]` inclusive. The UI offers step
   `0.1`; the API and the card accept any finite number in range (`0.25` is
   valid). Empty means "provider default" — the key is absent.
4. If the new panel code does not fit the `client.js` byte headroom, raise the
   versioned ceiling by explicit change with a CHANGELOG line (precedent
   0.3.0 / 0.4.0). Measure first; do not raise it unnecessarily.
5. Option A — Completa: the value must be APPLIED at runtime to the role's own
   subagent, not merely stored.

## 1. Context & Objectives

### 1.1 Problem statement

The panel lets a user pin `provider`, `model`, `reasoning_effort`, `fallback`
and `disabled` per role card, and the kit already applies the pinned route and
effort to a role child through the third-party `subagent_role` tool. There is no
way to set the sampling temperature per role: DSH supports a per-request
`temperature` control (`dsh-llm/src/call-config.ts:15-34`,
`GenerateOptions.temperature` at `dsh-llm/src/types.ts:564-606`) and forwards it
to providers (`dsh-llm-deepseek/src/serialize.ts:154-158`,
`dsh-llm-pi-ai/src/adapter.ts:477-478`), but `AgentOptions` has no temperature
(`dsh-agent/src/runtime-types.ts:32-41`). So today the only lever is global.

### 1.2 Verified baseline (HEAD `125e503`, measured fresh in the planning turn)

- Working tree clean except three untracked evidence files under
  `.devflow/evidence/` (release notes; not part of this change).
- `index.js` 1372 lines / 64,153 bytes. `client.js` 2533 lines / 164,110 bytes
  (byte-pin test: size `=== 164110`, ceiling `=== 172032`, headroom `=== 7922`
  at `scripts/test.mjs:6873-6879`; literal `172032` also pinned at `:7000`).
- `scripts/test.mjs` 7037 lines; 98 `await test(` cases; locale panel = 193
  keys × 3 files (`locale/en.json` 224 lines).
- `node scripts/test.mjs` at HEAD on the planning machine: **97 ok / 1 FAIL**.
  The single failure is pre-existing and environmental, not a repo defect:
  `scripts/test.mjs:6477` extracts the packed tarball with
  `tar --force-local -xzf`. GNU tar accepts `--force-local`; the bsdtar build
  that Windows ships as `tar.exe` rejects it (`tar: Option --force-local is not
  supported`), so the pack test fails on Windows hosts. CI (`ubuntu-latest`)
  uses GNU tar and is green. Task T0 fixes the root cause portably.
- Node v26.12.1; CI matrix Node 22/24 (`.github/workflows/ci.yml:21`).

### 1.3 Deliverables

| # | Deliverable | Where |
| --- | --- | --- |
| D1 | Card key `temperature` (YAML number), parsed/written strictly, survives route edits | `index.js` |
| D2 | `POST /api/dsh-orchestrator-kit.route` accepts `temperature` (`null` or finite number in `[0,2]`); roles summary, audit `previous`/`next` carry it | `index.js` |
| D3 | Runtime hook: a role child's model requests carry the role card's temperature; removal drops it; everyone else is untouched; fail open | `index.js` (`apply`) |
| D4 | Panel: temperature number input in both densities, draft/dirty/save/undo/batch/copy-route/import/export/presets/events, legend | `client.js` |
| D5 | i18n: new keys in `PANEL_KEYS`, `locale/{en,pt-BR,zh}.json`, embedded `PANEL_DICTS` | `locale/*.json`, `client.js`, `scripts/test.mjs` |
| D6 | Docs: role-card, api, architecture, troubleshooting, recipes, glossary, three READMEs, CHANGELOG, `package.json` description | docs lane |
| D7 | Tests for all of the above, byte re-pin, evidence log | `scripts/test.mjs`, `.devflow/evidence/role-temperature/` |

### 1.4 Must Have (invariants)

- M1 A card whose `temperature` is not a finite number in `[0, 2]` is INVALID
  (string, boolean, null-on-read, NaN/±Infinity, out of range). Consistent with
  how `optionalScalar` validates other scalars (`index.js:262-267`).
- M2 `temperature` is written only when the request carries it; route reset
  (`route: null`) and route change never delete it (`index.js:426-439` is the
  code that deletes effort keys — it must keep deleting ONLY effort keys).
- M3 The API rejects with 400: `temperature` that is a string, boolean, array,
  object, NaN/Infinity (JSON cannot carry those, but a string `"0.5"` is a
  common client bug), a number `< 0` or `> 2`. No catalog / `resolveModelInfo`
  call is made for temperature.
- M4 Runtime: for an agent bound to role R, every model request config carries
  `temperature` equal to R's card value — INCLUDING the child's FIRST request.
  When R's card has no `temperature` (or fails to parse), the returned config
  has NO own `temperature` property. For every other agent the `next()` config
  is returned by identity. A role is decided ONLY from the agent's OWN events
  (after the inherited cut) — a forked or seeded child never inherits its
  ancestor's binding (see §2.3), and an unresolved resolution is never cached
  as "no role", so a late-arriving binding is picked up on the next request.
- M5 The hook never changes `provider`, `model`, `reasoningEffort`, `maxTokens`
  or `stop`, never mutates the `next()` result, and fails OPEN (one redacted
  `console.warn`, `next()` config returned unchanged) on any error.
- M6 The hook does O(1) work per request for agents without a role (one `Map`
  lookup), resolves a role at most once per agent, and prunes per-agent state
  on `agent/disposed`.
- M7 Read-only mode (`DSH_ORCHESTRATOR_READONLY`) governs panel WRITES only;
  saved temperatures keep applying.
- M8 Existing POST payloads from the current client stay byte-identical for
  paths that do not touch temperature — EXCEPT the undo POST and the preset
  apply, which ALWAYS send `temperature: null` (exactly like
  `reasoningEffort`). The pinned bodies that change are re-pinned in T1
  (audit shapes `:6012`, `:6013`, `:6028`) and T4 (undo bodies `:5265`,
  `:5288`); the pinned bodies that stay byte-identical are listed with their
  reason in T4.
- M9 Profile `version: 1` is unchanged; `temperature` is an OPTIONAL key
  (`undefined` → leave untouched, `null` → clear, number → set, invalid →
  reject the file before any write).
- M10 Three READMEs stay structurally identical (headings, table-row counts,
  fences); `docs/role-card.md` keeps its four headings; the 109-entry pack
  contract is unchanged (no new packaged file); no new dependency.
- M11 Zero machine tokens anywhere, including this plan and the evidence log.

### 1.5 Must NOT Have (exclusions + untouched guards)

- N1 Do NOT edit the third-party plugin that provides `subagent_role` and
  writes the role binding message (it is not in this repository).
- N2 Do NOT add `temperature` to `craft/agents/*.md` or the
  `craft/skills/dev-flow/agents/*.md` mirrors — their frontmatter is pinned by
  `scripts/test.mjs:341-352` and `:359-371`.
- N3 No `maxTokens` / `stop` UI or API (explicitly out of scope).
- N4 No new packaged file (pack contract `entryCount === 109`,
  `scripts/test.mjs:6469`), no new dependency, no change to `package.json`
  `exports`/`files`/`scripts` (only the `description` string, T6).
- N5 No sliders, presets, quick-pick chips or per-model temperature tables —
  the control is ONE labelled number input.
- N6 No change to the settings route, update route, diagnostics semantics,
  limits card, What's-new dialog, or the `agent/created` team-default listener
  (`index.js:1339-1358`) beyond placing the new listeners next to it.
- N7 Do NOT call the deprecated synchronous `Session` log readers
  (`eventAt`, `snapshotEvents`, `ownEvents` — `dsh-session/src/index.ts:738-779`
  are `@deprecated` "new calls are prohibited"). Read session events ONLY
  through `ctx.get('sessionQuery').observeSession(...)`.
- N8 Do not rely on listener ORDER between our `agent/created` listener and
  the third-party plugin's (registration order is not a contract).
- N9 No behavioural change for root agents, plain `subagent` children or
  `subagent_fork` children. A `subagent_fork` child inherits its parent's
  session prefix, so the hook MUST read only the child's OWN events (after
  `inheritedEventCount`) and MUST NOT apply an ancestor's binding.

### 1.6 Deviations from the frozen design (explicit)

1. **Resolution point = first `agent/request` for the agent (lazy), NOT a
   microtask deferred from `agent/created`.** Justification: `announce`
   awaits the whole serial `agent/created` chain before `create()` returns
   (`dsh-agent/src/index.ts:551-573`) and the subagent manager awaits `create()`
   before delivering the prompt, so the first `agent/request` is guaranteed to
   run after every `agent/created` listener has completed. A microtask queued
   inside our own listener has NO such guarantee: a later listener that awaits
   a real async boundary lets our microtask run first. The lazy variant is the
   only one with a hard ordering guarantee.
2. **Primary binding source = the session LOG via `sessionQuery`, not the live
   inbox.** The claim window is real: `preStep` claims the inbox
   (`dsh-agent-loop/src/agent.ts:293`) before `step()` runs `prepareRequest`
   (`:451`), and messages become `user/message` events only afterwards
   (`:469-480`). So on step 1 the binding is in neither place the first design
   looked. But every inbox insert is DURABLY appended first as an
   `agent/inbox/spliced` event whose `data.inserted[]` holds the full message
   (`dsh-agent-loop/src/inbox.ts:215-223`), and the claim only appends another
   splice (`:108-110`). The log therefore contains the binding message from the
   moment the third-party plugin injected it, for the whole session. The hook
   scans `agent/inbox/spliced`.`inserted[]` and `user/message` events; the live
   inbox (`agent.inbox.nextTurn` / `nextStep`,
   `dsh-agent/src/runtime-types.ts:74-79`) is checked first as a cheap
   secondary source for hosts that inject mid-turn.
3. **`agent/created` is used only to pre-classify.** It marks root agents
   (`session.header.origin !== 'subagent'`) as "no role" without any scan
   (mirrors `index.js:1343`) and registers an unresolved entry for
   subagent-origin agents. It never resolves synchronously (see N8).
4. **T0 added (APPROVED by the human).** The 3× green gate cannot run on a
   Windows host until `scripts/test.mjs:6477` stops passing the GNU-only
   `--force-local` to bsdtar. T0 is a small auto-detect fix (detect the tar
   IMPLEMENTATION, not the OS) and is now a normal first task in the chain.
   If a host still cannot run the pack test after T0, T7 records that run as
   NOT green and escalates it — it is never reclassified as green.

## 2. Contract Freeze (binding for every task)

### 2.1 Card schema

| Key | YAML type | Canonical form | Invalid when |
| --- | --- | --- | --- |
| `temperature` | number | present only when set: `temperature: 0.3` | absent → provider default. A string (even `"0.3"`), boolean, null, non-finite, or `< 0` / `> 2` makes the card invalid with message `<basename>: frontmatter temperature must be a finite number from 0 to 2`. |

YAML note (binding): the `yaml` library parses `.nan`,
`.inf` and `-.inf` as non-finite numbers — those MUST be rejected by
`Number.isFinite`. `temperature:` with no value parses as `null` → rejected.

### 2.2 API — `POST /api/dsh-orchestrator-kit.route`

- `ROUTE_BODY_FIELDS` (`index.js:19`) gains `'temperature'`.
- Body value: `null` (clear) or a JSON number `n` with
  `Number.isFinite(n) && n >= 0 && n <= 2`. Anything else → 400
  `{ ok: false, error: 'temperature must be null or a finite number from 0 to 2' }`.
- `temperature` counts toward the "at least one field" check
  (`index.js:1121-1123`); update that message to list `temperature`.
- No catalog lookup, no `resolveModelInfo` for temperature.
- `applyCardSettings` patch key `temperature`: `null` deletes the key; a valid
  number sets `doc.set('temperature', value)`. Validation in
  `applyCardSettings` itself too (it is exported and used directly by tests).
- Roles summary (`toRoleSummary`, `index.js:638-653`): add
  `temperature: card.temperature ?? null` (always present in the summary, like
  `reasoningEffort`).
- Audit: `summarizeMeta` (`index.js:367-382`) adds
  `temperature: <number or null>`; the hand-built `next` literal
  (`index.js:1293`) adds `temperature: nextCard.temperature ?? null`.
  Key order in both: after `reasoningEffort`, before `fallback`.
- Unchanged detection stays text-equality (`index.js:1236`): posting the
  current value yields `unchanged: true`.

### 2.3 Runtime hook — behavior table

Registered in `apply(ctx)` right after the existing `agent/created` listener,
inside the same `typeof ctx.on === 'function'` guard (`index.js:1339`).

**Binding recognition (the third-party contract, frozen).** A role binding is
a user message whose `source.kind === 'agent-role-child-binding'` and whose
`source.binding.roleId` is a non-empty string that is a valid entry name
(`isEntryName`, `index.js:59-61`). A message of that kind with a missing or
invalid `roleId` is IGNORED (it is not a binding), never guessed.

**Own-event window (binding).** A session observation's `events` is the FULL
log including the fork-inherited prefix (`SessionObservation.events`,
`dsh-session-query/src/observation.ts:24-29`; the inherited prefix is exactly
`inheritedEventCount`, `observation.ts:22-23`, and DSH's own reader of the
non-inherited tail is `snapshotEvents(this.inheritedEventCount)`,
`dsh-session/src/index.ts:776-779`). Therefore the hook scans ONLY
`events.slice(inheritedEventCount)`. Rule for the count:

| `observation.inheritedEventCount` | Meaning | Hook action |
| --- | --- | --- |
| undefined | observation carries no cut (older/other backend) | treat the cut as `0` (scan all events) |
| a non-negative safe integer `<= events.length` | normal | scan `events.slice(count)` |
| anything else (negative, non-integer, `> events.length`) | the cut cannot be trusted | outcome `unresolved` — never guess |

**Sources (the own-event log is authoritative; the live inbox is the transient
view of the same message and is only consulted when the log yields nothing):**

1. OWN EVENTS — via `ctx.get('sessionQuery')?.observeSession(agent.session?.id ?? agent.id, { projectionMode: 'none', signal? })`
   (`dsh-session-query/src/index.ts:140`), reading ONLY the own-event window
   defined above. Inside the window a binding counts when it is (a) the
   `data` of a `user/message` event, or (b) a member of
   `event.data.inserted[]` of an `agent/inbox/spliced` event (the durable
   form the message has BEFORE it is claimed and before it becomes a
   `user/message` — `dsh-agent-loop/src/inbox.ts:215-223`; the claim only
   appends another splice, `:108-110`). The observation is disposed in a
   `finally` via `observation[Symbol.dispose]?.()`.
2. LIVE INBOX — `agent.inbox.nextTurn` then `agent.inbox.nextStep`
   (`dsh-agent/src/runtime-types.ts:74-79`), each only when it is an array.
   Consulted ONLY when the own-event window produced no binding (the window
   can be empty while the message is still pending, not yet durable in a
   `user/message` event).

**Role decision (binding).** Let `ids` be the set of DISTINCT valid
`roleId` values found in the agent's OWN events (the log is source 1):

| `ids` | Outcome |
| --- | --- |
| exactly one | that role (`{ kind: 'role', roleId }`) |
| none | no role — `{ kind: 'none' }` when the window was read and is non-empty; `{ kind: 'unresolved' }` when the window is EMPTY (see the outcome table below) |
| two or more distinct | NO role (treated as H1) + ONE budgeted redacted warn — the hook never picks one of several bindings |

A binding found only in the live inbox (source 2) is used as the role when the
own-event window has none (this is the pre-claim, not-yet-durable case; the
durable log form at `dsh-agent-loop/src/inbox.ts:223` makes it durable
immediately, so in practice both agree).

**Resolution outcomes (binding).** `resolveRoleId(agent, signal)` returns
exactly one of:

| Outcome | When produced | Cached? |
| --- | --- | --- |
| `{ kind: 'role', roleId }` | a single role was decided | YES — `{ state: 'role', roleId }` |
| `{ kind: 'none' }` | the own-event window was actually read (an observation was obtained) and is NON-EMPTY, the live inbox has no binding, and the window holds no binding at all; OR the window holds two or more DISTINCT bindings | YES — `{ state: 'none' }` (several-distinct also warns once) |
| `{ kind: 'unresolved' }` | the `sessionQuery` service is absent; OR `observeSession` threw/rejected; OR the observation's `events` is not an array; OR the inherited cut is untrusted (table above); OR the own-event window is EMPTY and the live inbox has no binding | NOT cached — the agent stays `{ state: 'unresolved' }` and the NEXT request resolves again |

An `unresolved` outcome never blocks a request: the `next()` config is
returned unchanged. It warns at most once per agent ONLY when the cause was a
throw; the benign causes (service absent, empty window) are silent — an empty
window is the normal state of a brand-new child whose first event has not
landed yet, which is exactly why it must not be cached as "none".

| # | Agent | Card of its role | `next()` config | Returned config |
| --- | --- | --- | --- | --- |
| H1 | root, plain `subagent`, `subagent_fork` (an inherited binding is NOT the child's own), or any agent decided "no role" | — | `C` | `C` **by identity** |
| H2 | bound to role R | has `temperature: 0.3` | any `C` | `{ ...C, temperature: 0.3 }` (new object) |
| H3 | bound to role R | no `temperature` key | `C` without own `temperature` | `C` by identity |
| H4 | bound to role R | no `temperature` (or card unreadable/invalid) | `C` with own `temperature` (stale persisted header) | copy of `C` with the `temperature` key **deleted** |
| H5 | bound to role R | card invalid / unreadable | `C` | as H4 (treated as "no temperature"); one redacted warn per role |
| H6 | any | — | resolver throws | `C` unchanged; one redacted warn per agent |
| H7 | any, outcome `unresolved` | — | `C` | `C` by identity; not cached; retried next request |

**Per-agent state:** `Map<string, { state: 'unresolved' } | { state: 'none' } | { state: 'role', roleId: string }>`
keyed by `agent.id` (a `string`). Justification for `Map` over `WeakMap`: ids
are stable for the live registry (`dsh-agent/src/index.ts:580-582`), the entry
is pruned deterministically on `agent/disposed`
(`dsh-agent/src/runtime-types.ts:292-300`, `@mode emit`), and a re-created
agent for the same session id (resume) must resolve afresh — a `WeakMap` would
also work but gives no way to assert pruning in tests by id. Agents without a
string `id` (test stubs) are never cached and resolve per call.

**Per-role temperature state:** `Map<roleId, { mtimeMs: number, size: number, temperature: number | null }>`
shared across agents, bounded by the number of role cards. Per request for a
role agent: `stat` the card (`stat(cardPathOf(cardsDir(), roleId))`), reuse the
cached value when `mtimeMs` AND `size` are unchanged, else read + `parseRoleCard`
(non-strict read path, same as the roles list at `index.js:800`) and cache. A
parse failure or missing file caches `temperature: null` for that
`mtimeMs`/`size` (so a broken card is not re-read on every request) and warns
once per role.

**Error budget:** at most ONE `console.warn` per `agent.id` for resolution
throws and ONE per `roleId` for card failures (pruned with their entries); the
several-distinct-bindings case also spends the per-agent warn. Message pattern
`redactText(\`${name}: applying the role temperature failed:\`)` followed by
`safeErrorText(error)` (`index.js:1354-1356`).

Read-only mode: not consulted by the hook (M7).

### 2.4 i18n keys (frozen names and texts; sentence case; short)

| Key | en | pt-BR | zh |
| --- | --- | --- | --- |
| `field.temperature` | Temperature | Temperatura | 温度 |
| `field.temperatureHelp` | Sampling temperature for this role, 0 to 2. Empty uses the provider default. | Temperatura de amostragem deste papel, de 0 a 2. Vazio usa o padrão do provedor. | 此角色的采样温度，0 到 2。留空使用提供商默认值。 |
| `field.temperatureAria` | Temperature for {name} | Temperatura de {name} | {name} 的温度 |
| `legend.temperature` | Temperature | Temperatura | 温度 |
| `legend.temperatureText` | — how random the role's answers are (0 to 2). Empty keeps the provider default; a value applies on inherit routes too. | — quão aleatórias são as respostas do papel (0 a 2). Vazio mantém o padrão do provedor; um valor também vale em rotas herdadas. | — 角色回答的随机程度（0 到 2）。留空保持提供商默认值；设值后在继承路由上同样生效。 |
| `card.temperatureTag` | temp {value} | temp {value} | 温度 {value} |

Six keys × 3 languages. `card.temperatureTag` is the compact-row badge (the
comfortable row shows the labelled input itself). `{value}` is formatted with
`String(value)` (never locale-formatted, so `0.25` stays `0.25`).

### 2.5 Client state contract

- Draft: `normalizeDraft(role)` adds `temperature: role.temperature == null ? '' : String(role.temperature)`
  (string, like the other draft fields; `''` = empty).
- `parseTemperature(text)` (module-level, pure): `''` → `null` (empty = clear);
  otherwise `Number(text)` when it is finite and in `[0, 2]`, else `undefined`
  (invalid).
- `evaluateDraftState`: `temperatureDirty = draft.temperature !== base.temperature`;
  `temperatureValid = parseTemperature(draft.temperature) !== undefined`;
  `dirty` includes `temperatureDirty`; `complete` requires `temperatureValid`
  (so an invalid value blocks Save through the existing `saveBlocked`).
- Save payload: only when `temperatureDirty`:
  `payload.temperature = parseTemperature(draft.temperature)` (`null` or the number).
- Undo snapshot `summary.temperature` = pre-save number or `null`. The undo
  POST ALWAYS sends `temperature: entry.summary.temperature` (it sends every
  field, like `reasoningEffort`).
- **Copy route (frozen rule):** the copied patch is
  `{ provider, model, reasoningEffort, fallbackProvider, fallbackModel, temperature }`
  where every value comes from the SOURCE DRAFT (`drafts?.[source.id] ?? normalizeDraft(source)`,
  `client.js:2173`) — saved or unsaved. The disabled flag is never copied
  (unchanged).
- **Batch (frozen rules):**
  - Source selection (`batchSourceOf`, `client.js:1736-1750`): a card qualifies
    when `(state.routeDirty || state.effortDirty || state.temperatureDirty) && draft.provider !== '' && draft.model !== ''`.
  - `batchTarget` gains `temperature: draft.temperature` — the SOURCE DRAFT
    string, ALWAYS present on the target object (no `undefined` case).
  - Target compare (`runBatch`, `client.js:1674-1678`) stays
    provider/model/effort ONLY (temperature is not a target selector).
  - **Per-target payload (frozen rule):** the batch copies the SOURCE DRAFT's
    temperature to a target whose OWN SAVED temperature differs from it.
    Compare against the TARGET's saved value:
    `batchTarget.temperature !== normalizeDraft(role).temperature`
    — where `role` is the TARGET card being posted. When they are equal, that
    target already carries that temperature → no `temperature` key is added.
    When they differ, add `temperature` as
    `parseTemperature(batchTarget.temperature)` (`null` or the number).
    The consequence is explicit: a batch that only changes provider/model
    (the source's saved temperature is `''` and the targets' saved temperature
    is `''`) adds NO `temperature` key, so the batch POST bodies stay exactly
    as they are today. A batch whose source draft's temperature differs from a
    TARGET's saved temperature DOES send the key for that target — and the
    SOURCE card itself, whose draft equals its own saved value, does not.
    The comparison is per TARGET (never a single decision made from the
    source): each target gets the key exactly when its own saved value
    differs. T4 MUST read `:5837-5838` and confirm which case the existing
    batch test exercises before re-pinning anything (§5 T4).
  - The batch button's `disabled` expression
    (`disabled: batchTarget === null || batchPhase !== null || readonlyMode`,
    `client.js:2466`) is owned by T4 and needs NO change: it derives from
    `batchSourceOf`, so a temperature-dirty source now enables the button
    automatically. T4 must assert that in a test and must not edit the
    expression.
- Profile export: `temperature: role.temperature ?? null` (always emitted, so
  exports round-trip). Import: `undefined` → omit from the POST; `null` →
  `temperature: null`; a number in range → the number; anything else →
  `{ ok: false, detail: '<id>: temperature must be null or a number from 0 to 2' }`.
- Presets (`presetDocOf`): emit `temperature: null` (like `reasoningEffort: null`),
  so a preset apply ALWAYS sends `temperature: null`.
- **Events summary (`eventSummaryOf`, frozen table):**

  | Condition | Summary |
  | --- | --- |
  | `next.provider` and `next.model` are strings (a route exists) | today's text, plus ` · temp <v>` when `next.temperature` is a number |
  | no route (`nextProvider === null`) AND `next.temperature` is a number | `temperature <v>` (replaces `cleared`/`disabled` for that record; the `disabled` case with a numeric temperature still reads `disabled`) |
  | otherwise | unchanged |

  `<v>` is `String(next.temperature)` (never locale-formatted).

### 2.6 File ownership (exact)

| File | Owner task(s) |
| --- | --- |
| `scripts/test.mjs` | T0, then T1, T2, T3, T4, T5, T6, T7 — ONE writer at a time, strictly serialized |
| `index.js` | T1, T2, T3 — serialized |
| `client.js` | T4, T5 — serialized (merged alternative rejected: one file, two concerns, sequential keeps diffs reviewable) |
| `locale/en.json`, `locale/pt-BR.json`, `locale/zh.json` | T5 |
| `docs/*.md`, `README*.md` ×3, `CHANGELOG.md`, `package.json`, `CONTRIBUTING.md` (only if it lists panel fields) | T6 |
| `.devflow/evidence/role-temperature/*` | T1–T7 (append their own files), T7 (summary) |

## 3. Dependency Graph & Parallel Waves

```
T0 (tar portability) ──► T1 (card parse/write/summary/audit + tests)
                              │
                              ▼
                            T2 (API validation + HTTP tests)
                              │
                              ▼
                            T3 (runtime hook + mock sessionQuery + waterfall tests)
                              │
                              ▼
                            T4 (client wiring + VM tests)
                              │
                              ▼
                            T5 (panel field both densities + legend + i18n + gate drives + byte re-pin)
                              │
                              ▼
                            T6 (docs, CHANGELOG, package description + docs tests)
                              │
                              ▼
                            T7 (final gates: 3× suite, coverage, parity, live smoke, evidence)
```

Real parallel waves: **none of T0–T7 can run concurrently** — every task
writes `scripts/test.mjs`, and `client.js` is shared by T4/T5. The only
strictly disjoint pair is "T6 docs files" vs "T5 code", but T6 must also edit
`scripts/test.mjs` (docs tests) and must document the FINAL byte numbers that
only T5 produces. So the plan is a single sequential chain; concurrency would
only create merge hazards in one shared checkout. The run-conductor may
overlap READ-ONLY work (e.g. T6 drafting doc text in `.devflow/drafts/`) with
T5, but no second writer touches a repo file.

## 4. Iron Laws (verbatim — propagate into every task brief)

1. Zero Deliberate Technical Debt: Implement the definitive solution now with production-grade handling of edge cases, concurrency, memory, security, and observability. Replace deferral comments and unfinished placeholders with complete fixes — or escalate genuinely blocked work explicitly with its blocker — and limit code comments to the *why* of non-obvious decisions.
2. Evidence Before Claims: Run the full proving command fresh and read its output plus exit code in the current turn before claiming done, fixed, or passing. Replace hedging with fresh output, and verify every delegated worker's output independently via VCS/file diffs and test runs.
3. Deanchor: Treat examples and templates as evidence of intent and constraints, never copyable form unless explicitly requested; derive original work from the underlying principle.
4. Structured User Gates: Route every question to the user through the structured question tool.

Visibility rule (public repo): every change must be valid for all users on
every machine — never gated to one user, one machine, one path or one account;
machine-specific behavior must be auto-detected or explicitly configurable,
never hardcoded.

Common Must-NOT for all tasks: no deferral markers (the two classic
uppercase work-later markers that the T7 preflight greps for); no machine tokens in any
file (including tests, comments, evidence); no edit outside the task's Write
Scope; no commit (the Lead commits on explicit human instruction via the
`git-commit` skill); never weaken an assertion to make it pass — fix the cause.

## 5. Per-Task Contracts

### T0 — Portable tar extraction in the pack test (pre-existing defect)

- **Parallelizable:** NO (first in the chain; owns `scripts/test.mjs`).
- **Write Scope:** `scripts/test.mjs` only (the pack test, `:6464-6505`).
- **References:** `scripts/test.mjs:6464-6505` (pack test; the failing line is
  `:6477` `spawnSync('tar', ['--force-local', '-xzf', tarball, '-C', tmp], …)`
  and its assertion `:6478`).
- **What to do:** before extracting, probe the implementation once with
  `spawnSync('tar', ['--version'], { encoding: 'utf8' })` and include
  `'--force-local'` in the argument array ONLY when the probe's stdout
  contains `GNU` (GNU prints `tar (GNU tar) X.Y`). bsdtar needs no
  `--force-local` for drive-letter paths (verified: plain
  `-xzf <path-with-colon> -C <dir>` succeeds on bsdtar 3.8.4). Keep the rest
  of the test byte-identical. When NO `tar` is runnable at all (the probe
  cannot spawn), do not add a special branch: build the argument array without
  the flag and let the existing
  `assert.equal(extracted.status, 0, \`tar extraction must succeed: ${extracted.stderr}\`)`
  at `:6478` surface the failure exactly as it does today — optionally append
  the probe's stderr to that assertion message so the operator sees why.
- **Must NOT do:** do not touch any other test; do not special-case an OS name
  (`process.platform`) — detect the TOOL, not the platform (a Linux host can
  also have bsdtar first on PATH); do not add a dependency; do not skip the
  extraction when the flag is unsupported.
- **Verify:** `node scripts/test.mjs` → `0 TEST(S) FAILED` / `ALL TESTS PASSED`
  on a host whose `tar` is bsdtar; the line
  `ok npm pack: dry-run file list matches the frozen 109-entry contract …`
  present. Record only the summary lines (test label + status) in
  `.devflow/evidence/role-temperature/t0-pack-tar.md` (no raw output — §T7
  rule).

### T1 — Card: parse, write, summary, audit (+ unit tests)

- **Parallelizable:** NO (depends on T0; owns `index.js` and `scripts/test.mjs`).
- **Write Scope:** `index.js` (functions named below), `scripts/test.mjs`
  (new unit tests; the THREE pinned audit shapes at `:6012`, `:6013`, `:6028`;
  the craft-card validator at `:341-357`),
  `.devflow/evidence/role-temperature/t1-card.md`.
- **References (verified):** `index.js:262-267` `optionalScalar`;
  `:342-365` `parseRoleCard`; `:367-382` `summarizeMeta`; `:396-474`
  `applyCardSettings` (route reset deletes provider + effort keys `:426-430`;
  route change clears effort `:436-439`; effort set `:454-467`); `:476-479`
  `applyRouteToCard`; `:638-653` `toRoleSummary`; `:1293` audit `next`
  literal. `scripts/test.mjs:547-550` (existing `applyCardSettings` usage);
  `:6012` `record.previous` deep-equal; `:6013` `record.next` deep-equal;
  `:6028` second record `next` deep-equal; `:341-357` `validateCraftCard`
  (called for `craft/agents/*` and the mirror by `validateCraftParity`
  `:359-371`).
- **What to do:**
  1. Add `function optionalTemperature(meta, basename)` next to
     `optionalScalar`: `undefined` → `undefined`; otherwise require
     `typeof value === 'number' && Number.isFinite(value) && value >= 0 && value <= 2`,
     else throw `new Error(\`${basename}: frontmatter temperature must be a finite number from 0 to 2\`)`.
  2. `parseRoleCard`: `const temperature = optionalTemperature(meta, basename)` and
     spread `...(temperature === undefined ? {} : { temperature })` into the
     returned card, placed after `reasoningEffort`.
  3. `applyCardSettings`: validate `patch.temperature` (`undefined` ok, `null`
     ok, else finite number in range, else throw `temperature must be null or a finite number from 0 to 2`).
     After the route block and BEFORE the effort block: `null` →
     `doc.delete('temperature')`; number → `doc.set('temperature', value)`.
     Do NOT touch the route-reset / route-change branches (M2).
  4. `toRoleSummary`: add `temperature: card.temperature ?? null` after `reasoningEffort`.
  5. `summarizeMeta`: add
     `temperature: typeof meta?.temperature === 'number' && Number.isFinite(meta.temperature) ? meta.temperature : null`
     after `reasoningEffort`. (Non-strict summary: an invalid card never
     reaches the write path, but the summary must not throw.)
  6. Audit `next` literal at `:1293`: add `temperature: nextCard.temperature ?? null`
     after `reasoningEffort`.
  7. Export nothing new (tests use `parseRoleCard` / `applyCardSettings`).
- **Must NOT do:** do not add `temperature` to any `craft/` card; do not change
  the `disabled`/`fallback` logic; do not reorder existing keys in summaries
  — only insert the new key after `reasoningEffort`.
- **Pinned shapes this task changes and MUST re-pin (each read this turn):**
  - `scripts/test.mjs:6012` — `record.previous` must deep-equal
    `{ provider: null, model: null, reasoningEffort: null, temperature: null, fallback: null, disabled: false }`.
  - `scripts/test.mjs:6013` — `record.next` must deep-equal
    `{ provider: EXAMPLE_HUB, model: 'flash-a', reasoningEffort: 'high', temperature: null, fallback: null, disabled: false }`.
  - `scripts/test.mjs:6028` — the second record's `next` must deep-equal
    `{ provider: EXAMPLE_HUB, model: 'flash-a', reasoningEffort: 'high', temperature: null, fallback: null, disabled: true }`.
  (In all three, `temperature: null` is inserted right after `reasoningEffort`;
  the audited save at `:6003` sends no temperature, so the value is `null`.)
- **Tests to add (unit, near the existing `applyCardSettings` tests ~`:540-560`):**
  - parse accepts `temperature: 0.3`, `0`, `2`, `0.25`; card carries the number.
  - parse rejects `temperature: "0.3"`, `true`, `temperature:` (null),
    `.nan`, `.inf`, `-.inf`, `-0.1`, `2.1` — each throws matching
    `/frontmatter temperature must be a finite number from 0 to 2/`.
  - `applyCardSettings(card, { temperature: 0.7 })` writes the key and keeps
    comments + body (reuse the LF_CARD round-trip pattern at `:419-424`).
  - `applyCardSettings(withTemp, { temperature: null })` deletes the key.
  - SURVIVAL: `applyRouteToCard(cardWithTemp, {provider, model})` keeps
    `temperature`; `applyRouteToCard(routedWithTemp, null)` keeps
    `temperature` AND still deletes effort keys (M2).
  - `applyCardSettings` rejects `{ temperature: 2.5 }`, `{ temperature: 'x' }`, `{ temperature: NaN }`.
  - Roles summary through the GET route: a card with `temperature: 0.4` lists
    `temperature: 0.4`; a card without it lists `temperature: null`.
  - Audit carries temperature end to end (HTTP, through `withMockHost`): a
    save that sets `temperature: 0.6` records `previous.temperature === null`
    and `next.temperature === 0.6`; the clearing save records
    `previous.temperature === 0.6` and `next.temperature === null`.
  - **N2 guard (new, both card sets):** in `validateCraftCard` (`:341-357`)
    add `assert.equal(card.meta.temperature, undefined, \`craft/agents/${role}.md must not emit temperature\`)`.
    Because `validateCraftParity` (`:359-371`) runs `validateCraftCard` for
    the `craft/agents/*` sources AND asserts the mirror's frontmatter, also
    add the same assertion for the `craft/skills/dev-flow/agents/${role}.md`
    mirror next to `:366-367`. Both loops must fail if anyone later adds the
    key to a shipped card.
- **Verify:** `node scripts/test.mjs` → ALL TESTS PASSED; grep the output for
  the new labels. Log the new test labels + final summary line in
  `.devflow/evidence/role-temperature/t1-card.md`.

### T2 — API: accept `temperature` on the route handler (+ HTTP tests)

- **Parallelizable:** NO (depends on T1).
- **Write Scope:** `index.js` (route handler region `:1052-1337` and
  `ROUTE_BODY_FIELDS` `:19`), `scripts/test.mjs` (HTTP tests),
  `.devflow/evidence/role-temperature/t2-api.md`.
- **References (verified):** `index.js:19` allow-list; `:1072-1073` unknown
  field → 400; `:1076` destructuring; `:1098-1101` effort validation (style to
  mirror); `:1116-1123` "at least one field"; `:1155-1163` strict parse;
  `:1217-1222` patch build; `:1224-1231` apply + reparse; `:1236-1250`
  unchanged branch; `:1289-1295` audit record. Existing HTTP test style:
  `scripts/test.mjs:990`, `:1048` (POST bodies via `call(route, { method: 'POST', body })`).
- **What to do:**
  1. `ROUTE_BODY_FIELDS` → add `'temperature'` (keep the Set on one line).
  2. Destructure `temperature` at `:1076`.
  3. Validation block, placed right after the effort block (`:1101`):
     `const hasTemperature = temperature !== undefined;`
     `if (hasTemperature && temperature !== null && (typeof temperature !== 'number' || !Number.isFinite(temperature) || temperature < 0 || temperature > 2))`
     → `400 { ok: false, error: 'temperature must be null or a finite number from 0 to 2' }`.
  4. "At least one field": add `&& !hasTemperature` to the condition at `:1121`
     and extend the message to `…, reasoningEffort, temperature, or fallback) must be provided`.
  5. Patch build (`:1217-1222`): add
     `...(hasTemperature ? { temperature } : {})` (value is `null` or a valid number).
  6. Nothing else: no catalog branch, no effort coupling. Temperature may be
     sent together with a route reset (`temperature` is NOT effort).
  7. Strict-parse note: `:1158-1160` skips the full role-card parse when the
     request resets the route or sets an effort. That skip exists so a card
     with an invalid EFFORT can still be reset. A card with an invalid
     `temperature` must also remain reset-able: leave `:1158` as is (a
     temperature-only POST on a card with a broken effort still parses fully
     and fails 400, exactly like a fallback-only POST does today — existing
     behaviour, unchanged).
- **Must NOT do:** do not call `modelCatalog`/`resolveModelEfforts` for
  temperature; do not add a 409 path for temperature; do not alter the
  `expectedMtimeMs` guard.
- **Tests to add (HTTP, via `withMockHost`, temp agents home with one card):**
  - `POST { id, temperature: 0.3 }` → 200, `role.temperature === 0.3`, card text
    contains `temperature: 0.3`, audit record `next.temperature === 0.3` and
    `previous.temperature === null`.
  - `POST { id, temperature: null }` on a card with `temperature: 0.3` → 200,
    key removed, audit `next.temperature === null`.
  - `POST { id, temperature: 0.25 }` → 200 (more than one decimal is valid).
  - Boundaries: `0` → 200; `2` → 200; `-0.1`, `2.1`, `"0.5"` (string), `true`
    → 400 with the exact message; the card on disk is byte-identical to before.
  - Temperature-only POST counts as "at least one field" (no 400 from `:1121`).
  - `POST { id, provider: null, model: null, temperature: 0.6 }` (reset +
    temperature) → 200, card has `model: inherit` and `temperature: 0.6`.
  - Unchanged: posting the current temperature → `{ ok: true, unchanged: true }`,
    no audit line appended.
  - Read-only mode: `DSH_ORCHESTRATOR_READONLY=1` + temperature POST → 403
    (existing gate, prove it holds for the new field).
  - No catalog call: with `llm` mock whose `listProviders` throws if called,
    a temperature-only POST still returns 200.
- **Verify:** `node scripts/test.mjs` → ALL TESTS PASSED. Evidence:
  `.devflow/evidence/role-temperature/t2-api.md`.

### T3 — Runtime hook: role temperature on `agent/request` (+ waterfall tests)

- **Parallelizable:** NO (depends on T2; owns `index.js` + `scripts/test.mjs`).
- **Write Scope:** `index.js` (new module-level helpers + the listener block
  next to `:1339-1358`), `scripts/test.mjs` (`withMockHost` `ctx.get` +
  new tests), `.devflow/evidence/role-temperature/t3-hook.md`.
- **References — repo (verified):** `index.js:59-61` `isEntryName`;
  `:63-78` `cardPathOf`; `:342-365` `parseRoleCard`; `:739-750` `apply` locals
  (`cardsDir`, `getService`); `:800` non-strict read in the roles list;
  `:1339-1358` existing `agent/created` listener and warn pattern; `:1372`
  exports (unchanged — test through the listener). `scripts/test.mjs:270-317`
  `withMockHost` (`ctx.get` answers only `llm`, `agentTeams`,
  `agentDefaultModel` at `:276-281`; `emit` awaits listeners in order and
  DISCARDS return values `:297-299`); `:1299-1358` the existing listener test
  (`:1316-1317` emits `agent/created` with `{}` and with a stub agent that has
  NO `id` and NO `inbox` — the new listener MUST tolerate both);
  `:1363-1370` the `console.warn` capture pattern to reuse; `:15` `utimesSync`.
- **References — DSH 0.2.2-rc.5 (package-relative; read-only evidence):**
  `dsh-agent/src/runtime-types.ts:190-204` (`Agent.id`, `session`, `inbox`),
  `:74-79` (`Inbox.nextTurn/nextStep`), `:291-300` (`agent/created` serial,
  `agent/disposed` emit), `:352-374` (`agent/request` waterfall: call `next()`
  for the default config; a listener may adjust controls but MUST keep
  provider/model/reasoningEffort; the event is `@deprecated` — see §7 R1);
  `dsh-agent-loop/src/agent.ts:619-659` `prepareRequest` (throws at `:641-646`
  if provider/model/reasoningEffort change), `:662-749` `buildRequest`
  (`request/header` with `reason: 'change'` when the canonical header
  differs); `dsh-agent-loop/src/agent.ts:289-298` `preStep` claims the inbox
  (`:293`) BEFORE `step()` runs `prepareRequest` (`:451`), and messages become
  `user/message` events only afterwards (`:469-480`);
  `dsh-agent-loop/src/inbox.ts:108-113` `claim`, `:186-231` `mutate` (insert
  is appended as `agent/inbox/spliced` with `data.inserted` at `:215-223`);
  `dsh-llm/src/call-config.ts:15-34, 67-77` (`LlmCallControls.temperature`,
  `callConfigEquals` compares temperature);
  `dsh-session-query/src/observation.ts:17-49` (`SessionObservation.events`
  `:24-29`, `inheritedEventCount` `:22-23`, `[Symbol.dispose]`, `projectionMode: 'none'`),
  `dsh-session-query/src/index.ts:140` (`observeSession(sessionId, options)`);
  service name `sessionQuery` (`dsh-session-query/src/index.ts:87,106`);
  `dsh-session/src/index.ts:776-779` (`ownEvents()` = the non-inherited tail);
  `dsh-scope/src/index.ts:170-185` (untagged listener contexts are admitted
  globally).
- **What to do (in `index.js`):**
  1. Module level, near `readOnlyMode`: `const ROLE_BINDING_KIND = 'agent-role-child-binding';`
     (the warn budget is not a constant — it is enforced by the `warned*` sets
     of the hook factory below). Add:
     - `function roleBindingOf(message)` → returns the `roleId` string when
       `message?.source?.kind === ROLE_BINDING_KIND` and
       `isEntryName(message.source?.binding?.roleId)`, else `null`. Defensive
       against non-object input.
     - `function ownEventWindow(observation)` → implements the inherited-cut
       table of §2.3: returns `{ ok: true, events }` with
       `events = events.slice(inheritedEventCount)` (count `undefined` → `0`),
       or `{ ok: false }` when `events` is not an array or the count is not a
       non-negative safe integer `<= events.length`.
     - `function roleIdsFromEvents(events)` → collects the SET of distinct
       valid `roleId` values: for `event.type === 'user/message'` test
       `roleBindingOf(event.data)`; for `event.type === 'agent/inbox/spliced'`
       test each `event.data?.inserted[]` (only when it is an array). Guard
       `Array.isArray(events)`; never dereference untrusted shapes without
       optional chaining. Returns an array of distinct ids in first-seen order.
     - `function roleIdsFromInbox(agent)` → same collector over
       `[...(agent.inbox?.nextTurn ?? []), ...(agent.inbox?.nextStep ?? [])]`,
       each list only when it is an array.
     - `function createRoleTemperatureHook({ cardsDir, getService })` returning
       `{ onAgentCreated, onAgentDisposed, onAgentRequest }` — three listener
       functions with the exact signatures below. Keep the per-`apply()` state
       INSIDE this factory (one hook per `apply`, so tests and HMR never share
       state):
       - `agentRoles = new Map()` (agent id → the state union of §2.3),
       - `roleTemperature = new Map()` (roleId → `{ mtimeMs, size, temperature }`),
       - `warnedAgents = new Set()`, `warnedRoles = new Set()`.
     - `onAgentCreated = async ({ agent } = {}) => {}` — must never throw and
       never resolve. It only pre-classifies: roots are never scanned, a
       subagent-origin agent is registered as unresolved. Body:
       ```
       const id = agent?.id;
       if (typeof id !== 'string' || id === '') return;   // test stubs: never cached
       if (agentRoles.has(id)) return;                      // never overwrite a resolution
       const origin = agent?.session?.header?.origin;
       agentRoles.set(id, origin === 'subagent' ? { state: 'unresolved' } : { state: 'none' });
       ```
       It reads only plain properties behind optional chaining, so a malformed
       payload cannot throw; wrap it in the listener's `try/catch` anyway and
       let the catch return silently WITH a one-line *why* comment:
       classification is best-effort by design, an unclassified agent is
       simply resolved lazily on its first request, and a warn here would spend
       the per-agent warn budget on a harmless condition.
     - `onAgentDisposed = ({ agent } = {}) => { const id = agent?.id; if (typeof id === 'string') { agentRoles.delete(id); warnedAgents.delete(id); } }`
       (role temperature entries are keyed by role and shared across agents;
       they are bounded by the number of role cards — never pruned, that is
       intentional and documented).
     - `resolveRoleId(agent, signal)` — async, returns one of
       `{ kind: 'role', roleId }`, `{ kind: 'none' }`, `{ kind: 'unresolved', warn: boolean }`:
       ```
       const inboxIds = roleIdsFromInbox(agent);
       const sessionQuery = getService('sessionQuery');
       if (sessionQuery === null || typeof sessionQuery !== 'object' || typeof sessionQuery.observeSession !== 'function') {
         return inboxIds.length === 1 ? { kind: 'role', roleId: inboxIds[0] } : { kind: 'unresolved', warn: false };
       }
       let observation;
       try {
         observation = await sessionQuery.observeSession(agent.session?.id ?? agent.id, { projectionMode: 'none', ...(signal === undefined ? {} : { signal }) });
       } catch (error) {
         return { kind: 'unresolved', warn: true, error };
       }
       try {
         const window = ownEventWindow(observation);
         if (!window.ok) return { kind: 'unresolved', warn: false };
         const ownIds = roleIdsFromEvents(window.events);
         if (ownIds.length === 1) return { kind: 'role', roleId: ownIds[0] };
         if (ownIds.length > 1) return { kind: 'none', warn: true };     // several distinct: never guess
         if (inboxIds.length === 1) return { kind: 'role', roleId: inboxIds[0] };
         if (window.events.length === 0 && inboxIds.length === 0) return { kind: 'unresolved', warn: false };
         return { kind: 'none', warn: false };
       } finally {
         try { observation[Symbol.dispose]?.(); } catch { /* disposal is best-effort; a rejecting disposer must not mask the result */ }
       }
       ```
       (The `finally` comment is a *why* comment and is the only tolerated
       empty catch; record it in the evidence file.)
     - `onAgentRequest = async ({ agent, signal } = {}, next) => { … }` per §2.3:
       ```
       const config = await next();                        // ALWAYS first
       try {
         const id = agent?.id;
         if (typeof id !== 'string' || id === '') return config;
         let entry = agentRoles.get(id) ?? { state: 'unresolved' };
         if (entry.state === 'unresolved') {
           const outcome = await resolveRoleId(agent, signal);
           if (outcome.warn && !warnedAgents.has(id)) { warnedAgents.add(id); console.warn(redactText(`${name}: applying the role temperature failed:`), safeErrorText(outcome.error ?? new Error('several distinct role bindings'))); }
           if (outcome.kind === 'unresolved') return config;      // NOT cached; retried next request
           entry = outcome.kind === 'role' ? { state: 'role', roleId: outcome.roleId } : { state: 'none' };
           agentRoles.set(id, entry);
         }
         if (entry.state === 'none') return config;
         const value = await temperatureOfRole(entry.roleId);
         if (value === null) {
           return Object.hasOwn(config, 'temperature') ? omitTemperature(config) : config;
         }
         return { ...config, temperature: value };
       } catch (error) {
         if (!warnedAgents.has(id)) { warnedAgents.add(id); console.warn(redactText(`${name}: applying the role temperature failed:`), safeErrorText(error)); }
         return config;
       }
       ```
       `temperatureOfRole(roleId)`: `stat` via `cardPathOf(cardsDir(), roleId)`
       inside try (ENOENT/other → warn once per role, return `null`); compare
       `mtimeMs`+`size` with the cache; on change `readFile` + `parseRoleCard`
       (non-strict) → cache `{ mtimeMs, size, temperature: card.temperature ?? null }`;
       a parse error → warn once per role, cache `null` for that mtime/size.
       `omitTemperature(config)`: `const { temperature: _temperature, ...rest } = config; return rest;`
       — the underscore binding is intentional (it names the removed key);
       there is no linter configured, keep the name `_temperature`.
  2. In `apply(ctx)`: after the existing `agent/created` listener block
     (`:1339-1358`), inside the same `typeof ctx.on === 'function'` guard:
     ```
     const hook = createRoleTemperatureHook({ cardsDir, getService });
     ctx.on('agent/created', hook.onAgentCreated);
     ctx.on('agent/disposed', hook.onAgentDisposed);
     ctx.on('agent/request', hook.onAgentRequest);
     ```
     Keep the team-default listener untouched (N6). Document in a *why*
     comment above the `agent/request` registration: the event is deprecated
     for new listeners in DSH 0.2.2-rc.5 but "other per-request control
     overrides have no replacement API" (`runtime-types.ts:363-366`); the hook
     is fail-open and pinned to the tested DSH version (see §7 R1).
- **What to do (in `scripts/test.mjs`):**
  1. `withMockHost({ …, sessionQuery })`: `ctx.get` adds
     `if (service === 'sessionQuery') return sessionQuery;` (keep the
     existing three answers unchanged).
  2. Shared fixtures for the new tests: `bindingMessage(roleId)` →
     `{ id: 'm-' + roleId, source: { kind: 'agent-role-child-binding', binding: { version: 1, childId: 'child-1', roleId, persona: '…' } } }`;
     `splicedEvent(...inserted)` →
     `{ type: 'agent/inbox/spliced', seq: 0, data: { target: 'next-step', start: 0, inserted } }`;
     `childAgent(inbox)` → `{ id: 'child-1', session: { id: 'child-1', header: { origin: 'subagent' } }, inbox }`;
     an observation factory `obs(events, inheritedEventCount)` returning
     `{ source: 'live', header: {}, inheritedEventCount, events, cursor: events.length - 1, [Symbol.dispose]() { disposed += 1; } }`.
  3. New tests (waterfall style — `const listener = listeners.get('agent/request')[0]`,
     call `await listener({ agent, signal }, async () => config)`; `agent/created`
     and `agent/disposed` via `emit`). Card `repo-scout.md` carries
     `temperature: 0.3` unless stated.
     - **Claim-window regression, LOG-ONLY shape first (the production step-1
       shape):** inbox EMPTY; observation
       `obs([splicedEvent(bindingMessage('repo-scout'))], 0)` with NO
       `user/message` event for the binding; `next()` → `{ provider: 'p', model: 'm' }`.
       Assert on the FIRST request: `Object.hasOwn(out, 'temperature') === true`,
       `out.temperature === 0.3`, `out !== config`, and the mocked events
       contain no `user/message` event whose data is the binding (assert this
       on the fixture array itself so the test cannot silently drift).
     - **Claim-window regression, INBOX shape second:** inbox
       `{ nextTurn: [], nextStep: [bindingMessage('repo-scout')] }`, observation
       `obs([], 0)` → same three assertions on the first request,
       `disposed === 1`.
     - **Inherited-prefix exclusion (fork):** observation
       `obs([splicedEvent(bindingMessage('repo-scout')), { type: 'session/end-seed', seq: 1, data: { inherited: true } }], 2)`
       — the binding sits BEFORE the inherited cut, the own window is EMPTY →
       identity return (`assert.equal(out, config)`). Then the same log with
       `inheritedEventCount: 0` → temperature applied (proves the cut is what
       excludes it, not the seed marker).
     - **Several distinct own bindings:** `obs([splicedEvent(bindingMessage('repo-scout')), splicedEvent(bindingMessage('planner'))], 0)`
       → identity return, exactly ONE warn containing
       `applying the role temperature failed`, and a second request emits no
       further warn (cached `none`).
     - Binding only in session events as a `user/message` (resumed child) → applied.
     - Binding in neither: observation `obs([{ type: 'user/message', seq: 0, data: { id: 'u1', source: { kind: 'user' } } }], 0)`
       → identity; `observeSession` called at most once for that agent across
       two requests (cached `none`).
     - **Unresolved is NOT cached (retry):** first request `obs([], 0)` →
       identity, no warn; second request with
       `obs([splicedEvent(bindingMessage('repo-scout'))], 0)` → temperature
       applied on the SECOND request; `observeSession` called twice.
     - Service absent (`sessionQuery: undefined`) with an empty inbox → identity,
       no warn, and not cached (`observeSession` is not callable, so the
       counter is irrelevant; assert identity only).
     - Untrusted cut: `obs([...binding], -1)`, `obs([...binding], 1.5)`,
       `obs([...binding], 99)` → identity (not applied), no warn.
     - Card WITHOUT `temperature` while `next()` returned `{ provider: 'p', model: 'm', temperature: 0.2 }`
       → `Object.hasOwn(out, 'temperature') === false`, and the original
       config object still has `temperature: 0.2` (not mutated).
     - `next()` config not mutated (deep-equal snapshot before/after) and a
       different object identity is returned when a change is made.
     - `provider`, `model`, `reasoningEffort`, `maxTokens`, `stop` preserved
       exactly on an applied result.
     - Resolver throws: (a) `observeSession` rejects; (b) the card is a
       directory (stat ok, readFile fails); (c) the card is invalid
       (`temperature: "x"`) → in each case exactly ONE `console.warn` (two
       args: the redacted prefix and the redacted error), the joined text
       contains `applying the role temperature failed` and contains no home
       token (reuse the `WIN_HOME_TOKEN`/`POSIX_HOME_TOKEN` assertion style of
       `:6019-6020`); `next()` config returned unchanged; a second identical
       failure emits NO second warn.
     - Observation disposed even when the scan throws mid-way (make
       `events` a getter that throws) — `disposed === 1`, identity returned.
     - Cache: two `agent/request` calls for the same agent → `observeSession`
       called exactly once (counting stub).
     - mtime change: after the first request, rewrite the card with
       `temperature: 0.9` and bump `mtimeMs` (`utimesSync`, `:15`) → second
       request returns `0.9` without restart. Then rewrite WITHOUT the key +
       bump mtime → third request has no own `temperature`.
     - `agent/created` for a root agent (`origin: 'root'`) → the first request
       returns identity and `observeSession` is NEVER called.
     - `agent/created` for a subagent-origin agent creates one entry; several
       requests → at most one resolution.
     - `agent/disposed` prunes: after dispose, a request for the same id
       resolves again (counter increments).
     - Legacy stubs: `emit('agent/created', {})` and
       `emit('agent/created', { agent: { session: { header: { origin: 'subagent' } } }, source: 'startup' })`
       do not throw and create no entry (no string id); `emit('agent/disposed', {})`
       does not throw.
     - Read-only mode on + role card with temperature → still applied (M7).
- **Must NOT do:** do not use `session.snapshotEvents`/`eventAt`/`ownEvents`
  (N7); do not scan the inherited prefix; do not mutate `config`; do not
  `delete config.temperature` in place; do not log the binding message content
  or the card text; do not cache an `unresolved` outcome; do not add a package
  dependency on `@deepseek-ai/dsh-session-query` (the service is fetched by
  name through `ctx.get`, exactly like `agentTeams`).
- **Verify:** `node scripts/test.mjs` → ALL TESTS PASSED with the new labels.
  Evidence: `.devflow/evidence/role-temperature/t3-hook.md` listing each
  scenario and the observed outcome.

### T4 — Client wiring: draft, dirty, save, undo, batch, copy-route, import/export, presets, events (+ VM tests)

- **Parallelizable:** NO (depends on T3; owns `client.js`).
- **Write Scope:** `client.js` (functions named below ONLY — no rendering
  change in this task), `scripts/test.mjs`,
  `.devflow/evidence/role-temperature/t4-client.md`.
- **References (verified):** `client.js:1031-1045` `eventSummaryOf`;
  `:1047-1057` `buildProfileOf`; `:1059-1114` `validateProfileOf`;
  `:1144-1151` `normalizeDraft`; `:1153-1169` `evaluateDraftState`;
  `:1521-1532` `setDraft` (shallow merge — route edits therefore leave the
  temperature draft alone); `:1552-1618` `save` (payload `:1561-1577`, undo
  snapshot `:1586-1597`); `:1620-1626` `undoEntryFor`; `:1627-1670` `undo`
  (payload `:1635-1643`); `:1672-1734` `runBatch` (target compare `:1674-1678`,
  payload `:1687-1693`); `:1736-1750` `batchSourceOf`; `:1752-1830`
  `runImport` (payload `:1784-1791`); `:1832-1841` `presetDocOf`;
  `:2164-2179` `copyRouteSelect` (source draft at `:2173`, patch at `:2174`);
  `:2450` and `:2463-2469` the batch button (`disabled` expression at `:2466`).
- **What to do:** implement §2.5 exactly:
  1. `normalizeDraft`: add
     `temperature: role.temperature == null ? '' : String(role.temperature)`
     — the role summary carries a number or `null`; the draft stores the
     STRING form. Add the module-level pure helper `parseTemperature(text)`
     (contract in §2.5).
  2. `evaluateDraftState`: add `temperatureDirty`, compute
     `temperatureValid = parseTemperature(draft.temperature) !== undefined`,
     fold into `dirty` and `complete`; return both new fields.
  3. `save`: after the effort payload line, add
     `if (state.temperatureDirty) payload.temperature = parseTemperature(draft.temperature);`
     and add `temperature: base.temperature === '' ? null : Number(base.temperature)`
     to the undo `summary`.
  4. `undo` payload: add `temperature: entry.summary.temperature` (ALWAYS sent).
  5. `copyRouteSelect.onChange` (`:2174`): add `temperature: from.temperature`
     to the `setDraft` patch (source draft value, saved or unsaved).
  6. `batchSourceOf` (`:1741`): selection becomes
     `(state.routeDirty || state.effortDirty || state.temperatureDirty) && draft.provider !== '' && draft.model !== ''`,
     and the returned target gains `temperature: draft.temperature` (always).
  7. `runBatch`: the per-target payload adds
     `if (batchTarget.temperature !== normalizeDraft(role).temperature) payload.temperature = parseTemperature(batchTarget.temperature);`
     The target-selection compare at `:1677` stays provider/model/effort only.
     Do NOT edit the batch button's `disabled` expression (`:2466`); it
     derives from `batchSourceOf`.
  8. `buildProfileOf`: add `temperature: role.temperature ?? null`.
  9. `validateProfileOf`: `value.temperature === undefined` → omit; `null` →
     `null`; `typeof === 'number' && Number.isFinite && 0..2` → the number;
     else `{ ok: false, detail: \`${id}: temperature must be null or a number from 0 to 2\` }`.
     Push `temperature` into `entries[]` as `undefined | null | number`.
  10. `runImport` payload: `...(entry.temperature === undefined ? {} : { temperature: entry.temperature })`.
  11. `presetDocOf`: add `temperature: null`.
  12. `eventSummaryOf`: implement the frozen table of §2.5 exactly.
- **Must NOT do:** do not render anything yet (T5); do not change the
  `effortHint` logic; do not send `temperature` on a save when it is not
  dirty; do not edit the batch button's `disabled` expression.
- **Pinned bodies this task changes and MUST re-pin (each read this turn):**
  - `scripts/test.mjs:5265` — the zeta-custom undo POST. New expected object:
    `{ id: 'zeta-custom', expectedMtimeMs: 3010, provider: null, model: null, disabled: false, reasoningEffort: null, temperature: null, fallback: null }`
    (key order follows the client object literal: provider, model, disabled,
    reasoningEffort, temperature, fallback).
  - `scripts/test.mjs:5288` — the planner undo POST. New expected object:
    `{ id: 'planner', expectedMtimeMs: 1010, provider: EXAMPLE_HUB, model: 'flash-a', reasoningEffort: null, temperature: null, fallback: null, disabled: false }`
    (deepEqual ignores key order; keep the literal in the same style as today).
  - No preset-apply POST body is deep-equal-pinned today (the preset gate at
    `:3982-4013` asserts counts, not bodies), but the new T4 preset test
    asserts `temperature: null` on every preset POST (below).
- **Pinned bodies that stay byte-identical, and why (each verified by reading
  the test and tracing the client path — do not assume):**
  - `:5837-5838` (batch POSTs `{ id, expectedMtimeMs, provider, model }`): the
    existing batch test drives ONLY provider/model on the source card, so the
    source card's SAVED temperature is `''` (`''`) and every target's saved
    temperature is `''` → under the frozen per-target rule (compare against
    the TARGET's own saved value) no `temperature` key is added → the bodies
    stay byte-identical. T4 MUST re-read `:5822-5838` and confirm the source
    card's saved temperature in that fixture is `''` before leaving these two
    pins untouched; if it is not `''`, T4 re-pins them with the exact new
    expected bodies and says so in the evidence file.
  - `:5957` (import POST `{ id, provider, model, reasoningEffort, disabled, expectedMtimeMs }`,
    with `:5958` asserting no `fallback` key): the imported profile entry has
    NO `temperature` key → `undefined` → the POST omits it. Unchanged.
  - The save-POST assertions — the EXHAUSTIVE list of exact-body deep-equals
    on a route POST body, each read and traced this turn:
    unchanged (a save sends `temperature` only when `temperatureDirty`, and
    these drives change only `disabled`/route/effort):
    `:3002`, `:3016`, `:3032`, `:3297`, `:5144`, `:5151`, `:5199`, `:5391`,
    `:5755`, `:5837`, `:5838`, `:5957`.
    re-pinned (this task): `:5265`, `:5288` (undo POSTs — they always send
    `temperature: null` like `reasoningEffort`).
    re-pinned (T1, server-side audit shapes): `:6012`, `:6013`, `:6028`.
    This list is COMPLETE for route-POST body deep-equals; an executor that
    finds another one must add it here with its verdict before editing it.
- **Mock route handlers the new tests drive (finding: each MUST echo
  `temperature` or `normalizeDraft(saved)` resets the draft to `''`):** in
  every mock the new T4 tests use, the saved role becomes
  `temperature: payload.temperature === undefined ? (base.temperature ?? null) : payload.temperature`
  added to the existing `{ ...base, … }` literal. Name the mocks in the
  evidence file. The existing mocks at `:3816`, `:3821`, `:4209`, `:4212`,
  `:5797`, `:5802`, `:5893` are NOT touched by T4 (no T4 test drives a
  temperature save through them); T5 owns adding the echo to the ones ITS
  tests drive (see T5).
- **Tests to add (VM harness, `mountVmClient`, helpers `:2866-2895`):**
  Test split (binding): T4 tests every path reachable through controls that
  already exist; T5 tests what needs the new input (typing, empty, invalid,
  undo of a typed value, batch carrying a typed temperature). Each evidence
  file names the split so nothing is assumed. T4 builds its own mock (the
  pattern of `:5786-5805`, with the temperature echo above).
  - Export profile: click export on roles with and without temperature →
    the `textarea` value (found as the existing export test does) carries
    `temperature: 0.4` for the first and `temperature: null` for the second.
  - Import: (a) `{ version: 1, roles: { planner: { …, temperature: 0.6 } } }`
    → the route POST body has `temperature: 0.6`; (b) `temperature: null` →
    `temperature: null`; (c) key absent → the POST body has NO `temperature`
    key; (d) `temperature: 2.5`, `"0.5"`, `-1` in three separate files →
    each renders the `profile.invalid` notice and issues ZERO route POSTs.
  - Presets: after an applied preset, every `routePostsOf(vm)` body carries
    `temperature: null`.
  - Copy route: copy from a role whose saved `temperature` is `0.3` into
    another card, then press Save on the target card → the POST carries
    `temperature: 0.3` (the copy makes the draft dirty, so Save is enabled).
    Second case: change the SOURCE's draft only through an existing control is
    impossible without the input, so the "unsaved source draft" clause of the
    copy rule is asserted in T5.
  - Events: the events section renders ` · temp 0.4` for a record with a
    route and `next.temperature: 0.4`, and `temperature 0.4` for a record with
    no route and `next.temperature: 0.4`.
  - Batch rule, reachable without the input: mount roles where the SERVER
    summary already carries `temperature: 0.5` for the source card and `null`
    for the target; make the source route-dirty through the provider/model
    selects; apply to phase → under the frozen rule (compare the SOURCE DRAFT
    against each TARGET's own saved value) the source's own target POST
    carries NO `temperature` key (its draft `'0.5'` equals its own saved
    `'0.5'`), and the OTHER target, whose saved temperature is `''`, receives
    `temperature: 0.5`. The batch button is enabled by the route-dirty source
    (existing behaviour).
  - Batch selection by temperature alone is asserted in T5 (needs the input).
- **Verify:** `node scripts/test.mjs` → ALL TESTS PASSED. Evidence:
  `.devflow/evidence/role-temperature/t4-client.md`.

### T5 — Panel field (both densities) + legend + i18n + gate drives + byte re-pin

- **Parallelizable:** NO (depends on T4).
- **Write Scope:** `client.js` (render code + `PANEL_DICTS`),
  `locale/en.json`, `locale/pt-BR.json`, `locale/zh.json`, `scripts/test.mjs`
  (`PANEL_KEYS`, the i18n gate drive and its mocks, new VM tests, the byte-pin
  literals enumerated below, and the field-help count pin at `:5588`),
  `.devflow/evidence/role-temperature/t5-panel.md`.
- **References (verified):** `client.js:35-621` `PANEL_DICTS` (keys `en`,
  `'pt-br'`, `zh`; `PANEL_DICTS.pt` mirrors `'pt-br'` at `:622`); `:1978-1981`
  `renderField`; `:2014-2238` `renderCard` (`effortSelect` `:2087-2108`;
  compact row `:2188-2208`; comfortable fields `:2225-2230`; `copyRouteSelect`
  `:2164-2179`; `compactControlStyle` `:2048`); legend `:2343-2353`; density
  select `:2425-2427` (option values `comfortable` / `compact`);
  `locale/en.json` top-level `meta`/`panel`/`roles` (193 panel keys);
  `scripts/test.mjs:3339+` `PANEL_KEYS`; `:3649-3671` locale parity (key set
  must EQUAL `PANEL_KEYS`, values non-empty strings); `:3673-3730` embedded
  dicts must deep-equal the JSON panel sections (`pt` = `pt-BR`); `:3732-4525`
  i18n structural gate — `scanTree` `:3778-3792` checks strings and the props
  `aria-label`, `title`, `placeholder`; `allowedData` whitelist `:3746-3767`;
  sentinel bind ignores params `:2680-2681`; first settled tree `:3837-3838`;
  support CTA click `:3842`; final assertion `:4523-4524` EVERY panel key must
  be observed (no exemption list); gate mocks `:3811-3822` (`:3816`, `:3821`)
  and `:4204-4213` (`:4209`, `:4212`).
- **What to do:**
  1. `client.js` `PANEL_DICTS`: add the five keys of §2.4 to `en`, `'pt-br'`
     and `zh` at the same relative position (after `field.fallbackModelAria`
     for the three `field.*` keys; after `legend.effortText` for the two
     `legend.*` keys; after `card.noFallback` for `card.temperatureTag`).
  2. `locale/*.json`: same keys, same texts, same relative positions (the
     embedded dicts and the JSON must stay deep-equal; key ORDER is not
     compared but keep it aligned for reviewability).
  3. `renderCard`: build ONE control used by both densities (no placeholder:
     the help text under the field explains that empty means the provider
     default, and the control carries a `title` tooltip):
     ```
     const temperatureInput = h('input', {
       type: 'number', min: 0, max: 2, step: 0.1, inputMode: 'decimal',
       value: draft.temperature,
       disabled: busy || readonlyMode,
       'aria-label': t('field.temperatureAria', { name: role.name }),
       title: t('field.temperatureHelp'),
       onChange: (event) => setDraft(role.id, { temperature: event.target.value }),
       style: compact ? compactControlStyle : controlStyle
     });
     ```
     Do NOT add `disabled` when the route is inherit (decision #1). The
     `title` is the compact row's tooltip; in comfortable density the help
     line shows the same translated string, which the gate accepts.
  4. Comfortable density: add
     `renderField(t('field.temperature'), t('field.temperatureHelp'), temperatureInput)`
     after the effort field (`:2228`).
     **This adds a FIFTH field-help node to every comfortable card**, so the
     existing assertion `scripts/test.mjs:5588`
     (`fieldHelpOf(cardOf(tree, 'planner')).length === 4` — "comfortable cards
     keep the four field help nodes") MUST be re-pinned to `5` and its message
     updated to name the temperature help node. `fieldHelpOf` (`:2891`) matches
     `fontSize === 11 && marginTop === 4`, i.e. exactly the `fieldHelpStyle`
     (`client.js:936`) that `renderField` (`:1978-1981`) emits once per call —
     so the count equals the number of `renderField` calls: four today
     (`client.js:2226-2229`: provider, model, effort, fallback), five after
     this change. `:5588` is in T5's write scope.
  5. Compact density: insert `temperatureInput` after `effortSelect` (`:2203`);
     when `draft.temperature !== ''` also render a small badge
     `h('span', { title: t('field.temperatureHelp'), style: statusBadgeStyle({ background: '#38bdf81f' }) }, t('card.temperatureTag', { value: draft.temperature }))`
     next to the other badges (before `sealDot`).
  6. Legend: add
     `h('div', {}, h('span', { style: legendTermStyle }, t('legend.temperature')), t('legend.temperatureText'))`
     after the effort line (`:2348`).
  7. `scripts/test.mjs` `PANEL_KEYS`: add the five keys (same relative order).
  8. **Mock route handlers T5's tests drive MUST echo `temperature` (finding:
     otherwise `normalizeDraft(saved)` resets the draft to `''` and the
     field-level tests cannot pass):** in the gate handler (`:3816`, `:3821`)
     and the batch-gate handler (`:4209`, `:4212`), and in every new mock T5
     adds, the saved role literal gains
     `temperature: payload.temperature === undefined ? (base.temperature ?? null) : payload.temperature`.
     The other existing mocks (`:5797`, `:5802`, `:5893`) stay untouched
     unless a new T5 test drives them — if it does, apply the same echo and
     name it in the evidence file.
  9. **Gate drive (mandatory — the gate has no exemption list; every new key
     must be OBSERVED in a driven state):**
     - Observed without extra work: the first `scanTree(tree1)` (`:3838`,
       comfortable density, legend open by default) already sees
       `field.temperature`, `field.temperatureHelp`, `field.temperatureAria`
       on every card and `legend.temperature`, `legend.temperatureText` in the
       legend.
     - `card.temperatureTag` renders only in compact density with a non-empty
       draft, so add ONE drive to the gate **immediately AFTER `:3838` and
       BEFORE the support-CTA lookup at `:3839`** (that order is required:
       the drive must run on the first settled tree and must hand back a
       settled tree so the support CTA lookup and every later step are
       unaffected):
       1. `const gateTemperatureInput = findNodes(cardOf(tree1, 'planner'), (n) => n.type === 'input' && n.props.type === 'number' && n.props['aria-label'] === '⟦field.temperatureAria⟧')[0]`
          and assert it exists (the sentinel bind ignores params, `:2680-2681`,
          so the lookup must be scoped to the planner card).
       2. `gateTemperatureInput.props.onChange({ target: { value: '0.4' } })`.
       3. `tree1 = app1.renderCycle();` then switch density to compact via the
          `⟦density.aria⟧` select (`onChange({ target: { value: 'compact' } })`).
       4. `tree1 = app1.renderCycle(); scanTree(tree1);` and assert the text
          contains `⟦card.temperatureTag⟧`.
       5. Reset: switch density back to `comfortable`, set the planner input
          back to `''`, `tree1 = await app1.settle(); scanTree(tree1);`.
     - `allowedData` needs NO new entry: `scanTree` inspects only the props
       `aria-label`, `title`, `placeholder` plus text children; the input's
       `value` prop is not inspected, and every string the new UI renders goes
       through `t`. If the gate nevertheless reports a raw string, the
       implementation is wrong (a literal leaked into a scanned prop) — fix
       the implementation, never the whitelist.
     - **Explicit Verify for the drive (all three must hold after step 5):**
       (i) the planner card is clean — its name no longer carries the
       `⟦card.dirtySuffix⟧` text and `saveOf(cardOf(tree1, 'planner')).props.disabled === true`
       (`evaluateDraftState` reports `dirty === false`); (ii) the density
       select's `value` prop is `'comfortable'` again; (iii) the gate test
       still ends with `missingKeys` deep-equal `[]` (`:4523-4524`) and the
       whole suite is green.
  10. New VM tests (field-level, the T4 split; own mock with the echo):
      typing `0.7` enables Save and the POST carries `temperature: 0.7`;
      typing `2.1` or `abc` keeps Save disabled and issues no POST; clearing
      to `''` on a role with `0.4` posts `temperature: null`; undo after a
      temperature-only save posts `temperature: <previous>`; a temperature-only
      change on an INHERIT role saves fine (control enabled); read-only mode
      disables the input; copy-route copies an UNSAVED source temperature and
      Save on the target posts it; batch from a card whose draft has ONLY a
      dirty temperature (provider/model already set) enables the batch button
      and carries the temperature to the targets; comfortable AND compact
      densities both render the input with `min`/`max`/`step` props `0`/`2`/`0.1`.
  11. **Byte budget — ALL literals that pin the numbers (enumerate and update
      together; none may be missed):**
      - `:39` — `const CLIENT_BYTE_CEILING = 172032;`
      - `:6873` — the TEST NAME string contains `172032`
      - `:6875` — `assert.equal(size, 164110, …)` (the measured size, twice in
        the line: expected value and message)
      - `:6876` — `assert.equal(CLIENT_BYTE_CEILING, 172032, …)` plus the
        `(168 KiB)` text in its message
      - `:6877` — `assert.equal(CLIENT_BYTE_CEILING - size, 7922, …)` (headroom,
        twice in the line)
      - `:6878` — the final assertion message contains `(168 KiB)`
      - `:7000` — `testerText.includes('172032')`
      Procedure: measure `size = (Get-Item client.js).Length` after the
      change.
      - If `size <= 172032`: the ceiling does NOT move; update ONLY `:6875`
        (size) and `:6877` (headroom `= 172032 - size`), in both places on
        each line.
      - If `size > 172032`: `ceiling = next multiple of 4096 >= size + 1024`;
        `KiB = ceiling / 1024`; update `:39`, the name at `:6873`, `:6876`
        (number AND KiB text), `:6877` (`ceiling - size`), the message at
        `:6878` (KiB text) and the string at `:7000` (the new ceiling as a
        decimal string). Record the arithmetic in the evidence file and add
        the CHANGELOG line in T6 (decision #4).
      Prefer fitting: keep strings short, no new helper abstractions.
- **Must NOT do:** no slider/preset chips (N5); do not add `disabled` for
  inherit routes; do not locale-format the number; do not put the number in a
  scanned prop as a raw string; do not rename existing keys; do not leave any
  byte-pin literal stale.
- **Verify:** `node scripts/test.mjs` → ALL TESTS PASSED (locale parity,
  embedded-dict sync, i18n gate incl. the three drive checks, byte pin).
  `node scripts/docs-parity.mjs` unaffected (no README change here). Evidence:
  measured byte count before/after, headroom, whether the ceiling moved, the
  list of mocks given the echo, and the three drive checks — in
  `.devflow/evidence/role-temperature/t5-panel.md`.

### T6 — Docs, CHANGELOG, package description (+ docs tests)

- **Parallelizable:** NO (depends on T5 for the final byte numbers and final
  line anchors).
- **Write Scope:** `docs/role-card.md`, `docs/api.md`, `docs/architecture.md`,
  `docs/troubleshooting.md`, `docs/recipes.md`, `docs/glossary.md`,
  `README.md`, `README.pt-BR.md`, `README.zh-CN.md`, `CHANGELOG.md`,
  `package.json` (`description` only), `CONTRIBUTING.md` (only if it
  enumerates panel fields or API fields), `scripts/test.mjs` (the docs
  anchors/sections test `:6949-6981`),
  `.devflow/evidence/role-temperature/t6-docs.md`.
- **References (verified):** `docs/role-card.md:11-19` fields table, `:31-37`
  rules, headings at `:9`, `:31`, `:41`, `:49`; `docs/api.md:22-65` GET roles,
  `:135-178` POST route, `:180-211` events; `docs/architecture.md:9-11` trust
  boundary (read-only), `:18-19` accepted body set, `:43-47` audit trail,
  `:49-61` route surface; `docs/troubleshooting.md:9-22` save table,
  `:26-37` batch/profile table, `:41-47` gates table; `docs/recipes.md`;
  `README.md:81-89` controls table; `CHANGELOG.md:12` `## [Unreleased]`
  (currently empty; precedent lines `:18-27`); `package.json:6` description;
  `scripts/test.mjs:6949-6981` the docs test: `docAnchors` per file,
  `docSections` per file, `normalize()` at `:6966` (lower-cases and maps `-`
  and `_` to a space), heading extraction at `:6977` and the EXACT-string
  membership check at `:6978-6980` (`headings.includes(section)`).
  NOTE: many existing `Source:` line anchors in the docs are already stale
  relative to HEAD. Do NOT rewrite unrelated anchors (surgical diff); every
  anchor you ADD must be verified against the final file in this task.
- **What to do:**
  1. `docs/role-card.md`: add a `temperature` row to the fields table (type
     `number`, range, canonical form, "survives route reset and change;
     only `temperature: null` in the API clears it"); add a **Temperature key**
     bullet to "Field rules"; in "Strict parsing and limits" one sentence that
     a string/boolean/null/non-finite/out-of-range value makes the card invalid.
  2. `docs/api.md`: GET roles example + field table gain `temperature`; POST
     route request table gains the `temperature` row (type `number or null`),
     the example bodies gain `"temperature": null`, the 400 row mentions the
     range; events examples gain `temperature` in `previous`/`next`; the
     "at least one of" sentence lists `temperature`.
  3. `docs/architecture.md`: step 2 accepted set and step 3 validation mention
     `temperature`; the audit trail record shape gains `temperature`; add the
     section `## Role temperature at request time` — this EXACT heading string
     is mandatory (the docs test compares heading strings exactly, `:6977-6980`).
     It describes: the hook; the binding message contract; the OWN-EVENT
     WINDOW rule (only the events after `inheritedEventCount`, so a forked
     child never inherits its parent's binding); the resolution outcomes
     (role / none / unresolved-not-cached); the behavior table (compact copy of
     §2.3); fail-open; the caches and the `agent/disposed` pruning; read-only
     semantics (M7); and the dependency on the deprecated `agent/request`
     event with the tested DSH version (§7 R1). Precedence note (from the
     brief): "the role card wins while a temperature is declared; otherwise
     the request's own value passes through untouched."
  4. `docs/troubleshooting.md`: add rows — "400 `temperature must be null or a
     finite number from 0 to 2`" (API) and "the card appears in `invalid[]`
     with a temperature error" (card), and in the second table "Role
     temperature is not applied" (causes: the role child was not dispatched
     through the role tool, no `subagent_role` provider plugin, the harness
     version does not emit `agent/request`, provider rejects temperature →
     request error) and "Provider rejects the temperature" (request failure;
     clear the role temperature).
  5. `docs/recipes.md`: one short paragraph + one YAML block showing
     `temperature: 0.3` on an inherit card (the three existing recipes must
     keep their headings).
  6. `docs/glossary.md`: add `temperature` to the localized-terms list.
  7. Three READMEs: add ONE table row `| **Temperature** | … |` to the
     controls table (`README.md:81-89`) in all three languages at the same
     position (parity: same row count); add ONE short paragraph after the
     table about temperature on inherit routes and when it applies. Keep
     heading count, table-row counts and fence counts identical across the
     three files.
  8. `CHANGELOG.md` under `## [Unreleased]`: add `### Added` with one bullet
     for the feature (card key, API field, panel field, runtime hook) and —
     only if the ceiling moved — `### Changed` with the byte-budget line in
     the established wording (measured size, new ceiling, headroom).
  9. `package.json:6` description: mention temperature (e.g. "…model routing,
     reasoning-effort and temperature overrides…"). Keep it one line AND
     within the 140-character limit the suite enforces
     (`scripts/test.mjs:2558`, `PKG.description.length <= 140`) — the current
     description is 125 characters, so the replacement must be at most 140.
     Verify the length before saving.
  10. `scripts/test.mjs:6949-6981` (the docs test):
      - `docSections['docs/architecture.md']` MUST gain the exact string
        `'## Role temperature at request time'` (unconditional — the heading
        is part of the contract, not conditional on the byte budget).
      - `docAnchors['docs/role-card.md']` gains `'temperature'` and
        `docAnchors['docs/api.md']` gains `'temperature'`. The anchor check
        normalizes with `normalize()` (`:6966`), which lower-cases and turns
        `-`/`_` into spaces, so `'temperature'` matches the word in any
        casing/spelling.
      - `docAnchors['docs/architecture.md']` (`:6954`) MUST gain the
        load-bearing facts of §2.3 as ANCHORS, so the existing suite
        assertion enforces the section's CONTENT and not only its heading:
        `'inheritedEventCount'`, `'unresolved'`, `'agent/request'`,
        `'agent/disposed'`, `'fail-open'`. The anchor check is a plain
        `includes` on the normalized text (`:6973-6976`), so these strings
        must appear in the new section; an empty section cannot pass.
      - Keep every existing anchor and section string untouched.
- **Must NOT do:** do not change `package.json` version/exports/files/scripts;
  do not add a new docs FILE (pack contract); do not alter the four
  role-card headings or any existing heading text; do not make the new
  architecture section conditional.
- **Verify:** `node scripts/test.mjs` (docs parity + anchors + links) and
  `node scripts/docs-parity.mjs` → exit 0 with no findings. Evidence:
  `.devflow/evidence/role-temperature/t6-docs.md` (list of touched sections
  + parity result summary lines; no raw output).

### T7 — Final gates: 3× suite, coverage, parity, pack, live smoke, evidence

- **Parallelizable:** NO (last).
- **Write Scope:** `.devflow/evidence/role-temperature/*` only
  (`verification.md`, `live-smoke.md`, `gate-summary.md`). No source change. If
  a gate fails, STOP and hand the defect back to the owning task (T1–T6) — T7
  never patches code.
- **References (verified):** `package.json:60` (`"test": "node scripts/test.mjs"`);
  `scripts/test.mjs:37-38` coverage floors (statements 0.70, functions 0.60),
  `:91-124` report mode (`--coverage-report --coverage-dir=<dir>`), `:72-75`
  (only `index.js` and `scripts/test.mjs` are counted; `client.js` is
  vm-evaluated → no V8 entry); `.github/workflows/ci.yml:29-38` (run 1, run 2
  anti-flake, coverage emit + report with the coverage dirs under
  `runner.temp`, then `npm pack --dry-run`); `scripts/test.mjs:7003-7025`
  hygiene scan (coverage JSON contains absolute host URLs → the coverage
  directories MUST stay OUTSIDE the checkout); `docs/troubleshooting.md:44-46`.
- **Evidence rule (uniform, applies to every gate and every task):** the
  repository stores ONLY summary lines — test labels with their status, the
  final suite line, the coverage ratio lines, exit codes, and measured
  numbers. NO raw command output, NO stack traces, NO absolute host paths and
  NO environment-specific warnings enter the repo. Raw run logs stay OUTSIDE
  the checkout (a temporary directory) and are deleted after the summary
  lines are extracted.
- **What to do (all commands from the repo root; read every exit code):**
  1. `git status --short` — confirm only the intended files changed.
  2. Suite ×3 consecutively. Each run writes its raw output to a temporary
     file OUTSIDE the checkout; from it extract ONLY the `ok …` / `FAIL …`
     label lines and the final summary line into the evidence file.
     ```
     $raw = Join-Path $env:TEMP 'role-temperature-run.log'
     node scripts/test.mjs *> $raw; $code = $LASTEXITCODE
     Get-Content -LiteralPath $raw | Where-Object { $_ -like 'ok *' -or $_ -like 'FAIL *' -or $_ -like '*TEST(S) FAILED*' -or $_ -like 'ALL TESTS PASSED*' } | Set-Content -LiteralPath .devflow/evidence/role-temperature/gate-summary.md
     ```
     Each of the three runs must end with `ALL TESTS PASSED` and exit code 0.
     Any flake → root-cause fix in the owning task, then restart the count
     from 1 (never mask with retries).
     **Honest-green rule:** a run that still reports the pack failure is NOT
     green and MUST NOT be recorded as green. If T0's fix did not take effect
     on this host, the run is recorded as FAILED with the failing label, the
     gate is reported as not met, and the work is escalated to the Lead (the
     fallback is a host that cannot run the suite, not a redefinition of
     green).
  3. Coverage (directories outside the checkout):
     ```
     $cov = Join-Path $env:TEMP 'role-temperature-coverage'
     $env:NODE_V8_COVERAGE = $cov; node scripts/test.mjs | Out-Null; Remove-Item Env:\NODE_V8_COVERAGE
     node scripts/test.mjs --coverage-report "--coverage-dir=$cov"
     ```
     → `COVERAGE OK` and both ratios at or above the floors; copy ONLY the two
     ratio lines (`statements: …`, `functions: …`) and the `COVERAGE OK` line
     into `verification.md` (the raw JSON never enters the repo, and the
     coverage directory stays outside the checkout).
  4. `node scripts/docs-parity.mjs` → exit 0 with no findings; record the
     result line only.
  5. `npm pack --dry-run --json` → `entryCount` 109, filename
     `dsh-orchestrator-kit-0.4.0.tgz`; record those two values only.
  6. Deterministic preflight (each must print nothing): no deferral markers
     in the changed text files —
     `git diff --name-only | ForEach-Object { Select-String -LiteralPath $_ -Pattern 'TODO|FIXME' -CaseSensitive }`
     (`-CaseSensitive` matters); and the measured byte numbers:
     `(Get-Item client.js).Length` equals the pinned literal in the test.
  7. **LIVE SMOKE (mandatory, human-in-the-loop gate; unit tests cannot
     replace it — see §6).** Execute §6 exactly and record the outcome in
     `live-smoke.md`. A smoke that was not run is reported as NOT RUN, never
     as passed.
  8. Write `.devflow/evidence/role-temperature/verification.md`: a table of
     every gate with its exact command, the observed RESULT (summary lines
     only), the coverage ratios, the byte numbers, the three-run status, the
     pack entry count, and the list of every new test label. The file must
     contain no forbidden token (the suite's hygiene scan covers `.devflow/`).
- **Verify:** every command above with the stated expected output; the
  evidence files exist, contain summary lines only, and contain no forbidden
  token. The final suite run happens AFTER the evidence files are written, so
  the hygiene scan covers them.

## 6. LIVE SMOKE — step-1 proof (human-in-the-loop gate)

Unit tests prove the hook's contract against mocks; only the running app can
prove the real claim window, the real binding message shape and the real
`request/header` event. Steps (Desktop app with this checkout linked as the
plugin, DSH 0.2.2-rc.5):

1. In Settings → Orchestrator, pick a role (e.g. `repo-scout`), type `0.3`
   in Temperature, Save. Confirm the card shows the saved value.
2. In a NEW chat, ask the Lead: "Dispatch `repo-scout` via `subagent_role`
   with the prompt: reply with exactly the single word OK." Do NOT use plain
   `subagent`.
3. Open the child session in the harness UI (the subagent row → open session)
   and open its session log / event view. Find the FIRST `request/header`
   event of the child session. Expected: `header.config.temperature === 0.3`.
   This is the step-1 check — a later header is not sufficient.
4. In the panel, clear the role's Temperature and Save. Dispatch the role
   again in a NEW chat. Expected in the child's first `request/header`:
   `config` has NO `temperature` key. (If the same child session were reused,
   a `reason: 'change'` header without temperature would appear; the fresh
   chat gives the clean first-header form.)
5. Dispatch a plain `subagent` child (no role) in a chat while some role has
   NO temperature set, and separately confirm the ROOT agent's next
   `request/header` carries no `temperature` — expected: neither has a
   `temperature` key, and provider/model/effort are unchanged.
6. Negative provider check (optional, only if a provider known to reject
   temperature is configured): expect a normal request failure and a
   documented troubleshooting path, not a crash.

How to observe honestly: read the child session's `request/header` events in
the harness session view; if the UI cannot show event payloads, the Lead may
read the session store through the harness's own session tooling — but the
observation must be of the persisted `request/header` event, never of the
child's self-report. If it cannot be observed, record NOT RUN with the reason.
It cannot be fully automated from the suite (needs a live model call and the
third-party role tool), hence human-in-the-loop with exact steps.

Record in `.devflow/evidence/role-temperature/live-smoke.md`: for each step
the observed first-header `config` (provider/model/temperature only — no
prompts, no paths), pass/fail, and the harness version.

## 7. Risks & mitigations

| # | Risk | Mitigation |
| --- | --- | --- |
| R1 | `agent/request` is `@deprecated` for new listeners in DSH 0.2.2-rc.5 (`dsh-agent/src/runtime-types.ts:363-366`) but "other per-request control overrides have no replacement API" — a future DSH may remove it | Document the dependency and tested version in `docs/architecture.md`; the hook is fail-open and guarded by `typeof ctx.on === 'function'`; T7's live smoke pins the behavior; a DSH upgrade that drops the event turns the feature into a no-op (never a crash) — troubleshooting row covers it |
| R2 | The claim window: the binding is not a `user/message` yet on step 1 | Resolved by reading `agent/inbox/spliced`.`inserted[]` from the log (durable before the claim) + the live inbox; regression test in T3; step-1 live smoke in §6 |
| R3 | Listener order between two plugins' `agent/created` listeners | Never relied upon: resolution is lazy on first request, after the awaited chain (N8, §1.6) |
| R4 | Provider rejects `temperature` (e.g. a compat switch) | Normal request failure, not a plugin crash; troubleshooting row tells the user to clear the role temperature; the card stays valid |
| R5 | Byte budget: new UI + 15 i18n strings may exceed 7922 bytes | Short strings; one shared control; measure in T5; raise the ceiling by explicit change only if needed (decision #4) with a CHANGELOG line |
| R6 | i18n schema: the parity test and the gate have no exemption list | Five keys render on every card/legend; `card.temperatureTag` gets an explicit compact-density drive; T5 runs the gate before moving on |
| R7 | Profile compatibility: older clients importing new exports and vice versa | `version` stays 1; `temperature` is optional; absent → untouched; invalid → whole file rejected before any write |
| R8 | Stale persisted temperature after the card key is removed | The hook DELETES the key from the returned config when the role has none, so `callConfigEquals` sees a change and one `reason: 'change'` header is logged (H4) |
| R9 | Listener errors or a missing `sessionQuery` backend | Fail open with a budgeted redacted warn; absent service → pass-through without a warn |
| R10 | Unbounded work per request | Per-agent resolution cached (Map pruned on `agent/disposed`); per-role card cached by `mtimeMs`+`size`; roots never scanned |
| R11 | Windows hosts cannot run the pack test (GNU-only `--force-local`) | T0 (approved) auto-detects the tar IMPLEMENTATION and omits the flag for bsdtar; a host that still fails is reported as NOT green, never as a pass; CI is unaffected |
| R12 | The third-party binding message shape changes | The recognizer is narrow (`source.kind` + `binding.roleId`); a mismatch degrades to pass-through; documented as an external contract in `docs/architecture.md` |

## 8. Self-review checklist (planner, verified in the planning turn)

- Every repo path cited exists at HEAD `125e503`; line anchors were read in
  this turn (`index.js` full file, `client.js` `:1-648`, `:1025-1215`,
  `:1516-1857`, `:1970-2365`; `scripts/test.mjs` `:1-150`, `:150-424`,
  `:1290-1364`, `:2622-2896`, `:3336-3375`, `:3644-4013`, `:4100-4199`,
  `:4296-4355`, `:4460-4534`, `:6462-6536`, `:6870-7037`).
- DSH anchors were read in the installed 0.2.2-rc.5 package (read-only).
- Parallel waves: none (single chain) — no write-scope overlap by construction.
- Zero unresolved decision blockers: product decisions are frozen (§0);
  the only scope addition (T0) is human-approved (§1.6-4).
- Every task has runnable Verify criteria (§5).
- Cross-section consistency (revised after the plan-auditor REJECT):
  §2.3 (own-event window, resolution outcomes, behavior table) is the single
  source of truth for the hook; §2.5 (batch / copy-route / events) is the
  single source of truth for the client; T3, T4 and T5 reference those
  sections instead of restating rules, and every rule appears in exactly one
  of them.
- No machine tokens in this file (the suite's hygiene scan covers `.devflow/`).
