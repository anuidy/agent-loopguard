# Agent LoopGuard

Tool-semantic loop control and evaluation harness for [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness), derived from [`@goodandready/dsh-agent-loop-guard@0.2.24`](https://github.com/GooDAnDReaDY/dsh-agent-loop-guard).

This repository fixes native tool-result and call-lifecycle integration against `@deepseek-ai/dsh-tools@0.2.1-rc.2`, adds three opt-in tool-semantic control mechanisms, packages the plugin as an installable headless DSH bundle (`@agent-loopguard/plugin@0.1.0-dev.1`), and provides offline regression suites plus controlled component/ablation evaluations.

> **Current scope**: Component comparisons run on real Cordis, `ToolRuntime`, files, Python `unittest`, and Node child processes with scripted tool sequences. End-to-end headless installation and real DeepSeek model tool invocation are verified on one bounded file task family (`read -> write -> read`, two passed inputs plus two recorded troubleshooting failures). Multi-task autonomous agent benchmarks and token/cost savings claims are **not** yet evaluated.

## Upstream Attribution & Modification Boundary

- **Pinned upstream baseline**: `@goodandready/dsh-agent-loop-guard@0.2.24` (commit `d1d75e3395b09e6acd84246578626c27b33581a5`, MIT License) is preserved verbatim under `vendor/dsh-agent-loop-guard-0.2.24/` and verified by `npm run verify:vendor` (12 SHA-256 hashes in [versions.json](versions.json)).
- **Modified upstream files** (`packages/loopguard/lib/`):
  - `index.js`: binds native `tools/result(execution, result)` two-argument events, exposes opt-in semantic flags and wait budget config, emits `loopguard/decision` observation events (SHA-256 digests only), adds non-consuming `jobs` registry lookup, and defaults `enablePluginUpdater` to `false`.
  - `guard-state.js`: enforces strict `callId` matching, `pending -> committed -> resultSeen / released` reservation lifecycle, cross-epoch rollback protection, disposal guards, and integration with semantic action/evidence/wait modules.
- **New modules** (`packages/loopguard/lib/`):
  - `tool-semantics.js`: shell action-argument normalization, foreground shell outcome & unittest noise adapter, and `job_output` observation parser.
  - `job-waits.js`: per-session/turn bounded wait ledger (`JobWaitBudget`).
- **Unmodified upstream files retained in plugin**: `assistant-output-state.js`, `client.js`, `plugin-updater.js`.

See [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt) and [LICENSE](LICENSE) for full provenance and licensing details.

## What Changed

### 1. Native Result Integration & Call Lifecycle (Always-On Baseline)

DSH's `ToolRuntime` emits `tools/result(execution, result)` with frozen `execution` (call identity) and `result` (`isError`, `value`, `content`) as separate arguments. The upstream listener only accepted the first argument, leaving `outcomeFromExecution` with `<unknown>` results and causing legitimate `read -> write -> read` sequences to be denied on the 3rd call (2nd read) with `LOOP_GUARD_DUPLICATE`.

In addition to forwarding `{ ...execution, result }` without mutating frozen host objects, the working plugin fixes four lifecycle edge cases: strict `callId` matching (an unmatched pre-execute denial cannot release or update another call), uncommitted reservation refunds, cross-epoch rollback safety, and post-disposal session isolation. Details and state transitions are documented in [docs/result-integration.md](docs/result-integration.md) and [docs/runtime-flow.mmd](docs/runtime-flow.mmd).

### 2. Three Opt-In Tool-Semantic Rules

Module defaults keep all three flags disabled (`false`) to preserve the `B-safe` integration/lifecycle baseline. The installable bundle ([`packages/loopguard/cordis.patch.yml`](packages/loopguard/cordis.patch.yml)) and component experiment Group `D` explicitly enable all three.

| Mechanism | Config Flag | Implemented Behavior | Explicit Boundary |
|---|---|---|---|
| **Action Identity** | `semanticActions` | Ignores non-empty display-only `description` on `bash`/`pwsh` when hashing action identity. | Preserves `command` (including quoted whitespace), `workdir`, `timeoutMs`, `sandbox_permissions`, `justification`, `run_in_background`, and unknown fields. Does not apply to other tools. |
| **Result Evidence** | `semanticEvidence` | Parses foreground shell DTOs (`exitCode`, `timedOut`, `aborted`, `signal`, `sandbox`) separately from transport `isError`; strips only explicit `test_started_at_ns=...` and `Ran N test(s) in ...s` lines under known Python `unittest` / `failing_test.py` profiles. | Raw logs are preserved; non-profile commands and numeric assertion diffs remain visible; returning to an already-seen error does not advance progress (capped at 64 distinct evidence keys per action/turn). Not a generic log parser. |
| **Bounded Waits** | `semanticWaits` | Tracks `job_output` (`wait: true`) in a separate per-turn ledger (`JobWaitBudget`). `running` never advances `progressEpoch` or consumes normal repeat counters; enforces per-job/turn poll caps, wall-clock deadline, min poll interval, and single in-flight query (`LOOP_GUARD_WAIT_*`). | Relies on host `wait`/`timeout_ms` and optional non-consuming `jobs` registry lookup (allows one final terminal collection after a per-job cap, bounded by turn cap). Ordinary progress never refills wait budgets. Not a process killer or async scheduler. |

Default wait limits: `maxWaitPollsPerJob: 12`, `maxWaitPollsPerTurn: 32`, `maxJobWaitMs: 120000`, `minJobPollIntervalMs: 200`.

## Quick Start (Offline Verification)

Requires **Node.js >= 24** and **Python 3.11+** (pinned runtime: `@deepseek-ai/dsh-tools@0.2.1-rc.2`, `@deepseek-ai/cordis@4.0.5`, `@deepseek-ai/schemastery@3.18.5`). No API key or model call is required for these commands.

```bash
npm ci --ignore-scripts --no-audit --no-fund
npm test
npm run semantics
npm run report:semantics
npm run verify:vendor
```

*(On Windows PowerShell, invoke `npm.cmd` instead of `npm` if script execution policy blocks `npm.ps1`.)*

Additional offline diagnostic commands:
- `npm run probe` && `npm run report`: re-runs and summarizes the 19 upstream/bridge baseline diagnostic traces (`lab/probe.mjs`).

## Component Comparison Results

`npm test` executes **38 Node.js regression tests** (`tests/call-lifecycle.test.mjs`, `tests/native-result.test.mjs`, `tests/semantic-tools.test.mjs`) and **7 Python acceptance-validator tests** (`tests/test_agent_smoke.py`).

`npm run semantics` executes **33 controlled component traces** across 5 groups × 6 scenarios (30 main traces) plus 3 single-flag ablations:
- **A**: unmodified upstream (`vendor/dsh-agent-loop-guard-0.2.24`)
- **B**: upstream + diagnostic `tools/result` bridge
- **B-safe**: working plugin (native result + lifecycle fixes, semantic flags off)
- **C**: `B-safe` + widened repeat thresholds (`blockExactDuplicates: false`, `maxCallsPerRepeatGroup: 20`)
- **D**: `B-safe` + `semanticActions`, `semanticEvidence`, `semanticWaits` enabled

Values below show **actual tool-body executions** and where denial occurred (request cap: 8 for repeat/wait scenarios, 3 for `read-edit-read` and `new-error-then-pass`):

| Scenario | A (Upstream) | B-safe (Lifecycle Baseline) | C (Widened Thresholds) | D (All 3 Semantics) |
|---|---|---|---|---|
| `read-edit-read` | 2 (denied @ 3) | 3 (completed) | 3 (completed) | 3 (completed) |
| `description-retries` (same cmd, new `description`) | 8 (hit cap) | 8 (hit cap) | 8 (hit cap) | **2 (denied @ 3)** |
| `actual-failure-noise` (real Python `unittest` w/ timestamps) | 1 (denied @ 2) | 8 (hit cap) | 8 (hit cap) | **2 (denied @ 3)** |
| `background-finish` (real Node worker, ~500ms) | 1 (denied @ 2) | 2 (denied @ 3 while running) | 6 (completed) | **6 (completed)** |
| `background-over-budget` (scenario cap: 4 wait polls) | 1 (denied @ 2) | 2 (denied @ 3, duplicate) | 8 (hit cap) | **4 (denied @ 5, `LOOP_GUARD_WAIT_BUDGET`)** |
| `new-error-then-pass` | 1 (denied @ 2) | 3 (completed) | 3 (completed) | 3 (completed) |

**Single-flag ablations** confirm each gain is attributable to its corresponding rule:
- `D-without-semanticActions` on `description-retries`: **8 executions (not denied)**
- `D-without-semanticEvidence` on `actual-failure-noise`: **8 executions (not denied)**
- `D-without-semanticWaits` on `background-finish`: **2 executions (denied @ 3)**

Note that Group `C` also completes `background-finish`, but fails to stop both repeated-failure scenarios and over-budget polling. Full tables, configs, and limitations are recorded in [docs/experiments/semantic-components-2026-11-03.md](docs/experiments/semantic-components-2026-11-03.md) and [docs/experiments/semantic-components-2026-11-03.json](docs/experiments/semantic-components-2026-11-03.json).

## Headless Harness Installation & Real Model Smoke Check

The packaging and headless smoke entry currently targets the **Windows DeepSeek Harness desktop CLI (`0.2.1-rc.2`)**, using a project-local `DSH_HOME` (`.runtime/dsh-home`) without modifying any user desktop profile. The plugin is installed from a local `.tgz` tarball and is not published to npm.

```powershell
# Pack @agent-loopguard/plugin@0.1.0-dev.1, install into isolated loopguard profile, and verify composed config (no model call)
npm.cmd run profile:prepare

# Run one bounded real DeepSeek model task (reads DEEPSEEK_API_KEY from environment; step/tool/wall-time capped)
npm.cmd run smoke:agent

# Summarize local smoke run records
npm.cmd run report:agent
```

Across 4 recorded attempts on the bounded `input.json -> result.json` (`counter + 1`) file task using `deepseek-flash`:
- **2 passed instances** (`41 -> 42` in 6.062s, `7 -> 8` in 7.5s): each completed autonomously in 4 model requests, 3 native tool calls (`read -> write -> read`), 0 tool errors, and 6 LoopGuard decision events, verified independently by Python (`eval/run_agent_smoke.py`).
- **2 failure records retained**: Attempt 1 (`legacy-stop-word`) hit upstream `DEFAULT_STOP_PATTERNS` on the prompt word `answer`; Attempt 2 (`outer-filesystem-atomic-create`) hit `EPERM` from an outer restricted sandbox blocking hard-link atomic writes. Both exited with status 0, demonstrating why independent artifact verification is required.

Because this smoke task exercises native `read`/`write` on distinct file paths, it validates packaging, runtime loading, observation, and independent verification — not shell/job policy gains. See [docs/harness-integration.md](docs/harness-integration.md), [docs/experiments/harness-smoke-2026-11-04.md](docs/experiments/harness-smoke-2026-11-04.md), and [docs/experiments/harness-smoke-2026-11-04.json](docs/experiments/harness-smoke-2026-11-04.json).

## Repository Layout

```text
packages/loopguard/     Installable plugin copy (@agent-loopguard/plugin) & cordis.patch.yml
vendor/                 Verbatim upstream @goodandready/dsh-agent-loop-guard@0.2.24 (hash-verified)
lab/                    Native Cordis/ToolRuntime harness, baseline/semantic probes, smoke observer
tests/                  38 Node.js regressions + 7 Python validator unit tests
eval/                   Python report generators and bounded headless smoke runner/validator
tools/                  Profile installer, vendor hash verifier, DeepSeek /models check, DSH CLI wrapper
config/                 Model metadata and headless smoke profile patch
fixtures/               Timestamped Python unittest failure fixture
docs/                   Architecture notes, runtime flow diagram, and aggregate experiment reports
```

Local raw traces, session directories, and tarballs are written to gitignored `results/` and `.runtime/`.
