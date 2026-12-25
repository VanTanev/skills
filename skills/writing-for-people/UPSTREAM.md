# Upstream

This skill is a changed copy of `technical-writing` from the Cursor pstack plugin, with the `unslop` skill as a reference.
The agent starts it before it writes text that people read outside the chat.

## Source

- Repository: https://github.com/cursor/plugins, branch `main`.
- Paths:
  - `pstack/skills/technical-writing/SKILL.md`, which is `SKILL.md` here.
  - `pstack/skills/unslop/SKILL.md`, which is `references/unslop.md` here.
- Base of `SKILL.md`: `2f87c854fe3e2fcda44ca86b46ede35aad3c46b7` (2026-11-16, "feat(pstack): shorter skill texts, worker.md, and Opus-first routing capped at xhigh (#1249)").
- Base of `references/unslop.md`: `2f87c854fe3e2fcda44ca86b46ede35aad3c46b7` (2026-11-16, "feat(pstack): shorter skill texts, worker.md, and Opus-first routing capped at xhigh (#1249)").
  The files here are equal to upstream at these commits, except for the local changes below.
- Checked up to: `792440e8a560a4a3f63748cdee70491ecd412982` (upstream `main`, 2026-11-20).

## Local changes

- Name and title: `writing-for-people`, because the copy is model-invoked and covers text that people read, and upstream `technical-writing` is user-invoked.
  The name pairs with Matt Pocock's `writing-for-agents`, which covers text that agents read.
- Frontmatter: no `disable-model-invocation`, so the agent can start the skill.
  The description names each kind of text that triggers it, design rationales and the text of published HTML pages included.
- The intro says to run the check at the end.
- `unslop`: the "Apply the **unslop** skill" bullet in "Voice and repo specifics" becomes the first step of "Check the text before you publish it".
  The step reads `references/unslop.md` in this skill's folder and ends on a completion criterion, because agents skipped the bullet.
  `unslop` is user-invoked, and another skill cannot start it, so `references/unslop.md` is a copy of the upstream skill, with its frontmatter and rule 34 added.
  The path is relative to the skill's folder, because Claude Code does not replace a `{SKILLBASE}` placeholder.
- Rule 34: added, because rule 32 bans figurative verbs in general and agents still wrote stock figures such as `That changes the picture`.
  If upstream adds its own rule 34, give this one the next free number, here and in `check_text.py`.
- `swarm`: "swarm logs" becomes "agent logs", because this repo does not vendor `swarm`.
- Indentation: "Indent code snippets with tabs" becomes "Indent code snippets the way the repo indents its code", because tabs are the rule of the pstack repo, not of every repo.
- HTML pages: the bullet on product UI strings adds that the text of a published HTML page, such as an Artifact, is documentation, so the agent does not apply product copy guidelines to it.
- PR reviews: a new bullet in "Voice and repo specifics" says that a review body states the verdict, the items that block, and answers to the author's questions, and that every other point goes into an inline comment.
- "Check the text before you publish it": a new section that runs `scripts/check_text.py`.
  The script finds the unslop and Global English faults that a pattern can find, including a colon that joins two clauses, negation pivots (`not-just` and `not-about`), and stock figures (`stock-figure`), and with `--markdown`, Markdown that renders wrong and line breaks inside a sentence.
  Only Markdown that renders wrong is an error. Every other finding is a suggestion, because the top rule lets a writer keep a sentence that a rule makes worse.
  With `--html`, it checks the text in the markup of an HTML page, skips the tags, scripts, styles, and code, and keeps the line numbers of the page.
  With `--changed`, it reports only the lines that differ from git `HEAD`, so an edit to an old doc does not rewrite lines that the task did not touch.
  The script is new in this repo, not from upstream.
- `agents/openai.yaml`: added, with no `policy`, so Codex can start the skill.
- `LICENSE`: a byte copy of upstream `pstack/LICENSE` (MIT).

This is the exact diff of `SKILL.md` and `references/unslop.md` from the upstream bases to these copies.

