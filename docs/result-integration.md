# Native Tool-Result Integration & Call Lifecycle

This note documents the interface and lifecycle fixes implemented in `packages/loopguard/lib/index.js` and `packages/loopguard/lib/guard-state.js` relative to `@goodandready/dsh-agent-loop-guard@0.2.24`.

## 1. Root Cause: Separate `execution` and `result` Event Arguments

In `@deepseek-ai/dsh-tools@0.2.1-rc.2`, `ToolRuntime` emits:

```javascript
ctx.on('tools/result', (execution, result) => { ... });
```

- `execution` (frozen object) carries call identity: `name`, `arguments`, `callId`, `agent`, `signal` (`Object.hasOwn(execution, 'result') === false`).
- `result` (frozen object) carries the final outcome: `isError`, `value`, `content`.

The upstream plugin listener only accepted the first parameter (`execution`) and passed it to `state.recordResult(...)`, while `outcomeFromExecution` inspected `execution.result` / `execution.output`. Consequently, every native tool result resolved to `<unknown>`, preventing `progressEpoch` from advancing. In a real `read_file -> write_file -> read_file` sequence, the 3rd call (2nd read) was denied before tool execution with `LOOP_GUARD_DUPLICATE` even though the file on disk had already changed from `before` to `after`.

### Fix in `packages/loopguard/lib/index.js`

```javascript
ctx.on('tools/result', (execution, result) => {
  // Native events keep the frozen call identity and final result separate.
  state.recordResult(execution.agent, { ...execution, result });
});
```

Shallow copying preserves the frozen native `execution` and `result` objects without altering host contracts, while feeding the expected envelope to `LoopGuardState`.

## 2. Call-Correlation & Reservation Lifecycle Fixes

Under real `ToolRuntime` scheduling, multiple calls can overlap, results may arrive out of order, and other guards or `tools/pre-execute` hooks may deny or cancel a call before or after LoopGuard reserves budget.

The working `LoopGuardState` (`packages/loopguard/lib/guard-state.js`) introduces four lifecycle invariants:

1. **Strict `callId` matching (`findCall`)**: When an explicit non-empty `callId` is present, lookup matches only that exact unreleased call ID and ignores unmatched events. This prevents a call rejected before LoopGuard's guard from releasing or mutating another call's reservation. (Anonymous fallback is kept only for calls without an explicit `callId`.)
2. **Explicit reservation states**:

```mermaid
flowchart LR
    P["pending: reserved in tools.guard"] -->|"enters tools/execute"| C["committed: entered execution wrapper chain"]
    P -->|"denied by another guard or cancelled before commit"| R["released: uncommitted reservation refunded"]
    C -->|"tools/result(exec, result)"| S["resultSeen: observed at most once"]
```

Only `pending` (uncommitted) reservations are refunded upon early denial or pre-commit cancellation. Once a call enters `tools/execute`, it may already have side effects and remains counted even if cancelled mid-execution.

3. **Cross-epoch rollback protection**: Each call records the `progressEpoch` active when it was reserved. If another call advances `progressEpoch` (clearing counters and repeat groups) before an older uncommitted reservation is released, `decrementReservations` skips counter rollback so newer work is never under-counted.
4. **Idempotent observation & disposal safety**: Duplicate `tools/result` notifications for an already-observed call are ignored (`call.resultSeen`), and late `commitCall`/`recordResult` events after `session/disposed` cannot recreate a disposed session entry.

## 3. Verification Scope

- `npm test` covers these invariants in `tests/native-result.test.mjs` (12 Cordis / `ToolRuntime` integration tests including frozen-object checks, out-of-order results, pre-execute denials, pre/post-commit cancellations, multi-step turns, and session isolation) and `tests/call-lifecycle.test.mjs` (6 direct state-machine boundary tests).
- Because the working copy fixes both result delivery and lifecycle edges, component comparisons ([experiments/semantic-components-2026-11-03.md](experiments/semantic-components-2026-11-03.md)) keep **Group B** (upstream + diagnostic result bridge) separate from **Group B-safe** (working copy with semantic flags off) so lifecycle fixes are not conflated with opt-in semantic policies.
- See [runtime-flow.mmd](runtime-flow.mmd) for the full hook ordering and [../README.md](../README.md) for reproduction commands.
