# Architecture

The kit is a plugin with two parts: `index.js` registers seven HTTP routes on the host connection and owns all validation and persistence; `client.js` is the settings panel that calls those routes. There is no separate server process and no database — the role cards on disk are the state.

Source: `index.js:581-1100` (route registration entry point), `client.js:9-20` (the seven route constants).

## Trust boundary

Authentication and per-user authorization are not implemented in this plugin. Every handler is registered through `ctx.connection?.fetch?.register`, so the host connection is the trust fence: it decides which callers may reach these paths. The plugin adds one application-level gate, read-only mode, driven by the `DSH_ORCHESTRATOR_READONLY` environment flag. When that flag is `1` or `true`, the write route returns 403 before touching the body; read routes keep working and the roles response reports `readOnly: true`.

Source: `index.js:43-47` (read-only flag), `index.js:603`, `index.js:657`, `index.js:675`, `index.js:707`, `index.js:742`, `index.js:844` (host registration), `index.js:848-850` (write gate).

## The save sequence, in execution order

This is the order the write route actually follows. Steps 10a-10f run inside one `withFileLock` critical section.

1. **Read-only gate.** If read-only mode is on, return 403 with `code: "readonly"`. Nothing else runs.
2. **Body limits and shape.** Reject a declared or measured body above 65536 bytes with 413, a non-JSON body with 400, and a non-object body with 400. Unknown top-level fields are rejected with 400; the accepted set is `id`, `provider`, `model`, `disabled`, `reasoningEffort`, `temperature`, `expectedMtimeMs`, `fallback`.
3. **Field validation.** `id` must be a valid entry name. `provider` and `model` must be supplied together, both non-empty, or both `null` to reset; `disabled` must be a boolean; `reasoningEffort` must be null or a non-empty string; `temperature` must be null or a finite number from 0 to 2 inclusive; `expectedMtimeMs` must be a finite number at least 0. At least one setting must change, and an effort cannot be set while resetting the route. A temperature is never checked against the model catalog or the model resolver.
4. **Path containment, pass one.** Resolve the card path under the roles directory, then verify containment with `realpath` and reject any symbolic link in the path with 400.
5. **Read the card.** `lstat` rejects symbolic links; the file is read as UTF-8. A missing card is 404, an unsafe path is 400, any other read failure is 500.
6. **Modification-time guard.** When `expectedMtimeMs` was supplied and does not equal the card's current `mtimeMs`, return 409. This is the stale-draft guard; no write is attempted.
7. **Strict parse.** The existing frontmatter is parsed in strict mode. If the request does not reset the route or set an effort, the whole card is also parsed as a role card. A strict-mode violation is 400.
8. **Live validation.** A pinned route is checked against the live model catalog: an unavailable catalog is 503, a missing provider or model is 409. A pinned effort is checked against the model's own advertised efforts: an unavailable resolver is 503, an unknown route or unsupported effort is 409.
9. **Compute and reparse.** `applyCardSettings` produces the new card text and the result is reparsed in strict mode. If the text is identical, the card's modification time is rechecked and a `unchanged: true` response is returned with no lock and no write. Otherwise the path containment check runs again before locking.
10. **Critical section, inside `withFileLock`:**
    a. Path containment is checked again, then the card is `lstat`-checked once more (404/400/500 on failure).
    b. The modification time is compared with the baseline — `expectedMtimeMs` when supplied, otherwise the `mtimeMs` read in step 5. A difference is 409.
    c. `writeFileAtomic` writes the new text with mode `0o644` and directory mode `0o700`; a failure is 500.
    d. The card is read back with `lstat` and `readFile` for its new modification time and text; a failure is 500.
    e. The audit record is appended **inside the same lock**, immediately after the read-back.
    f. The section returns status 200 with the read-back time and text.
11. **Lock failure mapping.** A lock timeout is mapped to 503 with `code: "lock-timeout"` and operator guidance. Any other lock or write failure is 500.
12. **Post-write validation, outside the lock.** The read-back text is parsed in strict mode and converted to a role summary. A failure here is 500; the file has already been written and there is no rollback.
13. **Response.** Status 200 with `{ ok: true, role }`, plus `server-timing` entries for the catalog lookup and the write when applicable.

