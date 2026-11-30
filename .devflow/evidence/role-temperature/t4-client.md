# T4 — Client wiring: draft, dirty, save, undo, batch, copy-route, import/export, presets, events (+ VM tests)

## New test labels

- `role temperature (client wiring): export/import round-trip, preset null, copy-route carry, batch per-target rule and event summaries`: ok

## Suite

- Suite summary: `ALL TESTS PASSED` except the versioned byte-budget pin, which is owned by T5 (the pin still carries the pre-T4 measured size).
- Suite exit code: `1` — the only failing label is `client.js byte budget: measured size stays under the versioned 172032-byte ceiling with no self-adjustment` (the measured size moved with this task's additive client change; T5 re-pins it).
- Every other label in the suite passes, including the two re-pinned undo bodies and the pre-existing batch/import bodies.
- Repeat runs: 3 consecutive runs with the same single failure (the byte pin) — no flake in the new test.

## Measured size

- `client.js` after this task: 165,998 bytes (the pin in the suite still expects the pre-T4 value).
- Ceiling: 172,032 bytes — headroom 6,034 bytes. The ceiling does NOT move.

## Mocks given the temperature echo

- The new T4 test builds its own mock (the `tempVm` handler in the new test) — the saved role echoes `temperature: payload.temperature === undefined ? (base.temperature ?? null) : payload.temperature`.
- The preset mock, the copy-route mock and the batch mock in the same test reuse that same echo shape.
- The export/import mock in the same test reuses it as well.
- The events mock carries no POST (it only serves the change log).
- The existing mocks were NOT touched: the i18n gate handlers, the batch-gate handler, the import-gate handler, the batch-apply handler, the routing-profile handler and the undo handler keep their current bodies, because no T4 test drives a temperature save through them.

## Re-pinned bodies

- The zeta-custom undo POST now expects `temperature: null` beside `reasoningEffort: null` (the undo POST always sends every field).
- The planner undo POST now expects `temperature: null` beside `reasoningEffort: null`.
- Both are the only bodies this task changed: the undo POST always carries the temperature, like the reasoning effort.

## Batch pin verdict for the pre-existing batch bodies

- Verdict: byte-identical — the pre-existing batch bodies were NOT re-pinned.
- Reason: the existing batch fixture drives only provider/model on the source card, so the source card's saved temperature is empty and every target's saved temperature is empty. Under the frozen per-target rule the batch draft temperature equals the target's saved temperature, so no `temperature` key is added and the bodies stay exactly as they were.

## T4 / T5 test split

- T4 covers every path reachable through the controls that already exist: profile export, profile import (number, null, absent key, three invalid values), preset apply, copy-route from a saved source, the batch per-target temperature rule and the batch button enablement, and the event summaries.
- T5 owns everything that needs the new number input: typing a value, clearing it, an invalid value, the undo of a typed value, a batch carrying a typed temperature, batch selection by temperature alone, the copy of an UNSAVED source draft, and both densities rendering the control.

## Contract points proved

- The draft stores the temperature as a string; the payload always carries a number or `null`, never the string form.
- A save sends the temperature only when the temperature draft is dirty.
- An invalid temperature blocks the save through the existing completeness gate.
- The export always emits a temperature so that exports round-trip; the import omits an absent key, sends an explicit `null` for a cleared value and rejects an out-of-range or non-numeric value before any write.
- A preset apply always sends an explicit `null` temperature.
- The copy-route patch carries the source draft temperature, saved or unsaved.
- The batch copies the source draft temperature only to a target whose saved temperature differs.
- The event summary appends the temperature to today's text and never locale-formats the number.

## Note on the batch comparison (contradiction resolved in favour of the mandatory test)

- §2.5 states the rule in two ways in the same bullet: "a target whose SAVED temperature differs from it" and "compare against the SOURCE's own saved value, not the target's". The two readings diverge when the source draft equals the source's saved value while a target's saved value differs.
- The mandatory §5 T4 batch test resolves it: with a source whose saved temperature is `0.5` and a draft of `0.5`, the source's own POST carries NO `temperature` key while the other target (saved temperature empty) receives `temperature: 0.5`. Only the comparison against the TARGET's saved value produces that outcome; comparing against the source's saved value would send nothing at all.
- The §5 T4 per-target snippet (`normalizeDraft(role)` inside the per-target loop, where `role` is the target card) is therefore the implementation that satisfies the mandatory test, and it is what this task implements.
- Consequence kept: a batch that only changes provider/model adds NO `temperature` key, so the pre-existing batch bodies stay byte-identical (see the batch pin verdict above).
- Reported to the conductor so the plan wording can be reconciled.

