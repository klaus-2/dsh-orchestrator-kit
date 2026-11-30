# Issues — role-temperature

Resolved friction and caveats (not blockers). Active blockers live in
`problems.md`.

## I-01 — `subagent_role` unavailable in this session

The tool catalog exposes `subagent` / `subagent_fork` but no `subagent_role`.
Falling back to `subagent` with the role card body verbatim as the system
prompt (run-conductor role card, "Harness-neutral dispatch"). Consequence: the
child is a generic subagent carrying the role card as its system prompt, not a
harness-native role child. That is sufficient for the leaf-specialist work in
T0–T7 (all of it is local file editing + `node scripts/test.mjs`).

## I-02 — the third-party role-binding plugin is out of reach

The plan's §6 LIVE SMOKE needs the real `subagent_role` tool to dispatch a role
child and observe the real `request/header` event. That tool comes from the
third-party `dsh-agent-plugins-market` plugin, not from this repository, and it
is not in this session's catalog. The smoke therefore cannot be fully automated
from here; T7 must record it honestly as NOT RUN (with the exact remaining
steps) unless the Desktop app can be driven.

## I-03 — `app.asar` is not traversable by shell tools

`grep`, `glob` and shell commands cannot traverse the installed DSH sources
inside `app.asar`. Only the `read` tool can open a path inside it. Any
specialist that needs DSH internals must use `read` with the package-relative
path, and must never copy the absolute install path into any file.

## I-04 — the repo hygiene gate caught the sibling lanes' scratch files

The `repo hygiene: no backup artifacts and zero machine tokens in any repo file`
label scans EVERY file in the checkout, including `.devflow/`. The Lead's own
parallel verification children (`role-temperature-verification child 1..7`) wrote
scratch probe scripts into the checkout — `.tmp-probe-*.mjs` in the root and
`.devflow/tmp-*.cjs` — and every one of them contained an absolute user path
(a Windows home-directory path). That tripped the hygiene gate for several
consecutive suite runs.

Resolution: the children cleaned their own files; the final three suite runs
were green with the tree clean. The gate did exactly what it exists for — it is
a feature, not a defect. Lesson for future lanes: scratch probes belong in a
temporary directory OUTSIDE the checkout, never in the repository tree.

## I-05 — the final review's first report contained a withdrawn finding

The `diff-reviewer`'s first report to the Lead claimed the hook's own-event
window (`events.slice(count)`) diverged from the role plugin's
`event.seq >= inheritedEventCount` filter, and rated it IMPORTANT. The reviewer
then PROVED the claim wrong by reading the harness sources (`seq` equals the
log position on append; the session constructor rejects a seed whose `seq`
differs from its index; the fork seed builder preserves contiguity; the live
observation materialises the log from position 0), withdrew the finding, and
re-scored the work 9/10 READY with 0 BLOCKING and 0 IMPORTANT.

Lesson: an adversarial finding about an off-by-one in a slice must be checked
against the invariant that makes the two equivalent before it is kept. The
conductor did not accept the first report; the reviewer withdrew it itself
after verification.