Source: `index.js:848-905` (steps 1-3), `index.js:907-941` (steps 4-7), `index.js:948-995` (steps 8-9), `index.js:996-1018` (unchanged branch and pre-lock recheck), `index.js:1025-1065` (step 10), `index.js:1071-1084` (step 11), `index.js:1087-1095` (steps 12-13).

The audit append is best-effort. If it fails, the server writes a redacted warning to its log and still returns 200: the saved card is not rolled back and the failure is not surfaced to the panel. The difference between the read-back in step 10d and the parse in step 12 is deliberate — only the raw read and the audit record are inside the lock.

Source: `index.js:1045-1065` (read-back and best-effort append), `index.js:1087-1094` (post-write parse).

## Audit trail

The audit file is `<agent home>/agents/.orchestrator-audit.jsonl`, where `<agent home>` is `DSH_AGENTS_HOME` when set and the host's default agent home otherwise. Each line is one JSON record with `at` (an ISO timestamp), `id`, `previous` and `next` routing summaries, and `origin: "panel"`. A routing summary carries `provider`, `model`, `reasoningEffort`, `temperature`, `fallback` and `disabled`; a role without a temperature reports `temperature: null`. The events route reads this file, returns the last 50 non-empty lines, and returns an empty list when the file does not exist. Malformed or non-object lines are counted in `skipped` rather than failing the request.

Source: `index.js:37-41` (agent home resolution), `index.js:591` (roles directory and audit path), `index.js:231-240` and `index.js:1049-1058` (record shape), `index.js:713` and `index.js:722-737` (50-line cap and skip counting), `index.js:718` (missing file branch), `index.js:567-583` and `index.js:1508-1514` (summary shape with `temperature`).

## Route surface

| Path | Method | Purpose |
| --- | --- | --- |
| `/api/dsh-orchestrator-kit.roles` | GET | List installed role cards and invalid cards; report read-only state. |
| `/api/dsh-orchestrator-kit.catalog` | GET | Report the live provider/model catalog. |
| `/api/dsh-orchestrator-kit.efforts` | GET | Resolve supported reasoning efforts for one provider/model pair. |
| `/api/dsh-orchestrator-kit.route` | POST | Validate and atomically save routing settings for one role. |
| `/api/dsh-orchestrator-kit.events` | GET | Read the last 50 audit records. |
| `/api/dsh-orchestrator-kit.diagnostics` | GET | Compare installed cards with craft sources and the live catalog. |
| `/api/dsh-orchestrator-kit.update` | GET | Compare the running version with the latest GitHub release (npm-gated). |

Source: `index.js:603`, `index.js:657`, `index.js:675`, `index.js:844`, `index.js:707`, `index.js:742`, `index.js:821` (registered paths and methods); `scripts/test.mjs:2198-2203` (route-surface contract).

## Role temperature at request time

The card key `temperature` is not a routing key: it does not choose a provider or a model. It is applied at request time, when the harness builds the call configuration for a role's own subagent. The plugin registers three listeners for that: `agent/created` classifies a new agent, `agent/disposed` drops its state, and `agent/request` adjusts the request configuration.

**The binding message contract.** A role child recognizes the message that binds it to a role by its source: a message whose `source.kind` is `agent-role-child-binding` and whose `source.binding.roleId` is a valid role id. Nothing else in the message body matters.

**The own-event window.** The binding is read from the agent's own session events, and only from the events after `inheritedEventCount` — the inherited tail of a forked child's log belongs to the parent. A forked child therefore never inherits its parent's binding: the child's own window is what decides its role. A binding is recognized as the payload of a `user/message` event or as an entry of the `inserted` list of an `agent/inbox/spliced` event, which is the durable form the message has before it is claimed. That slice is equivalent to filtering by `seq`, because the harness assigns every event a `seq` equal to its position in the log: an append takes the current log length as its `seq`, the session constructor rejects a seed whose `seq` differs from its index, and the live observation materializes the whole log from position 0.

