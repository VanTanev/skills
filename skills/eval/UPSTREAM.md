# Upstream

This skill is a changed copy of the `eval` playbook of the `poteto-mode` skill in the Cursor pstack plugin.

## Source

- Repository: https://github.com/cursor/plugins, branch `main`.
- Path: `pstack/skills/poteto-mode/playbooks/eval.md`, which is `SKILL.md` here.
- Base: `aa9d1dfec8a1e0a24e6cd71fb4f85d8ce66e75cb` (2026-12-04, "feat(pstack): add /no-prose skill, eval playbook controls, and /reframe recipe (#1422)").
  The file here is equal to upstream at this commit, except for the local changes below.
- Checked up to: `6ddd43568b1b1629fa4a51a7e834324e8fae88eb` (upstream `main`, 2026-12-18).
  Upstream has no changes to the file between its base and this commit.

`VanTanev/skills` added the copy on 2026-12-18.

## Local changes

The playbook becomes a skill that Claude Code, OpenCode, and Codex run without the rest of pstack.
The changes that are not about pstack come from the hillclimbs and evals of agent behavior that this repo's user ran before the copy, as their Fleetlog sessions show.

- Frontmatter and title: added, because a playbook has none.
  The skill is model-invoked, so `hillclimb` and `no-prose` can start it, and its description says when to use it.
- `arena`: step 4 starts fresh headless agents with `claude -p`, `codex exec`, `opencode run`, or `delegate_task` in T3 Code, and step 5 drops the pointer to the arena's Phase C, because `arena` is user-invoked here and a skill cannot start it.
  Step 4 reads the models from `~/.agents/docs/other-models.md`, as `arena` does.
- Subagents: step 4 drops the poteto-mode effort rule and the model slug for the dispatching agent.
  Step 5 starts the judge with a fresh context window, because a forked judge sees the candidates' authors.
- Transcripts: step 6 saves each candidate's transcript as it runs, in place of Cursor's `agent-transcripts/` folder, and keeps the rule against reading the transcripts of other projects.
- Clean config: step 2 starts each candidate with an empty user-level agent config, because a home's instructions, skills, and memory otherwise reach every arm, and keeps the harness outside every folder a candidate can read.
- Harness sensitivity: step 3 tightens a task that the control already passes, because an eval of `AGENTS.md` pointers scored 32/32 even with `AGENTS.md` deleted until each run got a 3-command budget.
  With a judge, step 3 also checks that the control against itself scores a tie and that a broken variant loses, as an eval of a compaction prompt did.
- Judge family: step 5 judges two model families with a third family, or with one judge from each, because two judges from different families correlated at 0.40 in an eval of a builder skill and each favored its own family.
- Linux sandboxes: step 2 points to `references/headless-sandbox.md` in this skill's folder.
  That local reference covers `bwrap` namespace and `/var/crash` masking, `GIT_CEILING_DIRECTORIES`, neutral workspace paths, staged OAuth credential hygiene, and subagent transcript collection.
- Dual-state grading: for git-backed coding tasks, step 5 grades both the working tree and `HEAD`.
  The grader copies or hardlinks gitignored fixture data into the `HEAD` checkout, so uncommitted wins and mid-edit timeouts do not skew scores.
- Subagent transcripts: step 6 keeps subagent transcripts before cleanup so contamination audits cover subagents too.
  It skips `codex exec --ephemeral` and copies `.codex/sessions/` and Claude `subagents/*.jsonl`.
- `references/headless-sandbox.md`: added as a local reference with no upstream source.
- `agents/openai.yaml`: added, with `interface` only, because the skill is model-invoked.
- `LICENSE`: added as a byte copy of upstream `pstack/LICENSE` (MIT), to keep the license notice with the copy.

This is the exact diff from upstream to this copy.
The `a/SKILL.md` side is upstream `pstack/skills/poteto-mode/playbooks/eval.md`.

