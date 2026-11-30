# Problems — role-temperature

Active blockers after the 3-Strike limit. Empty means none.

(none)

## Closed during the run

- **Scratch files in the checkout broke the hygiene gate.** Not a product
  defect: the Lead's own parallel verification children wrote probe scripts
  containing absolute user paths into the repository tree, and the
  `repo hygiene` label (which scans every file, `.devflow/` included) failed
  several consecutive runs. Resolved when those children cleaned up; the final
  three suite runs were green with the tree clean. No product code was
  involved and no gate was weakened.

## Open for the human (not a product blocker)

- **The live smoke's positive half is still unproven.** The `subagent_role`
  tool comes from the third-party `dsh-agent-plugins-market` plugin, which is
  installed as a dependency of the desktop profile but is NOT in the profile's
  bundle list, so the tool is never mounted. Without it no role child can be
  dispatched and the plan's §6 step-1 claim cannot be exercised on this host.
  The plugin under test IS correctly linked into the profile; the running
  Desktop app process simply predates the code, so it must be restarted too.
  The exact remaining steps are in `.devflow/evidence/role-temperature/live-smoke.md`.
