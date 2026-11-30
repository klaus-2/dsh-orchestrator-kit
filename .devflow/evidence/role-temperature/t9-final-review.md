# T9 — final adversarial review of the runtime hook (Lead round)

Scope: the new `agent/request` listener and the surfaces it touches. Reviewed read-only by an
independent adversarial pass over the working tree and the installed harness sources.

## Finding 1 (confirmed, fixed) — the per-request card read followed symlinks and was unbounded

- **Where:** `index.js` `temperatureOfRole` (the hook's only file read).
- **Defect:** it used `stat` (which follows a link) and an unbounded `readFile`. Every other card
  path in the module refuses a symlinked card — the write route through
  `assertContainedRealCardPath` + `lstatNoSymlink`, the roles list through `entry.isFile()` — so the
  hook was the one reader that followed a link, on a path that runs for every role child.
  Concrete failures: a card replaced by a link to a multi-GB file is read whole into the harness
  process before parsing; a FIFO blocks the waterfall forever; a linked parent directory reaches a
  file outside the agents directory.
- **Fix:** the read now applies the module's own containment rules, in this order — `lstatNoSymlink`
  (refuse a leaf link), `info.isFile()` (refuse a non-regular entry, so a FIFO cannot block the
  request), a `ROLE_CARD_MAX_READ_BYTES` (4 MiB) bound on the read, and `assertContainedRealCardPath`
  (refuse a linked parent segment) before reading. A refused read warns once per role and fails open,
  exactly like the other card failures.
- **Why 4 MiB and not the 64 KiB frontmatter budget:** the frontmatter limit governs the YAML block;
  a card body is free-form and legitimately larger. 4 MiB is generous by three orders of magnitude
  for a real card while still bounding the read.

## Finding 2 (confirmed, fixed) — a documented statement the code contradicts

- **Where:** `docs/architecture.md`, the precedence paragraph of the role-temperature section.
- **Defect:** it said "otherwise the request's own value passes through untouched", while the same
  paragraph, the behaviour table (H4), the code and the tests all DELETE the key when the card
  declares no temperature. A user who set a temperature on the model preset would be misled.
- **Fix:** the sentence now states that the key is removed rather than left to pass through.

## Red proof (one temporary mutation, reverted)

With `lstatNoSymlink`/`isFile`/the size bound/`assertContainedRealCardPath` removed from the hook:

- `FAIL role temperature hook: a card reached through a symlinked directory is never read`
- `FAIL role temperature hook: an oversized card is refused without being read`

`index.js` was restored from a byte-exact backup; the restored SHA-256 is
`C66F3AABFFD7695F5DA8C9C7333C09D4AC7719094CD7EF49D14118AB20105080`.

## Regression tests added

- `role temperature hook: a card reached through a symlinked directory is never read` — a junction
  under the agents directory pointing outside; the card behind it declares `temperature: 0.3`, the
  config must come back untouched and the refusal must warn once.
- `role temperature hook: an oversized card is refused without being read` — a 5 MiB card whose head
  declares `temperature: 0.3`; without the bound it would be read and applied.

## Verification after the fix

| Gate | Command | Result |
| --- | --- | --- |
| Suite, run 1 | `node scripts/test.mjs` | exit `0`, 143 labels, 0 `FAIL`, `ALL TESTS PASSED` |
| Suite, run 2 | `node scripts/test.mjs` | exit `0`, 143 labels, 0 `FAIL`, `ALL TESTS PASSED` |
| Suite, run 3 | `node scripts/test.mjs` | exit `0`, 143 labels, 0 `FAIL`, `ALL TESTS PASSED` |

The suite grew from 141 to 143 labels (the two regression tests above). The byte pin, locale parity,
i18n gate, docs parity, pack contract and repo hygiene all passed inside each run.

## Reviewed and found clean (no finding)

- The listener never changes `provider`/`model`/`reasoningEffort` (the host would throw), never
  mutates the object `next()` returned, and returns a validated number or no key.
- A root agent, a plain `subagent` child and a forked child never receive a temperature: the root is
  classified `none` at creation, a plain child's own window carries no binding, and a fork's binding
  sits before `inheritedEventCount`.
- `unresolved` is never cached; `none` is cached only after a real window read; both maps are
  bounded (one entry per live agent, pruned on `agent/disposed`; one per role card).
- The warn budget is enforced per agent and per role, so no failure path can flood the log.
- Path traversal through the role id is impossible (`isEntryName` + `cardPathOf`); the symlink escape
  was the only gap and is now closed.
