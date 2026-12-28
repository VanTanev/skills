# Upstream

This skill is a vendored copy of the `hillclimb` playbook of the `poteto-mode` skill in the Cursor pstack plugin, with the `principle-prove-it-works` skill as a reference.

## Source

- Repository: https://github.com/cursor/plugins, branch `main`.
- Paths:
  - `pstack/skills/poteto-mode/playbooks/hillclimb.md`, which is `SKILL.md` here.
  - `pstack/skills/principle-prove-it-works/SKILL.md`, which is `references/prove-it-works.md` here.
- Base of `SKILL.md`: `2f87c854fe3e2fcda44ca86b46ede35aad3c46b7` (2026-11-16, "feat(pstack): shorter skill texts, worker.md, and Opus-first routing capped at xhigh (#1249)").
- Base of `references/prove-it-works.md`: `2f87c854fe3e2fcda44ca86b46ede35aad3c46b7` (2026-11-16, "feat(pstack): shorter skill texts, worker.md, and Opus-first routing capped at xhigh (#1249)").
  The files here are equal to upstream at these commits, except for the local changes below.
- Checked up to: `792440e8a560a4a3f63748cdee70491ecd412982` (upstream `main`, 2026-11-20).
  Upstream has no changes to either file between its base and this commit.

`VanTanev/skills` added the copy on 2026-10-14.
It was updated to upstream #1249 on 2026-11-21.
That update brings the shorter `prove-it-works` and a new model slug in step 5, which this copy drops.

## Local changes

The playbook becomes a skill that Claude Code, OpenCode, and Codex run without the rest of pstack.

- Frontmatter and title: added, because a playbook has none.
  The skill is model-invoked, and its description says when to use it.
- Playbook links: "A one-off fix is Bug fix or Perf issue." becomes "A one-off fix needs no loop.", and step 8 ships "the way the repo ships: a push or a PR" in place of the Opening a PR playbook.
  Step 4 gives the seven performance mantras inline, in place of a pointer to step 2 of the Perf issue playbook.
  Step 5 wakes "on the event you wait for", in place of the wake mechanism of the Autonomous run playbook, which uses the Cursor `/loop`.
- `how`: step 1 reads "the code that produces the metric end to end", because `how` starts Cursor model roles that this repo does not have.
- `show-me-your-work`: step 3 opens "a decision log" directly, because the playbook already gives its own columns.
- `prove-it-works`: the core discipline points to `references/prove-it-works.md` in this skill's folder, a byte copy of the upstream principle skill with its frontmatter.
- `benchmark-checklist`: step 2 calls the Skill tool with `benchmark-checklist`, which this repo has as a model-invoked skill.
- `eval`: step 2 calls the Skill tool with `eval` when the metric is agent behavior. Earlier hillclimbs on skills and prompts each built their own blinding, judges and harness checks, and the ones that skipped them could not tell the arms apart or had judges that favored their own model family.
- Principle links: the links to `build-the-lever`, `guard-the-context-window`, `separate-before-serializing-shared-state`, `sequence-verifiable-units`, and `laziness-protocol` are removed, because the sentence before each link already states the rule.
  Step 5 keeps the reason of `guard-the-context-window` as "so your context holds the loop, not the code".
- Subagents: step 5 drops the model slug and the poteto-mode effort rule.
  Its subagent starts with a fresh context window, because Claude Code and Codex can both fork the parent conversation into a subagent, and a forked subagent gets the whole loop.
- Parallel attempts: step 5 adds "measure each one alone: parallel runs on one machine measure each other's load".
- Holdout: step 1 splits labeled or sampled data into a dev set for the loop and a held-out test set, and step 7 scores the baseline and the final version on the test set once.
  The Reply adds the test score.
  Without a holdout, a loop on a labeled score fits the dev set.
- `agents/openai.yaml`: added, with `interface` only, because the skill is model-invoked.
- Bounds and target: step 1 estimates the physical or structural lower bound and sets an ambitious stretch target of 97 to 99 percent of the bound when the user gives no target, so the loop does not stop early after beating a comfortable self-set target.
- Small-dataset grouped CV: step 1 skips carving out an extra nested holdout when a frozen measurement command already runs grouped cross-validation on fewer than 1,000 labeled items, and step 5 gates changes with multi-split grouped CV instead.
- Iteration and overfitting: step 4 ties hypotheses to per-item errors and the gap to the structural bound.
  Step 5 separates measurement noise from sample overfitting, adds fast proxy screening, allows one targeted repair when a structural change trips one secondary guard, and leaves `git status` clean with working tree matching `HEAD`.