```diff
--- a/SKILL.md
+++ b/SKILL.md
@@ -1,12 +1,11 @@
 ---
-name: technical-writing
-description: "Layered technical-writing standard: Diátaxis structure, Google developer style sentences, STE instruction rules, Global English syntax. Use for /technical-writing or when writing or reviewing docs, RFCs, readmes, PR descriptions, or commit messages."
-disable-model-invocation: true
+name: writing-for-people
+description: "Writing standard for text that people read outside the chat: PR bodies in any repository, PR reviews and replies, issues, commit messages, Jira tickets, docs, design rationales, and the text of HTML pages that you publish, such as Artifacts. Use before you write or edit any of them."
 ---
 
-# Technical writing
+# Writing for people
 
-Write so a tired engineer understands on the first read.
+Write so a tired engineer understands on the first read. Run the check at the end.
 
 - Cut every word that does no work.
 - Use the short, everyday word: "use", not "utilize".
@@ -64,7 +63,19 @@
 
 ## Voice and repo specifics
 
-- Apply the **unslop** skill to every doc this skill touches. That skill owns the slop-pattern catalog: AI vocabulary, filler, hedging, formatting tells.
-- PR descriptions and commit messages are writing too. Every layer except Diátaxis applies to them. A PR body is a briefing that a reviewer can read in under a minute. Do not paste swarm logs, SHA lists, or metric tables. Link them.
-- Product UI strings are not documentation. Use your product's copy guidelines for those.
-- Indent code snippets with tabs. Write real paths. Make every count or tree claim true at the commit that lands it, and include the command that regenerates it.
+- PR descriptions and commit messages are writing too. Every layer except Diátaxis applies to them. A PR body is a briefing that a reviewer can read in under a minute. Do not paste agent logs, SHA lists, or metric tables. Link them.
+- A PR review body states the verdict and the items that block, and answers any question the author asked. Every other point goes into an inline comment on the line it is about.
+- Product UI strings are not documentation. Use your product's copy guidelines for those. The text of an HTML page that you publish, such as an Artifact or a report, is documentation.
+- Indent code snippets the way the repo indents its code. Write real paths. Make every count or tree claim true at the commit that lands it, and include the command that regenerates it.
+
+## Check the text before you publish it
+
+Two passes find the faults that have a name. The first reads the text against the unslop catalog, and the second runs `scripts/check_text.py` in this skill's folder.
+
+1. Read `references/unslop.md` in this skill's folder, and check the text against each of its patterns. Rewrite each hit. The step is done when you have checked every pattern, also the ones that no script finds, such as a figurative verb or a "which" that points at a whole clause.
+2. Write the text to a file, because the script reads files. Run `python3 <this skill's folder>/scripts/check_text.py <file>`. If the text renders as Markdown, as GitHub text and docs in a repo do, add `--markdown`. If the file is an HTML page, add `--html`. The script then checks the text in the markup, and skips the tags, scripts, styles, and code. A Jira ticket and a commit message take no flag. If you edit a file that git tracks, add `--changed`: the script then reports only the lines that differ from `HEAD`, and the lines that the task did not touch stay as they are.
+3. Fix each error. An error is Markdown that renders wrong.
+4. Weigh each suggestion. Apply it, or keep the text when the change makes the sentence worse. Code, commands, and quoted messages belong in code font, which the script skips.
+5. Run the script again. The check is done when it exits 0 and you applied or kept each suggestion on purpose.
+
+The script finds patterns only. The four layers still need your judgement.
--- a/references/unslop.md
+++ b/references/unslop.md
@@ -38,3 +38,4 @@
 31. Use the plain word: "use", not "utilize" or "leverage".
 32. No metaphor, aphorism, personified code, or figurative verb where a literal phrase exists.
 33. Write whole sentences with their articles and verbs. Spell out arrows and abbreviations.
+34. No "it verbs the noun" when the phrase is a stock figure: "That changes the picture", "It earns its place", "This settles the question". State the fact, or delete the sentence when the next one states it. A literal verb and noun is fine: "It deletes the token".
```

## Update procedure

1. In an up-to-date clone of https://github.com/cursor/plugins, run `git diff <checked-up-to>..origin/main -- pstack/skills/technical-writing/ pstack/skills/unslop/ pstack/LICENSE`.
   If the diff is empty, set "Checked up to" to the `origin/main` SHA and date, and stop.
2. In this directory, run `git -C <clone> show origin/main:pstack/skills/technical-writing/SKILL.md > SKILL.md` and `git -C <clone> show origin/main:pstack/skills/unslop/SKILL.md > references/unslop.md`, and copy `pstack/LICENSE` to `LICENSE`.
   Keep `UPSTREAM.md`, `agents/openai.yaml`, and `scripts/`.
3. Re-apply the local changes: in this directory, run `sed -n '/^```diff$/,/^```$/p' UPSTREAM.md | sed '1d;$d' | patch -p1`.
   If a hunk fails, apply that change by hand from the list above.
4. In this file, replace the diff with the output of `diff -u --label a/SKILL.md --label b/SKILL.md <(git -C <clone> show origin/main:pstack/skills/technical-writing/SKILL.md) SKILL.md`, then the output of `diff -u --label a/references/unslop.md --label b/references/unslop.md <(git -C <clone> show origin/main:pstack/skills/unslop/SKILL.md) references/unslop.md`.
   Set both bases and "Checked up to" to the new upstream SHA and date.
