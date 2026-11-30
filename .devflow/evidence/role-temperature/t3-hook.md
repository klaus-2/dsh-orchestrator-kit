# T3 — Runtime hook: role temperature on `agent/request` (+ waterfall tests)

## New test labels

- `role temperature hook: the claim-window log-only shape applies the card temperature on the first request`: ok
- `role temperature hook: the claim-window inbox shape applies the card temperature on the first request`: ok
- `role temperature hook: an inherited binding before the cut never reaches a forked child`: ok
- `role temperature hook: several distinct own bindings warn once and never pick one`: ok
- `role temperature hook: a binding recorded as a user/message event is applied`: ok
- `role temperature hook: an agent without any binding is decided once and stays untouched`: ok
- `role temperature hook: an unresolved resolution is never cached and a late binding is picked up`: ok
- `role temperature hook: an absent session query service degrades to a silent identity return`: ok
- `role temperature hook: an untrusted inherited cut is never guessed`: ok
- `role temperature hook: a card without temperature drops the stale persisted temperature`: ok
- `role temperature hook: the next() config is never mutated and the route controls are preserved`: ok
- `role temperature hook: a failing resolver or card warns once and fails open`: ok
- `role temperature hook: a scan that throws mid-way still disposes the observation and fails open`: ok
- `role temperature hook: one agent resolves at most once and disposal prunes the entry`: ok
- `role temperature hook: a card rewrite is picked up without a restart`: ok
- `role temperature hook: a root agent is never scanned`: ok
- `role temperature hook: a subagent agent resolves at most once across requests`: ok
- `role temperature hook: legacy agent/created and agent/disposed stubs are tolerated`: ok
- `role temperature hook: read-only mode does not disable the role temperature`: ok

## Scenarios and observed outcome

| Scenario | Observed outcome |
| --- | --- |
| Log-only claim window (own-event `agent/inbox/spliced`, empty inbox, no `user/message` event) | The first request returns a new object carrying `temperature: 0.3`; the observation is disposed once. |
| Inbox claim window (live `inbox.nextStep`, empty own-event window) | The first request returns a new object carrying `temperature: 0.3`; the observation is disposed once. |
| Inherited-prefix exclusion (binding before the cut) | With `inheritedEventCount: 2` the config is returned by identity; the same log with `inheritedEventCount: 0` applies the temperature — the cut, not the seed marker, is what excludes it. |
| Several distinct own bindings | The config is returned by identity, exactly one warn naming the failing step, and a second request emits no further warn (the no-role decision is cached). |
| Binding recorded as a `user/message` event | The temperature is applied. |
| No binding anywhere | The config is returned by identity and the agent is resolved exactly once across two requests. |
| Unresolved resolution (empty own-event window) | The config is returned by identity with no warn; the next request resolves again and applies the late binding — the observation was consulted twice. |
| Absent `sessionQuery` service | The config is returned by identity with no warn. |
| Untrusted inherited cut (`-1`, `1.5`, `99`) | The config is returned by identity and nothing is warned — the cut is never guessed. |
| Card without `temperature`, config carrying `temperature: 0.2` | The returned config has no own `temperature` key, is a new object, and the original config still carries `0.2` (never mutated). |
| Config preservation | The `next()` config is byte-equal to its snapshot after the call; `provider`, `model`, `reasoningEffort`, `maxTokens` and `stop` survive unchanged on the applied result. |
| Failing resolver (`observeSession` rejects) | One warn with the redacted prefix and the redacted error text, no home token; the config is returned unchanged; a second identical failure emits no second warn. |
| Unreadable role card (a directory where the card file is expected) | One warn, fail open, no second warn. |
| Invalid role card (`temperature: "x"`) | One warn, fail open, no second warn. |
| Scan throwing mid-way (`events` is a throwing getter) | The config is returned unchanged and the observation is still disposed once. |
| Resolution cache and disposal | Two requests consult the observation once; after `agent/disposed` the same agent id resolves again (the counter increments). |
| Card rewrite | Rewriting the card with `temperature: 0.9` and bumping `mtimeMs` is applied on the next request without a restart; rewriting without the key leaves no own `temperature` key. |
| Root agent (`origin: 'root'`) | The config is returned by identity and the session is never observed. |
| Subagent-origin agent | The agent is registered as unresolved and resolves at most once across requests. |
| Legacy stubs (`agent/created` with `{}`, with an id-less agent; `agent/disposed` with `{}`) | None throw, none creates an entry, and an id-less agent keeps the config by identity. |
| Read-only mode (`DSH_ORCHESTRATOR_READONLY=1`) | The role temperature is still applied — the hook does not consult the read-only flag. |

## Contract points proved

- The `next()` config is awaited first and always; every returned config keeps `provider`, `model` and `reasoningEffort` intact.
- The `next()` config is never mutated; a change always yields a new object, and a dropped `temperature` key is produced by copying rather than by deleting in place.
- The role is decided only from the agent's own events after the inherited cut; a forked child never inherits its ancestor's binding.
- An unresolved resolution is never cached as "no role", so a late-arriving binding is picked up on the next request.
- The fail-open path emits at most one warn per agent and one per role, both redacted and free of home tokens.

## Suite

- Suite summary: `ALL TESTS PASSED`
- Suite exit code: `0`
- Repeat runs: 3 consecutive green runs (no flake)

## Notes

- The `finally` block of `resolveRoleId` holds the only tolerated empty catch in the new code: the observation disposal is best-effort, and a rejecting disposer must not mask the resolution result. Every other failure path is handled explicitly.
- The per-role temperature cache is keyed by role and shared across agents; it is bounded by the number of role cards and is deliberately never pruned on `agent/disposed`.
- The `agent/request` event is deprecated for new listeners in the pinned DSH release, but per-request control overrides have no replacement API, so the hook stays on it, fails open, and is pinned to the tested DSH version.
