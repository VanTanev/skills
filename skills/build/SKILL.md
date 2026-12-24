---
name: build
description: "Implement a spec or tickets, then /code-review"
disable-model-invocation: true
metadata:
  opencode/autoinvoke: false
---

Implement the work in the spec or tickets the user names.

If the user passes a ticket reference, fetch it from the issue tracker and state its title before starting. If the reference is ambiguous, ask.

Decide each reversible detail yourself and keep going: a name, a file layout, the order of work, or which review finding to fix and how.
Stop and ask the user only for an irreversible action, a change of scope or goal, or an unclear spec line whose readings lead to materially different work.

1. Implement the work, and run the repository's required checks.

2. Call the Skill tool with `code-review` and act on its findings.

3. Report the evidence for each acceptance criterion after the review fixes, each gap and unconfirmed assumption, and each detail you decided, with its reason.
