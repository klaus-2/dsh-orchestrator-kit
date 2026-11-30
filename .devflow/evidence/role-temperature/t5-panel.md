# T5 — Panel field (both densities) + legend + i18n + gate drives + byte re-pin

## New test labels

- `role temperature (panel field): typed values save, clear, undo and carry through both densities`: ok

## Suite

- Suite summary: `ALL TESTS PASSED`
- Suite exit code: `0`
- Repeat runs: 6 consecutive runs, all green (1 run during the fix cycle + 5 confirmation runs) — no flake in the new test.

## Measured size

- `client.js` before this task: 165,998 bytes.
- `client.js` after this task: 168,432 bytes.
- Ceiling: 172,032 bytes (168 KiB) — headroom 3,600 bytes. The ceiling does NOT move.
- Arithmetic: 168,432 ≤ 172,032, so only the measured-size literal and the headroom literal were re-pinned; the ceiling constant, the test name, the ceiling assertion, the final message and the `testerText.includes('172032')` string stayed untouched (the ceiling is still 168 KiB).

## Mocks given the temperature echo

- The i18n gate handler: the held route reply and the normal route reply now carry `temperature: payload.temperature === undefined ? (base.temperature ?? null) : payload.temperature`.
- The batch-gate handler: the held route reply and the normal route reply now carry the same echo.
- The new T5 test builds its own mock (the `panelHandler` handler) with the same echo, plus a `livePanelRoles` list so the saved role is carried across drives.
- The existing mocks were NOT touched: the import-gate handler, the copy/preset/batch mocks of the T4 test, the routing-profile handler, the density-mode handler and the undo handler keep their current bodies — no T5 test drives a temperature save through them.

## Gate drive checks

The gate drive runs on the FIRST settled tree, immediately after the first `scanTree(tree1)` and BEFORE the support-CTA lookup; it hands back a settled tree, so the support CTA lookup and every later step are unaffected.

- (i) the planner card is clean after the reset — its name no longer carries the `⟦card.dirtySuffix⟧` text and the save button's `props.disabled === true`: observed.
- (ii) the density select's `value` prop is `'comfortable'` again: observed.
- (iii) the gate test still ends with `missingKeys` deep-equal `[]` and the whole suite is green: observed.

## Observed keys

- Observed without extra work on the first settled tree (comfortable density, legend open): `field.temperature`, `field.temperatureHelp`, `field.temperatureAria` on every card and `legend.temperature`, `legend.temperatureText` in the legend.
- Observed only through the explicit compact-density drive: `card.temperatureTag`.
- `allowedData` needed NO new entry — the whitelist was not touched; the input's `value` prop is not inspected by `scanTree`.

## Field-help count pin

- The comfortable-card field-help count moved from 4 to 5 (provider, model, effort, temperature, fallback); the assertion message now names the temperature help node.

## Notes

- The control is ONE labelled number input reused by both densities; it is NOT disabled on inherit routes (product decision #1) and the number is never locale-formatted (`String(value)` only).
- No slider, preset chip, quick-pick button or per-model temperature table was added (N5).
- No existing i18n key was renamed or removed.
