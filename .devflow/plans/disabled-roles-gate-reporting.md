# Disabled roles: honest documentation and gate reporting

## 1. Context

The panel's **Disabled** checkbox writes `disabled: true` to a role card. The dispatch layer enforces it:
the third-party role tool drops a disabled card from the role catalog (`agent-role-router.js:93,118`),
refuses a direct call (`:165-169`) and re-checks right before the spawn (`:193-194`).

Two defects follow, both verified at HEAD `0fd7ee1`:

1. **The three READMEs describe the field wrongly.** They say it "takes the role's route override off"
   (`README.md:83`, `README.pt-BR.md:83`, `README.zh-CN.md:83`). The field does not touch the route; it
   removes the role from dispatch. The panel legend already states the truth (`client.js:114`:
   "skip the role when dispatching work").
2. **Nothing tells the Lead that a gate disappeared.** The persona (`cordis.patch.yml`) never instructs
   the Lead to compare the roles it dispatched against the dev-flow route the task required, and
   `craft/skills/dev-flow/SKILL.md` never mentions `disabled` (zero matches in `SKILL.md` itself). A user
   who disables `plan-auditor`, `diff-reviewer` or `security-auditor` silently loses that gate, and a
   delivery report can still claim the pipeline completed.

## 2. Contract freeze — copy these blocks verbatim (fence excluded)

### 2.1 `README.md` row (replaces line 83)

```
| **Disabled** | Removes the role from dispatch: the role tool drops it from the role catalog and refuses a direct call. It does not change the route. |
```

### 2.2 `README.pt-BR.md` row (replaces line 83)

```
| **Disabled** | Remove o papel do despacho: a ferramenta de papéis o tira do catálogo e recusa uma chamada direta. Não altera a rota. |
```

### 2.3 `README.zh-CN.md` row (replaces line 83)

```
| **Disabled** | 将该角色从派发中移除：角色工具会把它从目录中剔除并拒绝直接调用。不会改变路由。 |
```

### 2.4 Persona paragraph — appended at the end of the `SECURITY AND DELIVERY` paragraph (`cordis.patch.yml:68`), as its own paragraph

```
DISABLED ROLES: a card with `disabled: true` leaves the role catalog and the role tool refuses it, so a disabled role cannot be dispatched. Before claiming the pipeline complete, compare the roles actually dispatched against the dev-flow route (A/B/C/D) the task required, and name in the delivery report every required role that was missing, disabled or refused, together with the gate it would have run. A skipped gate is never reported as a passed gate.
```

### 2.5 Dev-flow skill — one bullet in `## DELIVERY` (after the Consolidated Delivery Report bullet, `craft/skills/dev-flow/SKILL.md:170`)

```
- **Disabled roles.** A card with `disabled: true` leaves the role catalog and the role tool refuses it, so a disabled role cannot be dispatched. Before claiming the pipeline complete, compare the roles actually dispatched against the dev-flow route (A/B/C/D) the task required, and name in the delivery report every required role that was missing, disabled or refused, together with the gate it would have run. A skipped gate is never reported as a passed gate.
```

### 2.6 Dev-flow skill — one Anti-Patterns row (appended to the table ending at `craft/skills/dev-flow/SKILL.md:188`)

```
| Reporting a delivery as complete while a required gate role is disabled or missing from the role catalog | A skipped gate ships as a passed gate |
```

### 2.7 `docs/role-card.md` — the `disabled` field row (replaces line 20)

```
| `disabled` | boolean | Present with value `true` when the role is disabled: it leaves the role catalog and the role tool refuses it, so it cannot be dispatched. Absent means enabled. |
```

The Disabled-flag rule at `:39` is NOT edited: the field row above is the single home of the dispatch
consequence, so the file cannot drift by stating it twice.

### 2.8 `docs/troubleshooting.md` — one row appended to the second table (after line 39)

```
| A role is missing from the role catalog, or the role tool answers `agent "X" is disabled` | The card carries `disabled: true`. | Re-enable the role in the panel when the pipeline needs it. A disabled gate role is a skipped gate: the delivery report must name it. |
```

## 3. Tasks

Every task writes `scripts/test.mjs`, so the tasks are strictly SEQUENTIAL (no parallel wave is safe).
Each task follows the same red/green rule: **write the pin first, run the suite, observe it FAIL, then
make the text edit and run again to green.** A pin that passes before the edit is a defective pin.

### T1 — README rows (3 languages) + their pins

- **Parallelizable:** NO (owns `scripts/test.mjs` first).
- **Write Scope:** `README.md`, `README.pt-BR.md`, `README.zh-CN.md`, `scripts/test.mjs`.
- **References:** `README.md:83` and its two siblings (the rows), `client.js:114` (the truthful legend),
  `scripts/docs-parity.mjs:11-18` (row counts stay equal — a text-only edit is safe).
- **What to do:**
  1. Add a new test block to `scripts/test.mjs` immediately after the persona test that ends at `:3527`,
     labelled `await test('disabled roles: the READMEs, the persona, the dev-flow skill and the docs describe dispatch removal and gate reporting', () => { … })`.
     For T1 it asserts that each README contains its §2.1–2.3 row string verbatim.
  2. Run `node scripts/test.mjs` → the new label FAILS (the false rows are still there). Record the failure line.
  3. Replace the three rows with §2.1–2.3.
  4. Run again → green.