- Amnesia and shackles: step 6 adds a mandatory three-lens blind amnesia pass on plateaus and a separate final pass on `HEAD` before stopping, using read-only reviewers without parent history (`fork_turns="none"` or `Explore`) on a temp snapshot without `.git` or `decision.tsv`.
  Before writing any reviewer brief, the coordinator strips every assumption or soft limit that the README or measurement command does not enforce, and states that everything outside those hard constraints is replaceable.
- Optional `swarm-research` escalation: step 6 allows one optional escalation to `swarm-research` when native amnesia stalls on an open literature-rich problem, using a code-only snapshot without `data/`, `.git`, or `decision.tsv`, pre-authorized `other-models.md` providers, `file:line` citations, and no artificial track or word caps.
- Reply: adds the structural bound and the amnesia pass findings to the closing summary.
- `LICENSE`: added as a byte copy of upstream `pstack/LICENSE` (MIT), to keep the license notice with the copy.

This is the exact diff from upstream to this copy.
The `a/SKILL.md` side is upstream `pstack/skills/poteto-mode/playbooks/hillclimb.md`.
`references/prove-it-works.md` is equal to upstream, so it has no diff.

```diff
--- a/SKILL.md
+++ b/SKILL.md
@@ -1,21 +1,30 @@
-### Hillclimb
+---
+name: hillclimb
+description: "Improve one measured number in a loop against a target: one change, one measurement, keep or revert. Use when a metric must move over many attempts (latency, throughput, precision, recall, a score), or when a matcher or ranker needs tuning."
+---
 
-**You own the metric and the experiment's integrity. Supervise and review. Delegate the attempts.** For sustained, iterative improvement of one measurable thing against a target. A one-off fix is Bug fix or Perf issue. This is the loop.
+# Hillclimb
 
-Core discipline: one change, one measurement, keep or revert. Never stack untested changes, and never claim a win from code inspection (the **prove-it-works** principle skill).
+**You own the metric and the experiment's integrity. Supervise and review. Delegate the attempts.** For sustained, iterative improvement of one measurable thing against a target. A one-off fix needs no loop. This is the loop.
 
-1. Ground the workload and architecture before choosing the metric. Trace the target, name the realistic workload dimensions that can move the result (data size, history, state, concurrency), and select a case that reproduces the user's complaint. If no case reproduces it, fix the repro instead of hillclimbing. Then fix one metric, the direction that counts as better, and a checkable stop predicate that pairs a target with a floor on attempts so a lucky early win can't end the run (the example "at least 50% better than baseline and at least 10 iterations" is this shape). Use the user's numbers when given, otherwise agree them.
-2. Build the measurement harness, prove its sensitivity, then freeze it (the **build-the-lever** principle skill). Run contrasting realistic workloads and confirm the target case reproduces the symptom while easier cases separate as expected. If the harness cannot distinguish them, revise the workload or metric. Vet the harness with the **benchmark-checklist** skill before you freeze it, and make it print its error count and a count of the work done. Once frozen, one repeatable command emits the metric, sampled enough to clear the noise (median of N, not a single run). Record the baseline metric and a green run of the regression gate (the tests that must keep passing) before any change.
-3. Open the decision log via the **show-me-your-work** skill. A `decision.tsv`, one row per attempt: id, hypothesis, change, before, after, delta, tests, verdict (kept or reverted), note. Read it before each attempt. Keep it out of the tree (gitignored).
-4. Ground each hypothesis in the architecture model from step 1, so it names a specific mechanism ("defer X off the boot path because it blocks first paint"), not "try memoizing something". For a perf metric, order hypotheses by the performance mantras in step 2 of the Perf issue playbook (`playbooks/perf-issue.md`). Borrow only their order, not that step's stop rule.
+Core discipline: one change, one measurement, keep or revert. Never stack untested changes, and never claim a win from code inspection. Before the first keep, read `references/prove-it-works.md` in this skill's folder.
+
+1. Ground the workload, architecture, and structural bound before choosing the metric. Read the code that produces the metric end to end, name the realistic workload dimensions that move the result (data size, history, state, concurrency), estimate the physical or structural lower bound (engine/resource limits or irreducible error floor), and pick a case that reproduces the user's complaint. If no case reproduces it, fix the repro instead of hillclimbing. Fix one metric, the direction that counts as better, and a checkable stop predicate pairing an ambitious target with an attempt floor (at least 10 iterations). Use the user's target when given (and keep raising it toward the bound if beaten early); when the user gives no target, set an ambitious stretch target right up against the structural bound (97–99% of the bound, e.g., 0.97–0.99 on a [0, 1] score, or within 1–3% of the physical/theoretical floor) — never pick a comfortable target you expect to clear and coast to an early exit.
+   For a score on labeled or sampled data, split the data before the first measurement into a dev set for the loop and a stratified held-out test set that no attempt, hypothesis, or subagent sees. When a frozen harness already runs grouped cross-validation on a small dataset (<1,000 labeled items), skip carving out an extra nested holdout and gate changes with multi-split grouped CV instead.
+2. Build the measurement harness, prove its sensitivity, then freeze it. Run contrasting realistic workloads to confirm the target case reproduces the symptom while easier cases separate cleanly; revise the workload or metric if it cannot. If the metric is agent behavior (a skill, prompt, or instructions), call the Skill tool with `eval` and build a blinded harness with a control arm and transcript checks. Before freezing the harness, call the Skill tool with `benchmark-checklist` to vet it, and print its error count and work count. Once frozen, one repeatable command emits the metric across enough repeats to clear noise (median of N). Record the baseline metric and a green regression gate before changing code.
+3. Open a gitignored `decision.tsv` with one row per attempt: id, hypothesis, change, before, after, delta, tests, verdict (kept or reverted), note. Read it before each attempt.
+4. Ground each hypothesis in the architecture, per-item errors, and the gap to the structural bound. Inspect failing cases, false positives/negatives, or bottleneck utilization after each measurement so every attempt targets a specific mechanism ("defer X off the boot path because it blocks first paint"). Far from the bound, improve scheduling or batch knob sweeps into one fast scripted search (counted as one attempt); close to the bound, change the mechanism class or operation mix instead of tweaking knobs. For perf metrics, order hypotheses cheapest first: don't do it, do it once, do it less, do it later, do it when nobody waits, do it concurrently, do it cheaper.
 5. Loop, one hypothesis per iteration:
-   - Hand the change to a subagent using your configured hillclimb model (default `claude-opus-5-5-xhigh-fast`) with a tight scope. Pick each subagent's reasoning level for the job, per the Subagents section. Supervise and review the diff rather than typing it (the **guard-the-context-window** principle skill). When several independent hypotheses are live, fan them to parallel subagents, each in its own worktree (the **separate-before-serializing-shared-state** principle skill).
-   - Measure before and after with the frozen harness, and run the regression gate.
-   - Accept only when the metric moves past noise and the gate stays green. Otherwise revert the change in full. A tweak that "might help" is not kept.
-   - One commit per accepted fix, staging only the files you changed (`git add <files>`, never `-A`). Log the row either way, kept or reverted.
-   Each iteration ends in a check before the next begins (the **sequence-verifiable-units** principle skill). If the run is unattended, borrow only the wake mechanism from the Autonomous run playbook (`playbooks/autonomous-run.md`), not its stop rule.
-6. Push past the first plateau. On a stall, several rejects in a row, pivot category, combine near-misses, re-read the source, or try something more radical before concluding the hill is climbed. Correctness and simplicity outrank the number. Revert a win that breaks behavior, and keep a simplification that holds the number (the **laziness-protocol** principle skill).
-7. Stop when the predicate is met, or when the remaining ideas are marginal and not worth their cost. Don't relax the predicate to meet it, and don't quit while cheap untried hypotheses remain. If you are stuck, surface it instead of spinning.
-8. Run **Opening a PR** with the accepted commits stacked in the order they landed.
+   - Delegate each hypothesis to a tightly scoped fresh-context subagent and review the diff yourself so your context holds the loop, not the code. When several independent hypotheses are live, run them in parallel worktrees rather than queuing long sequential workers, and measure each candidate alone so parallel runs never distort timings. When the frozen harness is slow, screen candidates on a fast faithful proxy before final measurement.
+   - Measure before and after with the frozen harness and run the regression gate.
+   - Accept only when the primary metric moves past noise and the gate stays green; otherwise revert in full. Distinguish measurement noise (noisy timers need repeated runs) from sample overfitting (a deterministic score has zero repeat variance yet still overfits single-case or high-variance tweaks — require movement on the primary metric across multiple independent cases or fresh CV splits, prefer simpler diffs, and keep the primary metric ahead of secondary guards). Exception: when a structural change improves the bound or fixes a target failure mode but trips one secondary constraint (such as register pressure or a guard), allow one targeted repair attempt before reverting.
+   - Make one commit per accepted fix (`git add <files>`, never `-A`), leave `git status` clean with working tree matching `HEAD`, and reserve the final minutes to verify and report. Log every row, kept or reverted.
+   Each iteration ends in a check before the next begins. If unattended, wake on the completion event with a long time-based heartbeat as fallback.
+6. Push past plateaus with a mandatory **amnesia pass**. Declare a plateau only after distinct mechanism classes fail (not parameter variants), and test combinations of near-misses that failed a guard alone.
+   **Amnesia pass:** run a mid-climb pass after 3 consecutive reverts (counting variants a subagent rejected) or 4+ local-tweak rows gaining <0.5% relative on a frozen architecture (the attempt floor never delays it), **and** run a separate final pass on the current `HEAD` code right before stopping whenever any kept change landed since the last pass (an earlier pass does not satisfy the stop check). For each pass, copy only the current code, README, and measurement script into a clean temp snapshot (no `.git`, no `decision.tsv`), and point one focused burst of 3 fresh read-only reviewers with no parent history (e.g., `fork_turns="none"` or a read-only `Explore` subagent) at that snapshot along all 3 disjoint lenses: (1) representation/features, (2) core algorithm/operation mix, and (3) failure modes/guardrails (testing undocumented assumptions, edge cases, and train-vs-val shift). Before writing any brief for amnesia reviewers or `swarm-research`, strip every constraint, preference, or scope limit not explicitly enforced by the README or measurement harness — zero attempt history, zero "keep/avoid X" hints, and zero self-imposed architecture, feature, or speed shackles. Give them **only** the snapshot path, problem goal, current metric, structural bounds, target, and true hard constraints, explicitly note that everything in the current code outside those hard constraints is replaceable, and instruct them to stay strictly inside the snapshot path without opening the live repo or `decision.tsv`. Synthesize their proposals before checking `decision.tsv`; treat any independently rediscovered idea as a signal that earlier wins shifted the limiter or the first attempt was flawed. Keep reviewers strictly read-only and implement accepted ideas in the main loop or dedicated coding workers. If a native amnesia pass genuinely stalls on an open literature-rich problem (ML, ranking, retrieval, or algorithms), you may escalate once to the `swarm-research` skill in a separate thread against a **code-only clean temp snapshot** (code, README, and measurement script only — no `.git`, no `decision.tsv`, and no `data/` or private dataset files; calling the user's configured `other-models.md` providers on that code-only snapshot is already user-authorized and budgeted). Pass that same shackle-free problem statement and snapshot path (requiring every worker to read the snapshot code and cite `file:line`, without imposing artificial track, word, or web-call caps or "finish promptly" rush limits), and test its top falsification proposals in the loop; this escalation is optional and never mandatory before stopping.
+   Correctness and simplicity outrank the number: revert wins that break behavior, and keep simplifications that hold the number.
+7. Stop only after completing the final `HEAD` amnesia pass and confirming the predicate is met or remaining mechanism classes are marginal. Keep the predicate fixed, and keep going while a named untried mechanism class or guardrail room remains; if truly stuck, surface it instead of spinning.
+   With a held-out test set, score baseline and final once after stopping. Report if test trails dev substantially, and never tune against the test set.
+8. Ship accepted commits in the order they landed, the way the repo ships: a push or a PR.
 
-**Reply:** the metric and target, baseline to final with the percent delta, iterations run (kept vs reverted), each accepted fix on one line, the `decision.tsv` path, and the best idea you would try next if pushed further.
+**Reply:** the metric, bound, and target, baseline to final with percent delta, held-out test scores if present, iterations run (kept vs reverted), each accepted fix on one line, the amnesia pass findings (and what they unlocked), the `decision.tsv` path, and the best idea to try next if pushed further.
```

