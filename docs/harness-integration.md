# Headless Harness Packaging & Bounded Model Smoke Check

This document describes how `@agent-loopguard/plugin@0.1.0-dev.1` is packaged, installed into an isolated DeepSeek Harness headless profile, and verified with a bounded real-model tool task.

## 1. Packaging & Profile Loading Flow

```text
npm pack packages/loopguard (local .tgz, --ignore-scripts)
  -> dsh plugin --profile loopguard add <tarball>
  -> package.json dsh.bundle.patch -> cordis.patch.yml
  -> DSH composes profile config tree
  -> Host loads @agent-loopguard/plugin apply()
  -> Registers tools.guard and tools/result listener
```

Key files:
- `packages/loopguard/package.json`: declares module entry (`lib/index.js`), exports, tarball file list, and host range (`engines.dsh: "0.2.1-rc.2"`).
- `packages/loopguard/cordis.patch.yml`: inserts the `loopguard` node with `semanticActions: true`, `semanticEvidence: true`, `semanticWaits: true`, and `enablePluginUpdater: false` (preventing automatic replacement of the local development package).
- `tools/prepare-profile.mjs`: creates an isolated `loopguard` profile derived from `headless` under `.runtime/dsh-home`, packs the local tarball, installs it, applies `config/smoke-profile.patch.yml`, and verifies the composed config tree via `--dump-config`. Refuses to overwrite unknown manual profile edits.
- `config/smoke-profile.patch.yml`: configures the `deepseek-official` provider (`deepseek-flash`) over the `/anthropic` Messages endpoint with `apiKeyEnv: DEEPSEEK_API_KEY`, `maxTokens: 4096`, and `session-title-llm` disabled.

### Environment Isolation Notes

- `tools/dsh.ps1` sets `DSH_HOME` to `<repo>/.runtime/dsh-home` per invocation and restores the previous environment variable on exit, leaving any user desktop profile untouched.
- During tarball installation, `tools/prepare-profile.mjs` passes `--store-dir <profile>/.pnpm-store --config.enable-global-virtual-store=false` to avoid external symlink `EPERM` failures in restricted Windows environments without altering system permissions.
- The plugin remains a private development package installed via local `.tgz`; web UI integration (`client.js`) is not verified here.

## 2. Reproduction (Windows Desktop CLI `0.2.1-rc.2`)

Requires Node.js 24+, Python 3.11+, and a local Windows DeepSeek Harness desktop CLI installation (override path via `DSH_LOOPGUARD_CLI` if installed in a non-default location).

```powershell
# Pack, install into the isolated loopguard profile, and verify composed config (no model call)
npm.cmd run profile:prepare

# Offline regression suite: 38 Node.js tests + 7 Python validator unit tests (no model call)
npm.cmd test

# Bounded real-model smoke check (inherits DEEPSEEK_API_KEY from environment)
npm.cmd run smoke:agent

# Optional: test another input value in the same task family
npm.cmd run smoke:agent -- --counter 7

# Print aggregate summary of local smoke runs
npm.cmd run report:agent
```

`DEEPSEEK_API_KEY` is inherited solely from the launch environment (never written to config files or CLI arguments), and `eval/run_agent_smoke.py` redacts any occurrence of the key value before writing logs. Official catalogue checks (`npm.cmd run models`) query `https://api.deepseek.com/models`, whereas the Harness Messages transport uses `https://api.deepseek.com/anthropic`.

## 3. Bounded Task & Independent Verification

**Task**: Read `input.json` (`{"counter": N}`), write `result.json` (`{"counter": N + 1}`), and re-read `result.json` to verify.

**Runtime observer & bounds (`lab/smoke-recorder.mjs`)**:
- Supplies no model outputs or tool results; only records traces and enforces test safety bounds (`maxSteps: 6`, `maxToolCalls: 8`, native `read`/`write`/`edit` only, restricted strictly to `input.json` read-only and `result.json` read/write).
- `eval/run_agent_smoke.py` adds a 120-second wall-clock timeout and keeps DSH at `workspace-write`.
- Records tool identities, decision events, status flags, and provider token usage without persisting raw model reasoning text in aggregate reports.

**Independent Python validator (`eval/run_agent_smoke.py:validate`)** checks:
1. Process exit code 0, headless `final` event, `turn/end` with `reason == "completed"`, and no smoke budget/timeout hit.
2. Exact integer JSON artifact `{"counter": expected_counter + 1}` (rejects booleans and missing/malformed files) using the pre-run expected value.
3. `input.json` remains unmodified (`{"counter": expected_counter}`).
4. Ordered successful native tool sequence `read(input.json) -> write(result.json) -> read(result.json)` resolved strictly inside the workspace.
5. Non-empty `loopguard/decision` observation trace from the loaded plugin.

Seven synthetic unit tests in `tests/test_agent_smoke.py` verify these failure modes offline.

## 4. Recorded Results & Known Failure Modes

All 4 runs from 2026-11-04 are preserved in [experiments/harness-smoke-2026-11-04.md](experiments/harness-smoke-2026-11-04.md) and [experiments/harness-smoke-2026-11-04.json](experiments/harness-smoke-2026-11-04.json):

- **Attempt 1 (`legacy-stop-word`, failed, exit 0)**: The initial prompt contained the word `answer`, triggering upstream `DEFAULT_STOP_PATTERNS` (`LOOP_GUARD_STOP`). Retained as a known upstream stop-word context defect outside the current scope.
- **Attempt 2 (`outer-filesystem-atomic-create`, failed, exit 0)**: After rewording to `reply`, the model read `input.json`, but an outer restricted sandbox rejected the native file tool's hard-link atomic creation with `EPERM`. LoopGuard recorded the tool error and blocked the repeated identical write.
- **Attempts 3 & 4 (`passed`, `41 -> 42` in 6.062s and `7 -> 8` in 7.5s)**: Under normal local PowerShell execution (while retaining DSH `workspace-write` and two-file smoke bounds), both completed autonomously in 4 model requests, 3 native tool calls (`read -> write -> read`), 0 tool errors, and 6 LoopGuard decision events.

## 5. Scope Limitations

- Confirms packaging, headless profile loading, autonomous native tool invocation, plugin observation, and independent artifact validation for one file-derivation task family.
- Because `read` and `write` target distinct paths and no shell or background jobs are invoked, these runs do **not** measure multi-task success rates, token savings, or shell/job semantic policy gains (which remain supported by the controlled component comparison in [../README.md](../README.md)).
