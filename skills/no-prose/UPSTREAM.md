# Upstream

This skill is a changed copy of `no-prose` from the Cursor pstack plugin, with the text of `principle-encode-lessons-in-structure`.

## Source

- Repository: https://github.com/cursor/plugins, branch `main`.
- Paths: `pstack/skills/no-prose/SKILL.md`, and `pstack/skills/principle-encode-lessons-in-structure/SKILL.md` for the rule in step 2.
- Base of `no-prose`: `aa9d1dfec8a1e0a24e6cd71fb4f85d8ce66e75cb` (2026-12-04, "feat(pstack): add /no-prose skill, eval playbook controls, and /reframe recipe (#1422)").
  The file here is equal to upstream at this commit, except for the local changes below.
- Base of `principle-encode-lessons-in-structure`: `08bd59b37834550f5e8fa0bb5e8852204a7534cf` (2026-10-12, "refactor(pstack): cut unneeded sections from seven skills (#571)").
- Checked up to: `6ddd43568b1b1629fa4a51a7e834324e8fae88eb` (upstream `main`, 2026-12-18).
  Upstream has no changes to either file between its base and this commit.

`VanTanev/skills` added the copy on 2026-12-18.

## Local changes

All changes let Claude Code, OpenCode, and Codex run the skill without the rest of pstack.

- Invocation: user-invoked, as upstream.
  The description drops "Use for /no-prose.", because the description of a user-invoked skill here is a one-line summary for a person.
  `metadata` adds `opencode/autoinvoke: false`, and `agents/openai.yaml` sets `allow_implicit_invocation: false`, as the other user-invoked skills of this repo do.
- Paths: step 1 lists skills under `.agents/skills/**` and `.claude/skills/**`, and rules in general, in place of `.cursor/rules/**` and `.cursor/skills/**`.
- `principle-encode-lessons-in-structure`: step 2 states the rule and its corollary in place of the pointer, because this repo does not vendor the principle skills.
  Its sentence for lessons that need judgment becomes the last sentence of step 2's item 4.
- Eval: step 3 calls the Skill tool with `eval`, this repo's copy of the poteto-mode eval playbook, in place of a link to that playbook.
- Cost: step 3 asks the user before the first run, with an estimate of the cost of all runs, because an ablation eval takes 9 or more agent runs for each task.
- `LICENSE`: added as a byte copy of upstream `pstack/LICENSE` (MIT), to keep the license notice with the copy.

This is the exact diff of `SKILL.md` from upstream `no-prose` at the base to this copy:

```diff
--- a/SKILL.md
+++ b/SKILL.md
@@ -1,7 +1,9 @@
 ---
 name: no-prose
-description: "Audit unstructured agent-facing prose, replace enforceable rules with code, types, lints, and tests, and prune remaining text by blinded ablation. Use for /no-prose."
+description: "Audit unstructured agent-facing prose, replace enforceable rules with code, types, lints, and tests, and prune remaining text by blinded ablation."
 disable-model-invocation: true
+metadata:
+  opencode/autoinvoke: false
 ---
 
 # No prose
@@ -12,22 +14,22 @@
 
 ## 1. Inventory and classify
 
-List every unstructured agent-facing file in scope, including `AGENTS.md`, `CLAUDE.md`, `.cursor/rules/**`, `.cursor/skills/**`, and architecture or spec docs. For multi-file audits, record each file's byte size and total bytes before and after edits. Classify each individual claim, not just whole files, into restates code or types, mechanically enforceable, or irreducible judgment call.
+List every unstructured agent-facing file in scope, including `AGENTS.md`, `CLAUDE.md`, skills (`.agents/skills/**`, `.claude/skills/**`), rules, and architecture or spec docs. For multi-file audits, record each file's byte size and total bytes before and after edits. Classify each individual claim, not just whole files, into restates code or types, mechanically enforceable, or irreducible judgment call.
 
 ## 2. Enforce first and delete dead prose
 
-Apply the **principle-encode-lessons-in-structure** skill before ablating any prose.
+The instruction is the symptom: encode a lesson as a lint, metadata flag, runtime check, or script instead of more text, and once the structural fix exists, keep only the structural fix.
 
 1. Delete claims that restate code, types, package scripts, or rules an existing linter or compiler check already enforces.
 2. Convert remaining mechanically enforceable claims in scope into types, typed APIs, lints whose error messages name the replacement, or tests. Verify each new check fails on a real violation, then delete the replaced prose completely. Never leave duplicate prose beside the check.
 3. Never delete an operational, runtime, or security rule based on a speculative sketch for code you did not inspect or edit. Keep operational, risk, and policy guardrails until real enforcing code exists and passes verification.
-4. Shrink always-on root files such as `AGENTS.md` and `CLAUDE.md` to concise survivors that checks cannot catch. Keep task-specific judgment calls in on-demand skills or path-scoped rules instead of moving them into always-on root files.
+4. Shrink always-on root files such as `AGENTS.md` and `CLAUDE.md` to concise survivors that checks cannot catch. Keep task-specific judgment calls in on-demand skills or path-scoped rules instead of moving them into always-on root files. A judgment call that cannot be encoded stays as prose: make it more prominent, and add an example of the failure it prevents.
 
 If zero prose survives Step 2, or if you are reviewing a single short file whose only survivors are concise unencodable operational or policy guardrails, stop here and reply concisely without adding an ablation section or byte-count ceremony. When the caller only asked for an audit and pruned files across multiple docs, close with a brief next-step pointer to Step 3 for the surviving prose instead of padding the reply with an unrun plan.
 
 ## 3. Run a blinded ablation eval on surviving prose
 
-Follow the [Eval playbook](../poteto-mode/playbooks/eval.md) of the **poteto-mode** skill for blinding and grading hygiene whenever surviving prose remains to justify.
+Call the Skill tool with `eval` for blinding and grading hygiene whenever surviving prose remains to justify. Before the first run, estimate the cost of all runs and get the user's go-ahead.
 
 1. Pick 1 or 2 representative real tasks from the repository, each with an objective rubric and automated stress or probe tests.
 2. Pre-register the prune rule before running any arm. For example, drop the larger text set unless its median beats the smaller set by at least 2 points with no probe regressions.
```

## Update procedure

1. In an up-to-date clone of https://github.com/cursor/plugins, run `git diff <checked-up-to>..origin/main -- pstack/skills/no-prose/ pstack/skills/principle-encode-lessons-in-structure/ pstack/LICENSE`.
   If the diff is empty, set "Checked up to" to the `origin/main` SHA and date, and stop.
2. In this directory, run `git -C <clone> show origin/main:pstack/skills/no-prose/SKILL.md > SKILL.md`, and copy `pstack/LICENSE` to `LICENSE`.
   Keep `UPSTREAM.md` and `agents/openai.yaml`.
3. Re-apply the local changes: in this directory, run `sed -n '/^```diff$/,/^```$/p' UPSTREAM.md | sed '1d;$d' | patch -p1`.
   If a hunk fails, apply that change by hand from the list above.
4. In this file, replace the diff with the output of `diff -u --label a/SKILL.md --label b/SKILL.md <(git -C <clone> show origin/main:pstack/skills/no-prose/SKILL.md) SKILL.md`, and set the bases and "Checked up to" to the new upstream SHA and date.
   If `principle-encode-lessons-in-structure` changed, update step 2 by hand.
