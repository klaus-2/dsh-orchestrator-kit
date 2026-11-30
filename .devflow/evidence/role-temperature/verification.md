# T7 — final verification: gates, coverage, parity, pack, preflight, test labels

## Gates

| # | Gate | Exact command | Exit | Observed result |
| --- | --- | --- | --- | --- |
| 1 | Suite, run 1 | `node scripts/test.mjs` | `0` | ALL TESTS PASSED (141 labels) |
| 2 | Suite, run 2 | `node scripts/test.mjs` | `0` | ALL TESTS PASSED (141 labels) |
| 3 | Suite, run 3 | `node scripts/test.mjs` | `0` | ALL TESTS PASSED (141 labels) |
| 4 | Coverage report | `node scripts/test.mjs --coverage-report --coverage-dir=<temp dir outside the checkout>` | `0` | `statements: 2930/3445 (85.1%)`, `functions: 1250/1496 (83.6%)`, `client.js: vm-evaluated — no V8 entry`, `COVERAGE OK` |
| 5 | Docs parity | `node scripts/docs-parity.mjs` | `0` | `docs parity OK: the three READMEs share heading levels, table rows and fenced blocks` |
| 6 | Pack contract | `npm pack --dry-run --json` | `0` | `entryCount` 109, `filename` `dsh-orchestrator-kit-0.4.0.tgz` |
| 7 | Deferral-marker preflight | `git diff --name-only \| ForEach-Object { Select-String -LiteralPath $_ -Pattern 'TODO\|FIXME' -CaseSensitive }` | `0` | printed nothing (17 changed files scanned) |
| 8 | Byte pin | `(Get-Item client.js).Length` | `0` | 168432 bytes; the suite's pinned literal is 168432 and the ceiling is 172032 (headroom 3600) |

All three suite runs were consecutive and each one ended with `ALL TESTS PASSED` at exit code 0. The
raw run logs and the coverage directory were kept outside the checkout (in the temporary directory) and
were deleted after the summary lines above were extracted; no raw output entered the repository.

## Three-run status

- Runs: 3 consecutive.
- Exit codes: `0`, `0`, `0`.
- Labels per run: 141, identical across the three runs.
- `FAIL` lines across the three runs: 0.
- Honest-green check: the pack test (`npm pack: dry-run file list matches the frozen 109-entry contract
  and packed content passes the forbidden-token scan`) passed in all three runs, so all three runs are
  recorded as green.

## Coverage ratios

- `statements: 2930/3445 (85.1%)` — floor 70.0%.
- `functions: 1250/1496 (83.6%)` — floor 60.0%.
- `client.js: vm-evaluated — no V8 entry` (only `index.js` and `scripts/test.mjs` are counted).

## Byte numbers

- `client.js`: 168432 bytes.
- Pinned literal in the suite: 168432 — equal to the measured size.
- Versioned ceiling: 172032 bytes (168 KiB); headroom 3600 bytes. The ceiling did not move.

## Pack

- `entryCount`: 109.
- `filename`: `dsh-orchestrator-kit-0.4.0.tgz`.

## New test labels (43)

Derived by diffing the `await test('…')` label set of the current suite against the same set read from
`HEAD` (`125e503`) with `git show HEAD:scripts/test.mjs` (the working tree was not modified). The suite
grew from 98 to 141 labels; no label was removed. Labels 36–43 are the gap-closing labels added by
the later test-gap lane and recorded in `t8-test-gaps.md`.

1. `card temperature: parse accepts a finite number from 0 to 2 and rejects every other shape`
2. `card temperature: applyCardSettings writes, clears and validates the key`
3. `card temperature: survives a route change and a route reset while the effort keys still clear`
4. `HTTP API: GET .roles surfaces the card temperature and reports null when the card has none`
5. `HTTP API: POST .route accepts a valid temperature, writes it to the card and audits it`
6. `HTTP API: POST .route clears the temperature with an explicit null and audits the reset`
7. `HTTP API: POST .route temperature boundaries: 0 and 2 are accepted and a multi-decimal value survives`
8. `HTTP API: POST .route rejects every out-of-range or non-number temperature and leaves the card untouched`
9. `HTTP API: POST .route counts a temperature-only payload as a provided field`
10. `HTTP API: POST .route resets the route and sets the temperature in the same payload`
11. `HTTP API: POST .route answers unchanged:true for the current temperature and appends no audit record`
12. `HTTP API: POST .route refuses a temperature save in read-only mode`
13. `HTTP API: POST .route never consults the model catalog for a temperature save`
14. `role temperature hook: the claim-window log-only shape applies the card temperature on the first request`
15. `role temperature hook: the claim-window inbox shape applies the card temperature on the first request`
16. `role temperature hook: an inherited binding before the cut never reaches a forked child`
17. `role temperature hook: several distinct own bindings warn once and never pick one`
18. `role temperature hook: a binding recorded as a user/message event is applied`
19. `role temperature hook: an agent without any binding is decided once and stays untouched`
20. `role temperature hook: an unresolved resolution is never cached and a late binding is picked up`
21. `role temperature hook: an absent session query service degrades to a silent identity return`
22. `role temperature hook: an untrusted inherited cut is never guessed`
23. `role temperature hook: a card without temperature drops the stale persisted temperature`
24. `role temperature hook: the next() config is never mutated and the route controls are preserved`
25. `role temperature hook: a failing resolver or card warns once and fails open`
26. `role temperature hook: a scan that throws mid-way still disposes the observation and fails open`
27. `role temperature hook: one agent resolves at most once and disposal prunes the entry`
28. `role temperature hook: a card rewrite is picked up without a restart`
29. `role temperature hook: a root agent is never scanned`
30. `role temperature hook: a subagent agent resolves at most once across requests`
31. `role temperature hook: legacy agent/created and agent/disposed stubs are tolerated`
32. `role temperature hook: read-only mode does not disable the role temperature`
33. `role temperature (client wiring): export/import round-trip, preset null, copy-route carry, batch per-target rule and event summaries`
34. `role temperature (panel field): typed values save, clear, undo and carry through both densities`
35. `audit trail: the record carries the card temperature in both the previous and the next summary`
36. `role temperature hook: the live-inbox nextTurn binding applies the card temperature on the first request`
37. `role temperature hook: the per-role card cache is reused when the card is rewritten with the same size and mtime`
38. `role temperature hook: the session query is observed with the session id and no projection`
39. `role temperature static guard: index.js never reads session events through the deprecated readers`
40. `HTTP API: POST .route keeps the saved temperature when only the route changes`
41. `role temperature (client wiring): a mixed profile is rejected as a whole and writes nothing`
42. `role temperature (client wiring): the undo of a save over an existing temperature restores the saved number`
43. `role temperature (client wiring): a compact badge interpolates the drafted temperature value`

## Live smoke

See `live-smoke.md`. Summary: steps 1–4 are NOT RUN (the role tool is not mounted in the running
installation), step 5 is PASS by observation, step 6 is NOT RUN (optional). No step is recorded as passed
without a persisted `request/header` observation.

## Notes

- This task changed no source file. The only files written are the four evidence files in
  `.devflow/evidence/role-temperature/`.
- The evidence files were written before the final suite run, so the hygiene scan
  (`repo hygiene: no backup artifacts and zero machine tokens in any repo file`) covers them.
