---
name: eval
description: "Decide with a blinded test against a control arm whether a change to a skill, prompt, agent instructions or model makes agents do better. Use before you promote, trim or reject such a change, and to build the measurement of a hillclimb whose metric is agent behavior."
---

# Eval

**You own the experiment design. Plan, blind, run, synthesize.** Scale the design to the change: skip full evals for mechanical fixes, and use only the controls that can change the merge decision.

**Non-negotiables for blinding:**

- No `eval`, `test`, `judge`, `experiment`, `rubric`, `score`, `compare`, `benchmark`, `candidate`, or `arena` in any directory, file, or prompt the candidate sees.
- The candidate prompt looks like an organic user request. State the goal, not the meta.
- No chain-eliciting cues. Don't ask the candidate to list which skills, principles, or files they applied. Ask for design notes generally and grade chain-following from code shape, not self-report.
- Sanitize directory and slug names. Use project-shaped names a user might pick.
- Don't tell the candidate other candidates exist.
- The judge can know it's judging but sees outputs by sanitized label only, never by model name.
- Comparing two variants: one judge scores both sets in a single pass on one scale, blind to which set each output came from. For pairwise judging, swap A/B order across two passes (count order flips as ties) to cancel position bias, and check whether winners are simply longer (verbosity bias).

**Steps:**

1. **Frame and preregister.** Freeze the variants, tasks, grading checks, exclusion rule, and promote threshold before running. Pair the variant against an unmodified control arm on identical `(task, model)` cells. Add a negative-control task when the edit could over-trigger or bloat unrelated work. For multi-part edits, run an ablation (minimal subset or leave-one-out) so dead clauses do not ride along. Define deterministic behavioral checks first; write a 3-6 criterion rubric only for subjective dimensions a judge must score, and hold both back from candidates.
2. **Set up sanitized environments.** Per-candidate working dir with the variant in place. Plant any context an organic task would have: a project skeleton, the skills the candidate would naturally read. Start each candidate with an empty user-level agent config, so the home's own instructions, skills, and memory reach no arm. Keep the harness, keys, and results outside every directory a candidate can read. When running headless CLI sandboxes on Linux, read `references/headless-sandbox.md` in this skill's folder.
3. **Author organic prompts.** Use what a user would type. No leakage of what's being measured. Pilot the control once to rule out ceiling or floor effects before scaling up: if the control already passes everything, tighten the task (a smaller tool budget, a harder case) until the arms can differ. When a judge scores the arms, also prove the harness can see a difference: the control against itself scores a tie, and the control against a deliberately broken variant loses clearly.
4. **Spawn N parallel candidates** on different models, read from `~/.agents/docs/other-models.md`. Each works in its own sanitized dir with the same prompt per `(task, model)` cell, as a fresh headless agent: `claude -p`, `codex exec`, or `opencode run`, or `delegate_task` in T3 Code. Run `k >= 2` independent trials per cell when stochastic variance could flip the verdict (report spread or `pass^k`, and call gaps inside noise inconclusive).
5. **Grade deterministically first, then spawn one blinded judge** with a fresh context window, from a vendor other than yours (skip the judge when deterministic checks decide the outcome). Judge sees outputs by sanitized label and the subjective rubric only. Never a model name. A judge favors its own model family: when the candidates come from two families, judge with a third family, or with one judge from each family, and report how well the judges agree. For git-backed coding tasks, grade both the working tree and `HEAD` (copying or hardlinking gitignored fixture data into the `HEAD` checkout) so uncommitted wins and mid-edit timeouts do not skew scores.
6. **Verify manipulation adherence and zero contamination from transcripts, not self-report.** Save each candidate's transcript as it runs (`claude -p --output-format stream-json`, `codex exec --json`, or `t3_thread_read` on a T3 child), and read only those. Preserve subagent transcripts before cleanup (skip `codex exec --ephemeral`, and copy `.codex/sessions/` and Claude `subagents/*.jsonl`) so contamination audits cover subagents too. Never search the transcript folders of other projects: they hold private chats from unrelated work. Confirm treatment opened the variant and control never read sibling variants, git history, or other runs. Grade chain-following from the files really read plus output shape, never self-report. When dropouts or non-adherence occur, report intention-to-treat totals over all assigned runs before any per-protocol slice.
7. **Read every candidate output yourself** end to end. Compare to the judge's verdict. Disagreement means a model is biased or the rubric is ambiguous. When output quality is human-read prose or judgment, include blinded baseline-vs-variant pairs so the operator can judge quality directly. Synthesize.

**Reply:** variant under test, checks and rubric, per-candidate notes, judge's verdict (if run), blinded pairs (when prose or judgment matters), your synthesis, and a recommendation for whether to promote, trim, or reject the variant.
