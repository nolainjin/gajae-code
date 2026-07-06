# Token / Context-Window Efficiency Audit

Read-only architect audit of token/context efficiency: prompt assembly, tool-result payloads, history management, subagent forking, and token accounting. 13 evidence-backed findings; no files modified.

Scope examined: packages/agent (agent-loop, append-only-context, compaction/, pruning, run-collector), packages/coding-agent (system-prompt, sdk, agent-session, messages, task/*, tools/output-meta, bash-executor, file-mentions, settings-schema, prompts/), packages/orchestration-token-benchmark, packages/stats, docs/ttsr-injection-lifecycle.md.

## Top 5 Prioritized

1. **Finding 2** — System prompt embeds current date + mtime-sorted workspace tree mid-prefix → daily full prompt-cache bust and near-zero cross-session prefix reuse. Fix: relocate volatile facts behind the cache breakpoint. Low risk, highest recurring cost.
2. **Finding 6** — TaskTokenLog "Phase 0 instrumentation" has zero producers; benchmark runs on hand-authored fixtures only. Everything else is unmeasurable without this. Fix: persist per-turn Usage as TaskTokenLog entries; implement live-runner `--fixture` mode.
3. **Finding 1** — forkContext seed budgets (receipt=64/last-turn=250/bounded=250 tokens) contradict advisory estimates (2000/4000/8000) by 8–32x; receipt/bounded seeds routinely empty while paying full-history transform cost. Fix: unify budget tables; raise budgets or truncate the newest message instead of returning empty.
4. **Finding 3** — goal-mode-context re-injected every prompt with live counters; prior copies never pruned (~300 tokens × turns of dead weight). Fix: inject static instructions once; supersede prior injections in-place.
5. **Finding 8** — Intent tracing `_i` REQUIRED in every tool schema → mandatory output tokens per tool call. Fix: default to optional; force omit for UI-less subagent sessions.

## Findings

### 1. forkContext: seed budgets contradict advisory estimates by 8–32x; receipt/bounded modes near-empty — P1
`packages/coding-agent/src/task/index.ts:292-317`

`resolveForkSeedParamsForMode` caps `receipt` at 64 tokens, `last-turn` at 250, and `bounded` at 250 tokens (task/index.ts:305-311), while the advisory shown on receipts (`CLONE_BUDGET_BY_MODE`, fork-context-advisory.ts:15-21) advertises receipt≈2000, last-turn≈4000, bounded≈8000. `estimatedClonedTokens` on every task receipt is therefore up to 32x off, and ROI/clonedTokens reconciliation is computed against fiction.

Worse, `buildForkContextSeed` walks newest→oldest and **breaks at the first message that overflows the budget** (agent-session.ts:1582-1585 — the deliberate contiguity fix). With a 64- or 250-token budget, virtually any real message exceeds it, so `receipt`/`last-turn`/`bounded` seeds routinely come back with `includedMessages: 0`. A caller who paid the seed-build cost (full `#transformContext` + `convertToLlm` + provider normalization over the whole history, agent-session.ts:1517-1521) receives zero context.

**Suggestion:** unify the two budget tables into one shared constant; raise receipt/last-turn/bounded to values that can hold a message (e.g. 2000/4000/8000); or include a truncated text rendition for over-budget newest messages. Skip the expensive full-history transform when the mode budget is ≤ a couple hundred tokens.

### 2. prompt-cache: system prompt embeds current date → full-prefix cache bust at midnight; mtime-sorted tree kills cross-session reuse — P1
`packages/coding-agent/src/prompts/system/project-prompt.md:25-36`

`buildSystemPrompt` injects `Today is {{date}}` into the project prompt body (project-prompt.md:36), and `#computeAppliedToolSignature` appends the calendar date to the rebuild signature (agent-session.ts:4222-4223) so a date change forces a rebuild. Because the date sits mid-prefix (before `<critical>` and `{{appendPrompt}}`), any date rollover invalidates the entire provider prompt-cache prefix — tens of KB (system-prompt.md alone is 20.1KB, plus tool descriptions ~100KB of .md sources).

The same file embeds the mtime-sorted workspace tree (project-prompt.md:27-33). Any file touched between sessions changes the rendered tree, so two sessions in the same repo on the same day rarely share a prefix, and `refreshBaseSystemPrompt` calls re-render it mid-session.

**Suggestion:** move volatile facts (date, workspace tree) out of the stable system blocks — into a trailing low-priority system block after the cache breakpoint, or a per-turn user-role context message. The `prefix-stability` benchmark (prefix-stability.ts:69-77) is designed to catch exactly this violation — but nothing feeds real turns into it.

### 3. history: goal-mode context re-injected verbatim every prompt with live counters, never pruned — P1
`packages/coding-agent/src/session/agent-session.ts:5096-5099`

When goal mode is active, `#promptWithMessage` pushes a fresh `goal-mode-context` custom message on every prompt (agent-session.ts:5096-5099 → `#buildGoalModeMessage` at 4829-4840). The template (prompts/goals/goal-mode-active.md) is ~230 words and contains `Tokens used: {{tokensUsed}}` / `Time used: {{timeUsedSeconds}}` — values that change every turn, so consecutive injections are never byte-identical and can't dedupe or cache.

Two compounding costs: (1) every prior turn's goal-context message stays in history — a 50-turn goal session carries ~50 near-duplicate ~300-token blocks (~15k tokens) of stale counters; pruning only targets toolResult/tool-argument entries (pruning.ts:444, 530), not repeated custom injections. Plan-mode context (agent-session.ts:4819-4827) has the same shape. (2) even the newest injection differs from the previous turn's, contributing fresh uncached input tokens each turn.

**Suggestion:** inject static goal instructions once (or into the system prompt tail); carry only volatile counters — or drop counters and let the model call `goal({op:"get"})`. Alternatively supersede prior `goal-mode-context` messages on each new injection so only the latest survives.

### 4. tool-results: `read` tool exempt from artifact spill — up to 50KB×N ranges enter context with no artifact escape hatch — P2
`packages/coding-agent/src/tools/output-meta.ts:592-600`

`spillLargeResultToArtifact` explicitly skips the read tool (`if (toolName === "read") return result;`, output-meta.ts:599). Read has its own head-truncation (DEFAULT_MAX_BYTES = 50KB, streaming-output.ts:22-23), but: (1) the per-range byte budget scales up: `maxBytesForRead = Math.max(DEFAULT_MAX_BYTES, maxLines * 512)` (read.ts:1013, 1723) — a `:1-3000` selector authorizes ~1.5MB per range, and multi-range selectors multiply that with no combined cap; (2) an oversized read result has no `artifact://` reference and the configured spill threshold silently doesn't apply to the most-used tool; (3) re-reads are only reclaimed by staleness pruning which runs only past the compaction threshold.

**Suggestion:** apply the centralized spill to read results above a higher threshold (e.g. 2× normal) with head-retention semantics, or cap combined multi-range output. At minimum enforce a total byte cap across ranges in one call.

### 5. prompt-assembly: file mentions inline whole files (up to 50KB) into history with duplicate-read blindness — P2
`packages/coding-agent/src/session/messages.ts:367-386`

`@filepath` mentions are auto-read and inlined into a `fileMention` message wrapped in `<system-reminder><file>` (messages.ts:367-386). `buildTextOutput` uses `truncateHead` with the 50KB/3000-line default (file-mentions.ts:162-193), so a single mention can add ~12.5k tokens, stacking additively per prompt. No cross-check against files already in context: re-mentioning duplicates the full body. Compaction-era pruning does not reclaim these: `pruneToolOutputs` only inspects toolResult entries (pruning.ts:530-539), and the staleness index keys on tool calls, so fileMention content is invisible to it.

**Suggestion:** (a) treat fileMention bodies as prunable tool-output-equivalents in the staleness index (keyed on resolved path); (b) lower the mention inline cap below the read-tool cap; (c) when the same path was read in the last N entries, inline only the path + a note.

### 6. accounting: TaskTokenLog "Phase 0 instrumentation" exists but nothing produces it — benchmark starves on fixtures only — P2
`packages/coding-agent/src/task/types.ts:383-415`

`TaskTokenLog` is documented as the durable unit the deterministic orchestration-token benchmark consumes (types.ts:383-415), and the benchmark ships `computeTokenMetrics`/`cacheHitRate`/`assertTokenLogShape`. But zero writers exist: no code constructs or persists TaskTokenLog entries; the only inputs are hand-authored fixtures (fixtures.ts:14-73). Likewise `runOneBinary` expects a binary supporting `--fixture <id>` emitting a schema-v1 JSON report (live-runner.ts:168-180), but no CLI entry point implements it — so the "pr9-live-runner" evidence path that HELD_DEFAULT_REDUCTIONS depends on (default-reductions.ledger.ts:100-135) is unrunnable end-to-end. Real regressions in prompt-cache behavior (e.g. the date-in-prompt bust) are invisible; the held default reductions are permanently blocked on evidence that can't be produced.

**Suggestion:** wire per-turn `Usage` (already in run-collector `ChatRecord`, run-collector.ts:26-40) into persisted TaskTokenLog entries; add the `--fixture` report mode to the CLI.

### 7. compaction: chars/4 heuristic drives triggers and cut points; keepRecentTokens correction is one-directional — P2
`packages/agent/src/compaction/compaction.ts:1002-1010`

All compaction decisions run on `estimateMessageTokensHeuristic` — flat chars/4 with a fixed 1200-token image charge (compaction.ts:314-336). Two consequences: (1) `prepareCompaction` corrects `keepRecentTokens` by ratio promptTokens/estimatedTokens (compaction.ts:1002-1010) — but only when ratio > 1. When the heuristic *overestimates* (code-heavy content tokenizes below 4 chars/token), the keep-window is too small in real-token terms, so compaction cuts more history than the configured 20k `keepRecentTokens` intended — silently losing context, forcing re-reads. (2) `#checkEstimatedContextBeforePrompt` triggers threshold compaction purely off the heuristic (agent-session.ts:7201-7215), so systematic overestimate triggers early compactions — each a paid summarization + a permanent provider cache-prefix reset.

**Suggestion:** apply the ratio correction bidirectionally (clamp to [0.5, 2]); track a per-session observed bytes-per-token ratio from real `Usage` and feed it into `HEURISTIC_BYTES_PER_TOKEN`.

### 8. prompt-assembly: intent-tracing `_i` injected as REQUIRED into every tool schema — per-call output-token overhead on by default — P2
`packages/agent/src/agent-loop.ts:346-403`

`tools.intentTracing` defaults to true (settings-schema.ts:2415-2417). `normalizeTools` injects `_i: {type:"string"}` into every tool's wire schema and adds it to `required` (agent-loop.ts:346-398). Cost: (1) schema bytes: +~15-20 tokens per tool × ~15-40 tools per request; (2) output tokens: `_i` is required and ordered first, so the model must generate an intent string for **every tool call** — uncached output tokens, the most expensive class, thousands of pure-overhead tokens in tool-heavy sessions; (3) echo cost: the `_i` value is re-sent as input in every subsequent turn's history. Intents feed UI status lines/telemetry, not model behavior.

**Suggestion:** default `resolveIntentMode` to "optional" or gate on `hasUI`; subagents (`hasUI: false`, executor.ts:1300) have no user watching and are the heaviest tool users — at minimum disable intent tracing for subagent sessions.

### 9. subagents: parent receipts good, but each child re-pays a full ~20KB+ system prompt as cold uncached input — P2
`packages/coding-agent/src/task/executor.ts:1259-1315`

The receipt architecture is token-frugal on the parent side: `sanitizeTaskToolDetails` returns only receipts with preview + `agent://` outputRef (receipt.ts:102-120, 282-293), banned raw keys asserted (receipt.ts:55-74). The child side leaks: every subagent spins a full `createAgentSession` with its own `rebuildSystemPrompt` (executor.ts:1259-1315) — the base system prompt (20.1KB template + workspace tree + context files + inventories) is billed as fresh uncached input per child; the subagent template wraps rather than replaces it (executor.ts:1293-1296). With default `task.maxConcurrency` 8, one large batch pays ~8× the prefix cost, and each child's `cacheIdentity` defaults to its own session id (sdk.ts:962), so children can't share the parent's provider cache even with heavily overlapping prefix bytes.

**Suggestion:** give role-agent children a purpose-trimmed system prompt (no workflow-surface/routing/soul blocks); reuse a shared cacheIdentity for same-batch children with identical toolsets; measure with the (currently unwired) TaskTokenLog cacheWrite/cacheRead per child.

### 10. history: TTSR "keep" contextMode double-pays violating output; injections accumulate un-pruned; ttsr.enabled unenforced — P3
`docs/ttsr-injection-lifecycle.md` §4 + `packages/coding-agent/src/session/agent-session.ts:2005-2010`

`ttsr.contextMode: "keep"` leaves the aborted rule-violating partial assistant message in context and then appends the `<system-interrupt>` injection — paying for the bad output twice plus the retry regeneration. Independent of mode, hidden `ttsr-injection` custom messages accumulate: they persist as custom entries converted to user messages (messages.ts:330-341), outside pruning's reach. With `repeatMode: "after-gap"` (repeatGap 10, settings-schema.ts:1693-1695) the same rule can re-inject every ~10 turns while all prior copies remain. Also, `TtsrSettings.enabled` is loaded but never checked in runtime gating (doc "Setting caveat").

**Suggestion:** on re-injection of the same rule, supersede the previous injection message; honor `ttsr.enabled` in `checkDelta` gating; document the token cost of `contextMode: "keep"`.

### 11. prompt-assembly: append-only stable-prefix manager only auto-enabled for DeepSeek — P2
`packages/coding-agent/src/sdk.ts:625-635`

`AppendOnlyContextManager` — the harness's strongest cache-friendliness mechanism (fingerprinted systemPrompt+tools snapshot, byte-stable append-only provider message log, append-only-context.ts:26-128, 388-396) — is enabled in "auto" mode **only for `provider === "deepseek"`** (sdk.ts:625-635). All other providers rebuild `llmContext` each turn (agent-loop.ts:720-729); any incidental mutation silently busts implicit provider caches with no detection. The comment on `#lastAppliedToolSignature` (agent-session.ts:1081-1085) confirms MCP-reconnect prompt rebuilds were "the dominant cause of prompt-cache invalidation in long sessions."

**Suggestion:** default `provider.appendOnlyContext` on for all providers with prompt caching — the manager already handles compaction shrink and in-place rewrite detection (append-only-context.ts:236-262); or at minimum log fingerprint changes per session as prefix-stability instrumentation.

### 12. tool-results: spill threshold (50KB) far exceeds retained tail (20KB); head-retention off by default — P3
`packages/coding-agent/src/config/settings-schema.ts:525-560`

The truncation stack is generally good (native shell minimizer with lossless artifact splice, bash-executor.ts:333-350; OutputSink head/tail with artifact mirroring; centralized `spillLargeResultToArtifact`). Remaining gaps: (1) threshold/tail mismatch: spill threshold 50KB vs retained tailBytes=20KB — a 49KB output (~12k tokens) enters context whole with no artifact, while a 51KB output shrinks to ~5k tokens; the 20–50KB band is common for search/gh/lsp results. (2) `truncateMiddle` head retention (`tools.artifactHeadBytes`) defaults to 0 → tail-only, yet for compiler/test output the head (error summary) is the valuable half. (3) skip condition trusts `details.meta.truncation.artifactId` presence only (output-meta.ts:603-604) — fragile if a tool sets partial meta.

**Suggestion:** lower default `tools.artifactSpillThreshold` to ~25KB, default `artifactHeadBytes` to 2.5KB, add a byte-size assertion on final tool-result text in wrappedExecute as a backstop.

### 13. compaction: pruning gated behind compaction threshold — stale tool outputs ride at full cost for most of the session — P2
`packages/coding-agent/src/session/agent-session.ts:7113-7123`

The staleness-aware pruner is well designed (digest notices, 40k protect-window, 20k min-savings hysteresis, pruning.ts:1-37, 102-116) but only runs from `#pruneToolOutputs`, gated behind `shouldCompact(...)` (agent-session.ts:7115-7123, 7205-7215). The rationale is the cache-epoch invariant (rewriting sent history busts the provider prefix mid-epoch) — correct for cached input, but the trade is unmeasured: at ~10% cache-read rates, a stale 15k-token file read still costs ~1.5k token-equivalents per turn, every turn. On big-window models (200k–1M) the compaction threshold may never be crossed, so dead tool outputs are re-billed dozens of times.

**Suggestion:** add an intermediate maintenance boundary — prune when estimated stale-prunable savings exceed a threshold (say 30k tokens) even below the compaction trigger, accepting one deliberate, sanctioned cache-epoch reset; compare (cache-read rate × expected remaining turns × stale tokens) against the one-time cache-write cost.

## Positives Noted

- Receipt-only task details with banned raw-key assertion (receipt.ts) — strong anti-leak pattern
- Native shell minimizer + lossless artifact:// splice (bash-executor.ts:333-350)
- Rebuild-skip tool signature covering MCP reconnects (agent-session.ts:4152-4223)
- Staleness-aware pruning design with digest notices and protect-window hysteresis (pruning.ts)
- Emergency compaction floors (heap/providerBytes/imageBytes/messageCount) prevent OOM-by-context
- Default-reduction gate requiring benchmark + human evidence before shrinking defaults
