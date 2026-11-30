# Run notes — role-temperature

Plan: `.devflow/plans/role-temperature.md` (approved; plan-auditor rounds 1 and 2 both
rejected and were fixed; circuit breaker forbids a third audit).

Chain: T0 → T1 → T2 → T3 → T4 → T5 → T6 → T7. **Strictly sequential** — every
task writes `scripts/test.mjs` (single writer at a time) and T4/T5 share `client.js`.

## Environment (verified by the Lead before dispatch; re-verified by the conductor)

- Windows, PowerShell 7.6.2, Node v26.12.1. No linter, no typecheck step.
  The ONLY gate is `node scripts/test.mjs`.
- Baseline at HEAD `125e503`: `1 TEST(S) FAILED`, exit 1. The single failure is
  `npm pack: dry-run file list matches the frozen 109-entry contract …`
  (`scripts/test.mjs:6477`, GNU-only `tar --force-local` vs this host's bsdtar).
- Installed DSH 0.2.2-rc.5. Its sources live inside `app.asar` and are only
  readable with the `read` tool at
  `…\DeepSeek Harness\resources\app.asar\dsh\node_modules\@deepseek-ai\<pkg>\src\…`.
  `grep`/`glob`/shell cannot traverse that archive. **Never cite the absolute
  install path** (machine token) — cite package-relative paths only.
- `subagent_role` + the role-binding message come from a THIRD-PARTY plugin
  (`dsh-agent-plugins-market`), not in this repo; never edit it.

## Baseline measurements (HEAD `125e503`, measured this turn)

| Item | Value |
| --- | --- |
| `index.js` | 1372 lines / 64,153 bytes |
| `client.js` | 2533 lines / 164,110 bytes |
| `client.js` byte ceiling | 172,032 bytes (headroom 7,922) |
| `scripts/test.mjs` | 7037 lines |
| suite at HEAD | 97 ok / 1 FAIL (pack test) |

## Working-tree state at dispatch

- Untracked: `.devflow/evidence/release-0.2.0.md`, `release-0.3.0.md`,
  `release-0.4.0.md` (pre-existing release notes, NOT part of this change) and
  `.devflow/plans/role-temperature.md` (the plan itself).
- No tracked file modified at dispatch. `git diff --stat` empty.

## Notes files

- `learnings.md` — verified repo conventions / tool quirks
- `decisions.md` — contract resolutions inside plan scope
- `issues.md` — resolved friction / caveats
- `problems.md` — active blockers after the 3-Strike limit

## Final state (verified firsthand by the conductor, end of the run)

| Item | Value |
| --- | --- |
| Suite | 141 labels, `ALL TESTS PASSED`, exit 0 — 3 consecutive runs |
| Coverage | `statements: 2997/3519 (85.2%)`, `functions: 1283/1532 (83.7%)`, `COVERAGE OK` (floors 70% / 60%) |
| Docs parity | `docs parity OK` (exit 0) |
| Pack | `entryCount` 109, `dsh-orchestrator-kit-0.4.0.tgz` |
| `client.js` | **168,432 bytes** (ceiling 172,032 — headroom **3,600**; the ceiling did **not** move) |
| Deferral markers | none in any changed file |
| New test labels | 43 (35 feature + 8 gap-closing) |
| Live smoke | steps 1–4 and 6 **NOT RUN**; step 5 **PASS** (negative half only) |
| Final review | `diff-reviewer` **9/10, READY** — 0 BLOCKING, 0 IMPORTANT; 3 of the 4 MINOR findings fixed (M1, M2, M4); M3 (`docs/api.md` pre-existing stale `Source:` anchors) left as-is per the plan's surgical-diff contract |

## Conventions learned in this run

- `scripts/test.mjs` is the ONLY gate; there is no linter and no typecheck step
  in this repository.
- The `repo hygiene` label scans the WHOLE checkout, including `.devflow/` —
  scratch files must live in a temp directory outside the repository.
- The i18n structural gate has no exemption list: every panel key must be
  OBSERVED in a driven state, which is why the compact-density drive exists.
- The pack contract (109 entries) is frozen; a new packaged file breaks it.
- `docs-parity.mjs` enforces identical heading levels, table-row counts and
  fence counts across the three READMEs — add a row to all three at once.
- The DSH session log guarantees `event.seq === the event's array index`, so a
  positional slice and a `seq`-based filter are equivalent (this is what makes
  the hook's own-event window correct).
