# Decisions — role-temperature

Only decisions taken INSIDE the plan's scope, recorded so stateless specialists
inherit them. Frozen product decisions (§0 of the plan) are NOT repeated here.

## D-01 — Delegation surface

`subagent_role` is not present in this session's tool catalog (only `subagent`,
`subagent_fork`, `send_message`, `list_agents`). Per the run-conductor role
card ("or `subagent` with the role brief when unavailable"), every delegation
uses the `subagent` tool and passes the **role card body verbatim** as the
system prompt, followed by the concrete 6-part assignment.

Source of the role card body: `craft/agents/<role>.md` in the repo (the
authoritative source for this repository's own role cards; the installed copies
under `~/.agents/agents/` differ only in a line-wrap of the `description`
frontmatter field and are otherwise byte-equivalent — verified this turn).

## D-02 — Sequential dispatch, one writer at a time

The plan declares a single chain. Each `scripts/test.mjs` writer task is
dispatched only after the previous task's suite run is green **and verified
firsthand by the conductor** (fresh `node scripts/test.mjs` + exit code read in
the conductor's own turn).

## D-03 — Conductor never edits repo source

The conductor only inspects (`read`/`grep`/`glob`), runs verification
(`pwsh`), maintains `.devflow/notes/role-temperature/` and `.devflow/evidence/`,
and dispatches. All edits to `index.js`, `client.js`, `scripts/test.mjs`,
`locale/*.json`, `docs/*`, `README*`, `CHANGELOG.md`, `package.json` are made by
leaf specialists.

## D-04 — Evidence files contain summary lines only

Per plan §T7: no raw command output, no stack traces, no absolute host paths,
no environment-specific warnings. Raw logs live in a temp directory outside
the checkout and are deleted after extraction. The suite's hygiene scan covers
`.devflow/`, so a machine token in an evidence file fails the suite.

## D-05 — Named `subagent` children for every lane

Each specialist gets an explicit `name` (e.g. `impl-t0`) so the lane can be
steered with `send_message` and identified in the completion packet.

## D-06 — T3: two mechanical deviations from the plan's pseudo-code (accepted)

The plan's §2.3 pseudo-code is illustrative; two spots are not valid JS as
written. The implementer deviated in the only way that keeps the plan's own
error budget intact, and the conductor verified both firsthand in `index.js`:

1. **Hoisted `let id;`** above the `try` in `onAgentRequest`. The plan's
   pseudo-code referenced `id` inside the `catch`, but `id` was declared inside
   the `try`, making the per-agent warn unreachable (it would have thrown a
   `ReferenceError` inside the fail-open catch). Hoisting preserves the plan's
   "one `console.warn` per `agent.id`" budget.
2. **`UNKEYED_AGENT` sentinel key** for agents without a string `id`. The plan
   says such agents are "never cached and resolve per call", but the warn budget
   is "one per `agent.id`" — with no id, an unbounded warn would be possible.
   A shared sentinel keeps the budget bounded.

Neither deviation changes the H1–H7 behavior table, the own-event window rule,
or the fail-open guarantee. Both are covered by tests.

## D-07 — Batch per-target rule (Lead decision, frozen)

The plan's §2.5 per-target bullet was self-contradictory: it said both "copies
the SOURCE DRAFT's temperature ONLY to a target whose SAVED temperature differs
from it" and "Compare against the SOURCE's own saved value, not the target's".
The two readings diverge when the source draft equals the source's own saved
value but a target holds a different saved value.

**Decision (Lead, after the T4 implementer escalated the contradiction):** the
comparison is per TARGET — `batchTarget.temperature !== normalizeDraft(role).temperature`,
where `role` is the target being posted (`client.js:1716`). The Lead corrected
§2.5 of the plan to state this, so the plan and the code now agree.

Rationale: the §5 T4 mandatory test only passes under the per-target reading
(source saved `0.5` / draft `0.5` → the source's own POST carries no
`temperature` key; the other target, saved `''`, receives `0.5`), and the
per-target rule is the only one that keeps each target's POST minimal — a
target already carrying the value gets no redundant key.

Consequence kept consistent: a target whose own saved temperature equals the
source draft's value gets NO `temperature` key; a target whose saved value
differs DOES get it; the source card itself gets no key when its draft equals
its own saved value. The existing batch fixture carries no `temperature` at
all → saved `''` for every card → the existing batch POST bodies stay
byte-identical (the plan's `:5837-5838` note holds).

No code change was needed; the Lead's plan correction and the T4
implementation agree.
