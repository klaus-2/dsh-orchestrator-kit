# T8 — Close the test gaps found by the test-auditor (per-role `temperature`)

## New test labels

- `role temperature hook: the live-inbox nextTurn binding applies the card temperature on the first request`: ok
- `role temperature hook: the per-role card cache is reused when the card is rewritten with the same size and mtime`: ok
- `role temperature hook: the session query is observed with the session id and no projection`: ok
- `role temperature static guard: index.js never reads session events through the deprecated readers`: ok
- `HTTP API: POST .route keeps the saved temperature when only the route changes`: ok
- `role temperature (client wiring): a mixed profile is rejected as a whole and writes nothing`: ok
- `role temperature (client wiring): the undo of a save over an existing temperature restores the saved number`: ok
- `role temperature (client wiring): a compact badge interpolates the drafted temperature value`: ok

## Gaps closed

- Gap 1 (8/10) — undo of a save that changed an EXISTING temperature: the undo POST body carries the number `0.4`, not `null`, and the card input returns to `0.4`.
- Gap 2 (7/10) — the live-inbox `nextTurn` branch is exercised: `inbox.nextTurn` with a binding message applies the card temperature on the first request.
- Gap 3 (7/10) — whole-file rejection of a MIXED profile is proven: the `profile.invalid` notice names `debugger`, zero route POSTs are issued and the valid `planner` draft is unchanged.
- Gap 4 (6/10) — the per-role card cache reuse is proven: a card rewritten with the same size and the same mtime is served from the cache and emits no warning.
- Gap 5 (6/10) — the `observeSession` call arguments are asserted: the session id and `projectionMode: 'none'`.
- Gap 6 (5/10) — a route-only HTTP POST preserves an existing temperature: 200 with the card still carrying `0.4`.
- Gap 7 (5/10) — the compact badge value is asserted with the real dictionary: the badge text is exactly `temp 0.25`, never locale-formatted and never `temp undefined`.
- Gap 8 (5/10) — a static guard forbids the deprecated DSH session readers: `index.js` must not contain `snapshotEvents`, `eventAt` or `ownEvents`, and must read through `observeSession`.

## Red proof (one temporary, reverted mutation per gap)

- Gap 1 — the undo snapshot always sent `null`: the new undo test failed with `null !== 0.4` on the undo POST body. Reverted.
- Gap 2 — the `nextTurn` push was deleted: the new nextTurn test failed with `false !== true` on the own temperature key, while the other 22 hook labels stayed green. Reverted.
- Gap 3 — the invalid entry was skipped instead of failing the whole profile: the new mixed-profile test failed on the `profile.invalid` notice naming `debugger`. Reverted.
- Gap 4 — the cache-hit branch was disabled: the new cache test failed with `0.9 !== 0.3` (the card was re-read instead of served from the cache). Reverted.
- Gap 5 — the observation was asked for `projectionMode: 'full'`: the new observeSession test failed with `'full' !== 'none'`. Reverted.
- Gap 6 — a route change also cleared the temperature: the new route-only POST test failed with `null !== 0.4`. Reverted.
- Gap 7 — the badge stopped interpolating its value: the new badge test failed on the missing `temp 0.25` text. Reverted.
- Gap 8 — a deprecated reader was introduced: the new static guard failed naming `snapshotEvents`. Reverted.

Every mutation was reverted and the revert was proved: `index.js` and `client.js` are byte-identical to the received state (sizes 73,680 and 168,432 bytes; hashes unchanged).

## Suite

- Suite summary: `ALL TESTS PASSED`
- Suite exit code: `0`
- Repeat runs: 5 consecutive runs. The eight new labels were green in every run, with an identical label set on all five runs — no flake in the new tests.

### Concurrent scratch files in the working tree

- Other lanes are running in this checkout and leave scratch probe files in the repo root and under `.devflow/` while they work. Two suite labels scan the whole tree and therefore fail while those files exist: `repo hygiene: no backup artifacts and zero machine tokens in any repo file` and `npm pack: dry-run file list matches the frozen 109-entry contract and packed content passes the forbidden-token scan`.
- The failure is not in this task's scope: the eight new labels stay green in every run, and the two failing labels pass as soon as the scratch files are set aside (measured: `ALL TESTS PASSED`, exit 0, 141 labels green, 5 consecutive runs).
- Those scratch files are untracked and outside this task's write scope; their own lanes remove them.

## Scope

- Only `scripts/test.mjs` changed; `index.js` and `client.js` are byte-identical to the received state.
- The `client.js` byte pin stays at the measured 168,432 bytes and the ceiling at 172,032 bytes; the pin acted as a safety net during the red proof and flagged each temporary mutation, as expected.

## Notes

- The byte-budget pin failing during a temporary mutation is the intended safety net, not a test defect: it fired on every `client.js` mutation and cleared after each revert.
- The scratch probe files other lanes leave in the working tree are untracked and outside this task's write scope; they are removed by their own lanes.
- The new evidence file is not part of the npm pack: `.devflow/` is excluded from the package, so the frozen 109-entry contract is unchanged by this task.
