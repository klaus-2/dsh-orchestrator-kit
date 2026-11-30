# T6 — Docs, CHANGELOG, package description (+ docs test pins)

## Touched doc sections

| File | Section | Change |
| --- | --- | --- |
| `docs/role-card.md` | Fields table | A `temperature` row: type `number` in `[0, 2]`, canonical form is the plain number, it survives a route reset and a route change, and only `temperature: null` in the API clears it. |
| `docs/role-card.md` | Field rules | A **Temperature key** bullet: a sampling knob, not a route key. |
| `docs/role-card.md` | Strict parsing and limits | One sentence: a string, a boolean, `null`, a non-finite number or an out-of-range value makes the card invalid. |
| `docs/api.md` | GET roles | Example body and field table carry `roles[].temperature` (`null` when the card declares none). |
| `docs/api.md` | POST route | Request table gains the `temperature` row (`number` or `null`); the example bodies gain `"temperature": null`; the 400 row names the range; the "at least one of" sentence lists `temperature`. |
| `docs/api.md` | Events | The `previous` / `next` summaries carry `temperature`. |
| `docs/architecture.md` | Trust boundary, accepted body set, field validation | Steps 2 and 3 mention `temperature`. |
| `docs/architecture.md` | Audit trail | The record shape gains `temperature` in `previous` and `next`. |
| `docs/architecture.md` | **`## Role temperature at request time`** (new section) | The hook, the binding-message contract, the own-event window rule, the resolution outcomes (role / none / unresolved-not-cached), the behavior table, fail-open, the caches and the `agent/disposed` pruning, the read-only semantics and the dependency on the deprecated `agent/request` event with the tested DSH version. |
| `docs/troubleshooting.md` | Save table | A 400 row for the temperature range and a row for a card that appears in `invalid[]` with a temperature error. |
| `docs/troubleshooting.md` | Batch / profile table | A "Role temperature is not applied" row (role child not dispatched through the role tool, no role-tool provider plugin, the harness version does not emit `agent/request`, provider rejects the temperature) and a "Provider rejects the temperature" row. |
| `docs/recipes.md` | `## 4. Temperature only` (new recipe) | One short paragraph and one YAML block showing `temperature: 0.3` on an inherit card; the three existing recipes keep their headings. |
| `docs/glossary.md` | Localized-terms list | The temperature term with its three labels and a one-line definition. |
| `README.md` | Controls table + paragraph | One `| **Temperature** | … |` row and one short paragraph about the temperature on inherit routes and when it applies. |
| `README.pt-BR.md` | Controls table + paragraph | The same row and paragraph in pt-BR. |
| `README.zh-CN.md` | Controls table + paragraph | The same row and paragraph in zh-CN. |
| `CHANGELOG.md` | `## [Unreleased]` → `### Added` | One bullet for the feature: card key, API field, panel field and runtime hook. No `### Changed` entry — the byte ceiling did not move. |
| `package.json` | `description` | Mentions temperature; 138 characters, within the 140-character limit the suite enforces. |

No new documentation file was added (the pack contract is frozen at 109 entries).

## Docs test pins (`scripts/test.mjs`)

- `docSections['docs/architecture.md']` gained the exact string `## Role temperature at request time` (unconditional).
- `docAnchors['docs/role-card.md']` gained `temperature`.
- `docAnchors['docs/api.md']` gained `temperature`.
- `docAnchors['docs/architecture.md']` gained the load-bearing facts of the new section: `inheritedEventCount`, `unresolved`, `agent/request`, `agent/disposed`, `fail-open`.
- Every pre-existing anchor and section string was kept untouched.

## Docs parity

- Command: `node scripts/docs-parity.mjs`
- Exit code: `0`
- Result line: `docs parity OK: the three READMEs share heading levels, table rows and fenced blocks`
- Findings: none.

## Suite

- Suite summary: ALL TESTS PASSED
- Suite exit code: 0
- The three READMEs keep identical heading counts, table-row counts and fenced-block counts: the temperature row sits at the same table position in all three (row 87) and the paragraph at the same position (line 92).

## Notes

- Existing `Source:` line anchors that were already stale relative to the base commit were not rewritten (surgical diff); every anchor added by this task was verified against the final file.
- No existing heading text was altered and the new architecture section is not conditional on the byte budget.
