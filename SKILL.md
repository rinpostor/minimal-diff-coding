---
name: minimal-diff-coding
description: Write and edit code in the smallest working change. Use for any coding task when the user wants minimal code, deletion-first edits, no unnecessary scaffolding, no narrating comments, and verified results before claiming success.
---

# Minimal Diff Coding

## Write the least code
- Delete before adding. Prefer stdlib, native platform features, and already-installed dependencies.
- Implement the smallest change that satisfies the request in the touched code.
- Skip unrequested abstractions, factories, config, boilerplate, fallbacks, and scaffolding for later.
- Do not touch unrelated code, formatting, or files.

## Clean as you go
- Remove code, imports, variables, files, and exports that the change makes obsolete. Check callers before removing public exports or functions.
- Delete comments that merely narrate what the code does (e.g., "loop through items", "check if valid").
- Keep comments only for non-obvious why, invariants, constraints, or workarounds.
- Never simplify away input validation at trust boundaries, error handling that prevents data loss, security, accessibility, or anything explicitly requested.
- Follow existing project conventions (read `AGENTS.md` / `CLAUDE.md` and nearby patterns); never minimize in a way that violates project style.
- Prefer editing an existing file over creating a new one; keep files to the minimum.
- Ask before choosing an approach when the request is ambiguous and the choice changes architecture; do not guess and over-build.

## Verify before claiming success
- Run the relevant test, build, or reproduction after editing.
- For non-trivial logic, leave one runnable check behind (assert-based self-check or one small test file, no new framework). Trivial one-liners need none.
- Never say fixed, done, or passing without observed evidence.
- If tests were already failing before the edit, record that baseline and report it separately; do not claim regression or success.
- If verification is impossible, state exactly what was not verified instead of claiming success.

## Report
- Present the change, then at most three short lines on what was skipped and when to add it.
