# Disabled roles: documentation fix and gate-reporting rule

Plan: `.devflow/plans/disabled-roles-gate-reporting.md` (plan-auditor: REJECT then OKAY).

## What shipped

- The three READMEs now describe the **Disabled** control as removing the role from dispatch — the role
  catalog drops it and the role tool refuses a direct call — instead of the false claim that it removes
  the role's route override.
- The Orchestrator persona and the dev-flow skill (both copies, byte-identical) now carry the rule: a
  disabled role cannot be dispatched, and the delivery report must name every required role that was
  missing, disabled or refused together with the gate it would have run. A skipped gate is never
  reported as a passed gate. The skill's Anti-Patterns table gains the matching row.
- `docs/role-card.md` states the dispatch consequence on the `disabled` field row (the single home of
  that statement in that file); `docs/troubleshooting.md` gains the "role missing from the catalog"
  row.
- One new suite label pins every one of those strings, plus the byte-equality of the two dev-flow
  copies.

## Red proof (Lead, independent of the implementer)

Two temporary mutations, each reverted:

- The English README row restored to the old wording →
  `AssertionError: README.md must state that Disabled removes the role from dispatch and leaves the route untouched`.
- The persona sentence changed to "A skipped gate is fine." →
  `AssertionError: the persona must forbid reporting a skipped gate as a passed gate.`

Both files were restored byte-exactly (hashes verified after the restore).

## Gates

| Gate | Command | Result |
| --- | --- | --- |
| Suite, run 1 | `node scripts/test.mjs` | exit `0`, 144 labels, 0 `FAIL`, `ALL TESTS PASSED` |
| Suite, run 2 | `node scripts/test.mjs` | exit `0`, 144 labels, 0 `FAIL`, `ALL TESTS PASSED` |
| Suite, run 3 | `node scripts/test.mjs` | exit `0`, 144 labels, 0 `FAIL`, `ALL TESTS PASSED` |

The suite grew from 143 to 144 labels (the one new pin). `docs-parity.mjs`, `npm pack` (109 entries),
`repo hygiene`, `pass-5 docs and static markers` and the craft mirror checks all passed inside each run.

## Scope

Ten files: three READMEs, `cordis.patch.yml`, the two dev-flow `SKILL.md` copies, `docs/role-card.md`,
`docs/troubleshooting.md`, `CHANGELOG.md`, `scripts/test.mjs`. No source file (`index.js`, `client.js`,
`locale/*`) changed; no new file was added.