```diff
--- a/SKILL.md
+++ b/SKILL.md
@@ -1,4 +1,9 @@
-### Eval
+---
+name: eval
+description: "Decide with a blinded test against a control arm whether a change to a skill, prompt, agent instructions or model makes agents do better. Use before you promote, trim or reject such a change, and to build the measurement of a hillclimb whose metric is agent behavior."
+---
+
+# Eval
 
 **You own the experiment design. Plan, blind, run, synthesize.** Scale the design to the change: skip full evals for mechanical fixes, and use only the controls that can change the merge decision.
 
@@ -15,11 +20,11 @@
 **Steps:**
 
 1. **Frame and preregister.** Freeze the variants, tasks, grading checks, exclusion rule, and promote threshold before running. Pair the variant against an unmodified control arm on identical `(task, model)` cells. Add a negative-control task when the edit could over-trigger or bloat unrelated work. For multi-part edits, run an ablation (minimal subset or leave-one-out) so dead clauses do not ride along. Define deterministic behavioral checks first; write a 3-6 criterion rubric only for subjective dimensions a judge must score, and hold both back from candidates.
-2. **Set up sanitized environments.** Per-candidate working dir with the variant in place. Plant any context an organic task would have: a project skeleton, the skills the candidate would naturally read.
-3. **Author organic prompts.** Use what a user would type. No leakage of what's being measured. Pilot baseline once to rule out ceiling or floor effects before scaling up.
-4. **Spawn N parallel candidates** on different models per the **arena** skill's Phase B. Each works in its own sanitized dir with the same prompt per `(task, model)` cell. Run `k >= 2` independent trials per cell when stochastic variance could flip the verdict (report spread or `pass^k`, and call gaps inside noise inconclusive). Pick each subagent's reasoning level for the job, per the Subagents section. An agent that only dispatches, polls, or packs results runs on `claude-opus-5-5-medium-fast`.
-5. **Grade deterministically first, then spawn one blinded judge** from a vendor other than yours, per the **arena** skill's Phase C (skip the judge when deterministic checks decide the outcome). Judge sees outputs by sanitized label and the subjective rubric only. Never a model name.
-6. **Verify manipulation adherence and zero contamination from transcripts, not self-report.** Read each candidate's local transcript under the active workspace's `agent-transcripts/` directory (the system prompt names this path). Do not glob across `~/.cursor/projects/*/`. That crosses workspace boundaries and reads private chats from unrelated projects. Confirm treatment opened the variant and control never read sibling variants, git history, or other runs. Grade chain-following from the files really read plus output shape, never self-report. When dropouts or non-adherence occur, report intention-to-treat totals over all assigned runs before any per-protocol slice.
+2. **Set up sanitized environments.** Per-candidate working dir with the variant in place. Plant any context an organic task would have: a project skeleton, the skills the candidate would naturally read. Start each candidate with an empty user-level agent config, so the home's own instructions, skills, and memory reach no arm. Keep the harness, keys, and results outside every directory a candidate can read. When running headless CLI sandboxes on Linux, read `references/headless-sandbox.md` in this skill's folder.
+3. **Author organic prompts.** Use what a user would type. No leakage of what's being measured. Pilot the control once to rule out ceiling or floor effects before scaling up: if the control already passes everything, tighten the task (a smaller tool budget, a harder case) until the arms can differ. When a judge scores the arms, also prove the harness can see a difference: the control against itself scores a tie, and the control against a deliberately broken variant loses clearly.
+4. **Spawn N parallel candidates** on different models, read from `~/.agents/docs/other-models.md`. Each works in its own sanitized dir with the same prompt per `(task, model)` cell, as a fresh headless agent: `claude -p`, `codex exec`, or `opencode run`, or `delegate_task` in T3 Code. Run `k >= 2` independent trials per cell when stochastic variance could flip the verdict (report spread or `pass^k`, and call gaps inside noise inconclusive).
+5. **Grade deterministically first, then spawn one blinded judge** with a fresh context window, from a vendor other than yours (skip the judge when deterministic checks decide the outcome). Judge sees outputs by sanitized label and the subjective rubric only. Never a model name. A judge favors its own model family: when the candidates come from two families, judge with a third family, or with one judge from each family, and report how well the judges agree. For git-backed coding tasks, grade both the working tree and `HEAD` (copying or hardlinking gitignored fixture data into the `HEAD` checkout) so uncommitted wins and mid-edit timeouts do not skew scores.
+6. **Verify manipulation adherence and zero contamination from transcripts, not self-report.** Save each candidate's transcript as it runs (`claude -p --output-format stream-json`, `codex exec --json`, or `t3_thread_read` on a T3 child), and read only those. Preserve subagent transcripts before cleanup (skip `codex exec --ephemeral`, and copy `.codex/sessions/` and Claude `subagents/*.jsonl`) so contamination audits cover subagents too. Never search the transcript folders of other projects: they hold private chats from unrelated work. Confirm treatment opened the variant and control never read sibling variants, git history, or other runs. Grade chain-following from the files really read plus output shape, never self-report. When dropouts or non-adherence occur, report intention-to-treat totals over all assigned runs before any per-protocol slice.
 7. **Read every candidate output yourself** end to end. Compare to the judge's verdict. Disagreement means a model is biased or the rubric is ambiguous. When output quality is human-read prose or judgment, include blinded baseline-vs-variant pairs so the operator can judge quality directly. Synthesize.
 
 **Reply:** variant under test, checks and rubric, per-candidate notes, judge's verdict (if run), blinded pairs (when prose or judgment matters), your synthesis, and a recommendation for whether to promote, trim, or reject the variant.
```

## Update procedure

1. In an up-to-date clone of https://github.com/cursor/plugins, run `git diff <checked-up-to>..origin/main -- pstack/skills/poteto-mode/playbooks/eval.md pstack/LICENSE`.
   If the diff is empty, set "Checked up to" to the `origin/main` SHA and date, and stop.
2. In this directory, run `git -C <clone> show origin/main:pstack/skills/poteto-mode/playbooks/eval.md > SKILL.md`, and copy `pstack/LICENSE` to `LICENSE`.
   Keep `UPSTREAM.md`, `agents/openai.yaml`, and `references/headless-sandbox.md`.
3. Re-apply the local changes: in this directory, run `sed -n '/^```diff$/,/^```$/p' UPSTREAM.md | sed '1d;$d' | patch -p1`.
   If a hunk fails, apply that change by hand from the list above.
4. In this file, replace the diff with the output of `diff -u --label a/SKILL.md --label b/SKILL.md <(git -C <clone> show origin/main:pstack/skills/poteto-mode/playbooks/eval.md) SKILL.md`, and set "Base" and "Checked up to" to the new upstream SHA and date.