**Resolution outcomes.** The resolution returns exactly one of three outcomes:

| Outcome | When | Cached? |
| --- | --- | --- |
| role | exactly one distinct role id was found | yes, as the agent's role |
| none | the window was read and is non-empty but holds no binding, or holds two or more distinct bindings | yes |
| unresolved | the session-query service is absent, the observation failed, the window is empty and the live inbox holds no binding, or the inherited cut cannot be trusted | no |

An unresolved outcome is never cached: the agent stays unresolved and the next request resolves again, so a binding that lands late is still picked up. Two or more distinct bindings never pick one — the agent is treated as having no role, and one redacted warning is logged.

**Behavior per outcome.** Let `C` be the configuration the request waterfall produced before the plugin ran:

| # | Agent | Card of its role | `C` | Result |
| --- | --- | --- | --- | --- |
| H1 | root, plain subagent, forked child, or an agent decided "no role" | — | any | `C`, unchanged |
| H2 | bound to role R | declares a temperature | any | `C` plus the card's temperature |
| H3 | bound to role R | declares none | `C` carrying no temperature of its own | `C`, unchanged |
| H4 | bound to role R | declares none, or the card is unreadable | `C` carrying a temperature of its own | `C` without that key |
| H5 | bound to role R | the card is invalid | any | as H3 or H4, with one redacted warning per role |
| H6 | any | — | the resolution threw | `C`, unchanged, with one redacted warning per agent |
| H7 | any, unresolved | — | any | `C`, unchanged, retried on the next request |

The precedence is: the role card wins while a temperature is declared. When the card declares none, the key is removed from the returned configuration rather than left to pass through, so a card that stops declaring a temperature never leaves a stale value behind.

**Fail-open.** The hook never fails a request. Any error inside it — a resolver that throws, an unreadable card, a malformed observation — is caught, logged once in redacted form, and the request continues with the configuration it already had.

**Caches.** Two maps back the hook. One is keyed by agent id and holds the resolved role state; it is pruned on `agent/disposed`, together with that agent's warning budget. The other is keyed by role id and holds the card's temperature together with the card's modification time and size, so a rewritten card is picked up without a restart while an unchanged card is not re-read. The role map is bounded by the number of role cards and is deliberately never pruned.

**Read-only semantics.** Read-only mode gates the panel's writes only. A temperature already saved on a card keeps applying to that role's requests; the read-only flag does not disable the runtime hook.

**The `agent/request` dependency.** The hook rides the harness `agent/request` waterfall. That event is deprecated for new listeners in DeepSeek Harness 0.2.2-rc.5, but other per-request control overrides have no replacement API, so the role temperature has no other runtime path. The hook is fail-open and pinned to the tested harness version: a future release that drops the event turns the feature into a no-op, never a crash.

Source: `index.js:133-250` (hook factory, resolution and caches), `index.js:63-74` (binding message contract), `index.js:76-84` (own-event window), `index.js:115-126` (binding collection), `index.js:152-174` (per-role temperature cache), `index.js:202-223` (agent classification and `agent/disposed` pruning), `index.js:225-247` (`agent/request` waterfall), `index.js:1578-1585` (listener registration and the deprecated-event note). The `seq` invariant comes from the harness: `dsh-session/src/index.ts:868` (an append takes the current log length as its `seq`), `dsh-session/src/index.ts:686-688` (the constructor rejects a seed whose `seq` differs from its index), `dsh-session/src/index.ts:790-793` (`seq` is always the log length), and `dsh-session-query/src/observation.ts:329-333` (the live observation materializes the whole log from position 0).

## Update checking

The seventh route, `GET /api/dsh-orchestrator-kit.update`, compares the running version with the latest GitHub release and double-gates the result against the npm registry before the panel may advertise an install. Both outbound requests are read-only GETs without credentials, on a 10-second timeout; the check reads nothing the read-only flag protects and runs regardless of it. Installing is not a server operation: the panel asks the host's plugin manager client-side, so no install request ever passes through this plugin's server code.

Source: `index.js:547-579` (GitHub/npm probe), `index.js:821-841` (route), `client.js:590-659` (updater store and install flow).
