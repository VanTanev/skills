# Upstream

This skill is a vendored copy of `unslop` from the Cursor pstack plugin.

## Source

- Repository: https://github.com/cursor/plugins, branch `main`.
- Path: `pstack/skills/unslop/`.
- Base: `2f87c854fe3e2fcda44ca86b46ede35aad3c46b7` (2026-11-16, "feat(pstack): shorter skill texts, worker.md, and Opus-first routing capped at xhigh (#1249)").
  The files here are equal to upstream at this commit, except for the local changes below.
- Checked up to: `792440e8a560a4a3f63748cdee70491ecd412982` (upstream `main`, 2026-11-20).
  Upstream has no changes to this directory between the base and this commit.

`VanTanev/skills` added the copy on 2026-10-14.
It was updated to the shorter text of upstream #1249 on 2026-11-21.

## Local changes

All changes let Claude Code, OpenCode, and Codex run the skill without the rest of pstack.

- Frontmatter: keeps `disable-model-invocation: true`, which Claude Code and Cursor read, and adds `metadata.opencode/autoinvoke: false`, the OpenCode form of the same setting.
- `agents/openai.yaml`: added, with `policy.allow_implicit_invocation: false`, the Codex form of the same setting.
- Rule 34: added, because rule 32 bans figurative verbs in general and agents still wrote stock figures such as `That changes the picture`.
  If upstream adds its own rule 34, give this one the next free number, here and in `check_text.py`.
- `LICENSE`: added as a byte copy of upstream `pstack/LICENSE` (MIT), to keep the license notice with the copy.

Other skills in this repo cannot start `unslop`, because it is user-invoked.
`blast-radius` and `writing-for-people` read a copy of the upstream file, with rule 34 added, in their own `references/unslop.md`, and their `UPSTREAM.md` files keep those copies up to date.

This is the exact diff of `SKILL.md` from the upstream base to this copy:

```diff
--- a/SKILL.md
+++ b/SKILL.md
@@ -2,6 +2,8 @@
 name: unslop
 description: Cut AI tells from any writing.
 disable-model-invocation: true
+metadata:
+  opencode/autoinvoke: false
 ---
 
 # Unslop
@@ -38,3 +40,4 @@
 31. Use the plain word: "use", not "utilize" or "leverage".
 32. No metaphor, aphorism, personified code, or figurative verb where a literal phrase exists.
 33. Write whole sentences with their articles and verbs. Spell out arrows and abbreviations.
+34. No "it verbs the noun" when the phrase is a stock figure: "That changes the picture", "It earns its place", "This settles the question". State the fact, or delete the sentence when the next one states it. A literal verb and noun is fine: "It deletes the token".
```

## Update procedure

1. In an up-to-date clone of https://github.com/cursor/plugins, run `git diff <checked-up-to>..origin/main -- pstack/skills/unslop/ pstack/LICENSE`.
   If the diff is empty, set "Checked up to" to the `origin/main` SHA and date, and stop.
2. Replace the files in this directory with the upstream files at `origin/main`, and copy `pstack/LICENSE` to `LICENSE`.
   Keep `UPSTREAM.md` and `agents/openai.yaml`.
3. Re-apply the local changes: in this directory, run `sed -n '/^```diff$/,/^```$/p' UPSTREAM.md | sed '1d;$d' | patch -p1`.
   If a hunk fails, apply that change by hand from the list above.
4. In this file, replace the diff with the output of `diff -u --label a/SKILL.md --label b/SKILL.md <clone>/pstack/skills/unslop/SKILL.md SKILL.md`, and set "Base" and "Checked up to" to the new upstream SHA and date.
5. Follow the update procedure of `blast-radius` and `writing-for-people`, so that their copies in `references/unslop.md` stay equal to upstream plus rule 34.