## Update procedure

1. In an up-to-date clone of https://github.com/cursor/plugins, run `git diff <checked-up-to>..origin/main -- pstack/skills/poteto-mode/playbooks/hillclimb.md pstack/skills/principle-prove-it-works/ pstack/LICENSE`.
   If the diff is empty, set "Checked up to" to the `origin/main` SHA and date, and stop.
2. In this directory, run `git -C <clone> show origin/main:pstack/skills/poteto-mode/playbooks/hillclimb.md > SKILL.md` and `git -C <clone> show origin/main:pstack/skills/principle-prove-it-works/SKILL.md > references/prove-it-works.md`, and copy `pstack/LICENSE` to `LICENSE`.
   Keep `UPSTREAM.md` and `agents/openai.yaml`.
3. Re-apply the local changes: in this directory, run `sed -n '/^```diff$/,/^```$/p' UPSTREAM.md | sed '1d;$d' | patch -p1`.
   If a hunk fails, apply that change by hand from the list above.
4. In this file, replace the diff with the output of these two commands, in this order:
   `diff -u --label a/SKILL.md --label b/SKILL.md <(git -C <clone> show origin/main:pstack/skills/poteto-mode/playbooks/hillclimb.md) SKILL.md` and
   `diff -u --label a/references/prove-it-works.md --label b/references/prove-it-works.md <(git -C <clone> show origin/main:pstack/skills/principle-prove-it-works/SKILL.md) references/prove-it-works.md`.
   Set both bases and "Checked up to" to the new upstream SHA and date.