- **Must NOT do:** do not add or remove a table row (only replace its text); do not touch another row,
  heading or fence; do not reflow the table.
- **Verify:** `node scripts/test.mjs` → the new label present and `ok`, `docs-parity.mjs` still green, and
  the failure observed in step 2 recorded in the evidence file.

### T2 — Persona and dev-flow skill + their pins

- **Parallelizable:** NO (depends on T1 — same test file).
- **Write Scope:** `cordis.patch.yml` (the persona `prefix` only), `craft/skills/dev-flow/SKILL.md`,
  `skills/dev-flow/SKILL.md` (byte-identical mirror), `scripts/test.mjs`.
- **References:** `cordis.patch.yml:68` (the `SECURITY AND DELIVERY` paragraph that carries the
  "pipeline is done only when" clause), `craft/skills/dev-flow/SKILL.md:164-170` (`## DELIVERY`) and
  `:174-188` (Anti-Patterns), `scripts/test.mjs:3514-3527` (the persona test that parses the prefix),
  `scripts/test.mjs:8205` (the dev-flow skill test), the mirror-parity assertion at
  `scripts/test.mjs:8181-8203`.
- **What to do:**
  1. Extend the T1 test block with: the persona prefix contains both sentences
     `a disabled role cannot be dispatched` and `A skipped gate is never reported as a passed gate.`;
     `craft/skills/dev-flow/SKILL.md` contains the same two sentences and the Anti-Patterns row;
     the two `SKILL.md` copies are byte-identical (`readFileSync` equality, not just a hash).
  2. Run the suite → the new assertions FAIL.
  3. Append §2.4 to the persona, add §2.5 and §2.6 to `craft/skills/dev-flow/SKILL.md`, copy that file
     over `skills/dev-flow/SKILL.md`.
  4. Run again → green.
- **Must NOT do:** do not change another persona paragraph; do not introduce a role name outside the
  Craft roster; do not let the two skill copies diverge; do not add a second `### Added` to the CHANGELOG.
- **Verify:** `node scripts/test.mjs` green; the failure observed in step 2 recorded; the mirror check
  passes inside the suite.

### T3 — Docs rows and CHANGELOG + their pins

- **Parallelizable:** NO (depends on T2 — same test file).
- **Write Scope:** `docs/role-card.md`, `docs/troubleshooting.md`, `CHANGELOG.md`, `scripts/test.mjs`.
- **References:** `docs/role-card.md:20` (the field row) and `:39` (the Disabled-flag rule);
  `docs/troubleshooting.md:28-41` (the three-column table); `CHANGELOG.md:12` (`## [Unreleased]`),
  `:14` (the EXISTING `### Added` heading) and `:16` (its single bullet); the docs pins at
  `scripts/test.mjs:8482-8513`.
- **What to do:**
  1. Extend the T1 test block with: `docs/role-card.md` contains the §2.7 row string;
     `docs/troubleshooting.md` contains the §2.8 row string.
  2. Run the suite → FAIL.
  3. Replace the role-card field row, append the troubleshooting row. Do NOT edit the Disabled-flag
     rule at `:39` (the field row is the single home of that consequence).
  4. `CHANGELOG.md`: add the delivery-rule bullet to the EXISTING `### Added` block (after the
     temperature bullet at `:16`), then insert a new `### Fixed` section immediately after that block,
     before `## [0.4.0]`, with the README bullet.
  5. Run again → green.
- **Must NOT do:** do not create a second `### Added`; do not weaken or delete an existing assertion; do
  not add a docs file (pack contract, `scripts/test.mjs:7996`); do not change the four `##` headings of
  `docs/role-card.md`.
- **Verify:** `node scripts/test.mjs` green including `pass-5 docs and static markers`, `repo hygiene`,
  `npm pack` (109 entries) and the new pins; the failures from step 2 recorded.

### T4 — Gates and evidence

- **Parallelizable:** NO (last).
- **Write Scope:** `.devflow/evidence/disabled-roles/verification.md` only.
- **What to do:** run `node scripts/test.mjs` three times consecutively; record the exit code, the label
  count and the final line of each run.
- **Must NOT do:** the evidence file records ONLY the command, the three exit codes, the label count and
  the final summary line — no absolute paths, no user names, no raw command output (the `repo hygiene`
  scan walks `.devflow` too, `scripts/test.mjs:8535-8557`).
- **Verify:** three runs exit `0` with `ALL TESTS PASSED`; the evidence file contains no forbidden token.

## 4. Line-ending rule

Every edited text file must stay pure LF with no BOM. `cordis.patch.yml` is covered by
`scripts/test.mjs:3614-3619`; the six reference docs by `:8503-8504`; the two dev-flow copies by the
craft-repo byte checks. The three READMEs have NO line-ending assertion in the suite — the LF rule for
them is a review rule, not a gate, so verify it by reading the file back after editing.

## 5. Risks

| Risk | Mitigation |
| --- | --- |
| A vacuous pin (passes before the edit) | Every task's step 2 requires the observed FAILURE before the edit. |
| The three READMEs drift in row count | Only the text of one existing row changes; docs-parity enforces equality. |
| The persona and the skill state the rule differently | §2.4 and §2.5 are the same two sentences; T2 pins both in one test. |
| The two dev-flow copies diverge | The existing mirror-parity assertion plus a `readFileSync` equality in the new test. |
| The CHANGELOG gains a duplicate section | T3 inserts into the existing `### Added` and adds one `### Fixed`. |
