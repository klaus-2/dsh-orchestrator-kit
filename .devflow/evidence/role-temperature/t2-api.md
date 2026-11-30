# T2 — API: accept `temperature` on the route handler (+ HTTP tests)

## New test labels

- `HTTP API: POST .route accepts a valid temperature, writes it to the card and audits it`: ok
- `HTTP API: POST .route clears the temperature with an explicit null and audits the reset`: ok
- `HTTP API: POST .route temperature boundaries: 0 and 2 are accepted and a multi-decimal value survives`: ok
- `HTTP API: POST .route rejects every out-of-range or non-number temperature and leaves the card untouched`: ok
- `HTTP API: POST .route counts a temperature-only payload as a provided field`: ok
- `HTTP API: POST .route resets the route and sets the temperature in the same payload`: ok
- `HTTP API: POST .route answers unchanged:true for the current temperature and appends no audit record`: ok
- `HTTP API: POST .route refuses a temperature save in read-only mode`: ok
- `HTTP API: POST .route never consults the model catalog for a temperature save`: ok

## Contract points proved by the new tests

- Valid number (`0.3`): 200, `role.temperature === 0.3`, the card carries `temperature: 0.3`, the audit record carries `previous.temperature === null` and `next.temperature === 0.3`.
- Explicit `null`: 200, the key is removed from the card, the audit record carries `next.temperature === null`.
- Boundaries `0` and `2`: 200; a multi-decimal value (`0.25`): 200.
- Refused values `-0.1`, `2.1`, `"0.5"`, `true`, `[]`, `{}`, a non-finite number and an out-of-range value on an absent role: 400 with the exact error `temperature must be null or a finite number from 0 to 2`; the card stays byte-identical.
- A temperature-only payload satisfies the "at least one field" check; the empty payload still answers 400 with `at least one field (provider/model, disabled, reasoningEffort, temperature, or fallback) must be provided`.
- Route reset plus temperature in one payload: 200, `model: inherit` and `temperature: 0.6`.
- Posting the current temperature: `{ ok: true, unchanged: true }` with no audit record appended.
- Read-only mode (`DSH_ORCHESTRATOR_READONLY=1`): 403 with the `readonly` code, card untouched.
- No catalog or model-resolver call for a temperature-only save (both mocks count and fail loudly when called).

## Mutation checks (temporary, reverted)

- Dropping the `[0, 2]` range check in the route validation: the out-of-range rejection test fails.
- Dropping `&& !hasTemperature` from the "at least one field" check: 6 temperature tests fail (every temperature-only save turns into a 400).

## Suite

- Suite summary: ALL TESTS PASSED
- Suite exit code: 0
- Repeat runs: 3 consecutive green runs (no flake)
