# T7 — live smoke (plan §6, step-1 proof)

- Harness version: `0.2.2-rc.5` (DeepSeek Harness Desktop app).
- Overall result: **NOT RUN** for the role-dispatch steps that carry the plan's step-1 claim; one step
  PASSes by direct observation of the persisted `request/header` events.
- No step is recorded as passed without an observation of a persisted `request/header` event.

## Why the role-dispatch steps could not be performed

The role child is dispatched through the `subagent_role` tool, which is provided by the third-party
plugin `dsh-agent-plugins-market` (`lib/packages/market-runtime/src/runtime/agents/agent-role-router.js`,
`AGENT_ROLE_TOOL_NAME = 'subagent_role'`). That plugin is installed in the desktop profile as a
**dependency** (`dsh-agent-plugins-market` 0.15.0) but it is **not** in the profile's bundle list, so the
tool is never mounted. Evidence:

- The desktop profile's bundle list contains 18 bundles and `dsh-agent-plugins-market` is not one of them.
- The tool catalog of the live sessions on this host does not carry `subagent_role`: scanning the
  persisted `request/header` tool lists of 1308 live session stores found 0 stores with `subagent_role`
  and 1308 without it.
- This task's own session catalog (read from its own persisted `request/header`) has 322 tools and no
  `subagent_role`; the role tool is therefore not callable from here.

Without `subagent_role` no role child can be dispatched, so steps 2, 3 and 4 (the step-1 claim) cannot be
executed on this host. Recording them as passed would be a fabricated observation.

A second, independent blocker also applies to steps 1 and 2: the running Desktop app process started
before the temperature code was written to this checkout, so the running instance is not serving the
code under test. The plugin under test is correctly **linked** into the desktop profile
(`node_modules/dsh-orchestrator-kit` is a symbolic link pointing at this working tree, and the linked
`client.js` measures 168432 bytes, the same size as the file under test). The link is in place; the
process would need to be restarted to pick the new plugin code up. The Desktop app's GUI was not driven
and the harness profile was not modified, per the task's constraints.

## Step-by-step outcome

| Step | What it requires | Outcome | Observed first-header `config` |
| --- | --- | --- | --- |
| 1 | Save `0.3` in Settings → Orchestrator for a role and confirm the card shows it | NOT RUN | — |
| 2 | Dispatch a role child via `subagent_role` in a NEW chat | NOT RUN | — |
| 3 | Read the FIRST `request/header` of the child session; expect `header.config.temperature === 0.3` | NOT RUN | — |
| 4 | Clear the temperature, dispatch again, expect NO `temperature` key in the first `request/header` | NOT RUN | — |
| 5 | A plain `subagent` child while no role has a temperature, plus the ROOT agent's next `request/header`: neither carries a `temperature` key and provider/model/effort are unchanged | PASS | child: `provider` present, `model` present, `reasoningEffort` present, **no `temperature` key**; root: `provider` present, `model` present, `reasoningEffort` present (on the later headers), **no `temperature` key** |
| 6 | Negative provider check (optional) | NOT RUN | — |

### Step 5 detail

The observation is of the persisted `request/header` events in the session store, never of a child's
self-report.

- The plain (non-role) child session: its first `request/header` carries a `config` with `provider`,
  `model`, `reasoningEffort` and `maxTokens` and **no own `temperature` key**. The child session carries
  no role-binding message, so the hook has no role to resolve and the config passes through untouched.
- The ROOT agent's session: across 12 persisted `request/header` events (reasons `initial`, `resume`,
  `change` and `series`), **no** event carries a `temperature` key. `provider` and `model` are present in
  every one of them and `reasoningEffort` is present on every event after the first two, so the route
  controls are unchanged.
- Both observations were taken from sessions in which no role card carried a `temperature` key, which is
  the precondition step 5 requires.

This step only proves the negative half of the contract (no temperature leaks onto a non-role child and
onto the root agent). It does not prove the positive half — that a role child does receive the card's
temperature — because that half needs `subagent_role`.

## What remains for the human

1. Restart the Desktop app so the running instance serves the current plugin code (the profile link is
   already in place).
2. Make the role tool available: add the role-tool provider plugin to the desktop profile's bundle list
   (or otherwise enable it), so that `subagent_role` is mounted.
3. Then run the plan's §6 steps 1–4 verbatim and read the child's FIRST `request/header`:
   - with `0.3` saved on the role, `header.config.temperature === 0.3`;
   - with the temperature cleared, the first `request/header` `config` has NO `temperature` key.
4. Step 6 stays optional and needs a provider known to reject a temperature.

## Notes

- The role-binding message kind the hook recognises is `agent-role-child-binding`, and the third-party
  role router emits exactly that kind, so the hook's recognizer does match the external contract — but
  this was verified by reading the two sources, not by observing a live dispatch.
- The plugin's own HTTP route answered `401 unauthorized` to an unauthenticated read-only probe, which
  confirms the orchestrator plugin is mounted in the running app; the authenticated panel could not be
  reached without the app's own session credentials, which were not obtained.
