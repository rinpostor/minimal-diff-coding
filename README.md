# minimal-diff-coding

**Your AI coding agent writes too much. This skill makes it write less, delete more, and prove the fix actually works.**

A tiny, self-contained skill for coding agents (Cindy, Claude Code, Codex, Pi, and any agent that loads `SKILL.md`).

## The problem

AI coding agents love to:

- add 200 lines where 20 would do
- create new files instead of editing one that already exists
- build factories, config layers, and "future-proof" scaffolds nobody asked for
- write comments like `// loop through the items` above a `for` loop
- say "Done! Everything works!" before running a single test

This skill stops that.

## What it enforces

| Rule | What changes |
|---|---|
| Delete before add | Smallest working change. Stdlib, native features, and existing deps first. |
| No unrequested scaffolding | No extra abstractions, config, boilerplate, or fallbacks. |
| Clean as you go | Remove code and comments the change makes obsolete. |
| Comments explain *why*, never *what* | Loop-narration comments get deleted. Constraints and invariants stay. |
| Protect what matters | Never simplify away input validation, error handling, security, accessibility, or requested features. |
| Verify before claiming success | Run tests/build first. No evidence, no "done". |
| One small check for non-trivial logic | One assert or one tiny test, no new framework. |

## Install

Copy the folder into your agent's skills directory:

```bash
git clone https://github.com/rinpostor/minimal-diff-coding.git ~/.agents/skills/minimal-diff-coding
```

Works with any agent that discovers `~/.agents/skills/*/SKILL.md`.

## Before / after

**Before**

```js
// loop through all users to find the matching one
function findUser(users, id) {
  for (let i = 0; i < users.length; i++) {
    if (users[i].id === id) {
      return users[i];
    }
  }
  return null;
}
```

**After**

```js
const findUser = (users, id) => users.find(u => u.id === id) ?? null;
```

Same behavior. Less noise. No comment telling you what a loop is.

## Files

- `SKILL.md` — the instructions your agent loads
- `agents/openai.yaml` — UI metadata and default prompt

## License

MIT
