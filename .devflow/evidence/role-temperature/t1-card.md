# T1 — Card key `temperature`: parse, write, summary, audit

## New test labels

- `card temperature: parse accepts a finite number from 0 to 2 and rejects every other shape`: ok
- `card temperature: applyCardSettings writes, clears and validates the key`: ok
- `card temperature: survives a route change and a route reset while the effort keys still clear`: ok
- `HTTP API: GET .roles surfaces the card temperature and reports null when the card has none`: ok
- `audit trail: the record carries the card temperature in both the previous and the next summary`: ok

## Re-pinned audit shapes (existing test `audit trail: append inside the write lock, ...`): ok

- `record.previous`: `{ provider: null, model: null, reasoningEffort: null, temperature: null, fallback: null, disabled: false }`
- `record.next` (first save): `{ provider: <hub>, model: 'flash-a', reasoningEffort: 'high', temperature: null, fallback: null, disabled: false }`
- `record.next` (second save): `{ provider: <hub>, model: 'flash-a', reasoningEffort: 'high', temperature: null, fallback: null, disabled: true }`

## N2 guard (both shipped card sets)

- `craft/agents/*.md must not emit temperature`: ok
- `craft/skills/dev-flow/agents/*.md must not emit temperature`: ok

## Mutation checks (temporary, reverted)

- Dropping the `[0, 2]` range check in `optionalTemperature`: the parse test and the GET `.roles` test fail.
- Deleting `temperature` in the route-reset branch (M2 violation): the route-change/route-reset survival test fails.

## Suite

- Suite summary: ALL TESTS PASSED
- Suite exit code: 0
