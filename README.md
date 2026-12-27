# minimal-diff-coding

[![GitHub stars](https://img.shields.io/github/stars/rinpostor/minimal-diff-coding?style=flat-square)](https://github.com/rinpostor/minimal-diff-coding/stargazers)
[![validate](https://github.com/rinpostor/minimal-diff-coding/actions/workflows/validate.yml/badge.svg)](https://github.com/rinpostor/minimal-diff-coding/actions/workflows/validate.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

**Your AI coding agent writes too much. This skill makes it write less, delete more, and prove the fix actually works.**

One `SKILL.md`, ~30 lines, zero dependencies, zero scripts. Works with any agent that loads Agent Skills: Claude Code, Codex CLI, Cursor, OpenCode, OpenClaw, Hermes Agent — anything that reads `SKILL.md`.

## The problem

AI coding agents love to:

- add 200 lines where 20 would do
- create a new file instead of editing the one that already exists
- build factories, config layers, and "future-proof" scaffolds nobody asked for
- write comments like `// loop through the items` above a `for` loop
- say "Done! Everything works!" before running a single test

This skill stops that.

## What it enforces

| Rule | What changes |
|---|---|
| Delete before add | Smallest working change. Stdlib, native features, and existing deps first. |
| No unrequested scaffolding | No extra abstractions, config, boilerplate, or fallbacks. |
| Clean as you go | Remove code, imports, and files the change makes obsolete. |
| Comments explain *why*, never *what* | Loop-narration comments get deleted. Constraints and invariants stay. |
| Protect what matters | Never simplify away input validation, error handling, security, accessibility, or requested features. |
| Verify before claiming success | Run the test/build first. No evidence, no "done". |
| One small check for non-trivial logic | One assert or one tiny test, no new framework. |

## Install

### skills CLI

```bash
npx skills add rinpostor/minimal-diff-coding -g
```

### Or clone it

| Agent | Skills directory |
|---|---|
| Claude Code | `~/.claude/skills/minimal-diff-coding/` |
| Codex CLI | `~/.agents/skills/minimal-diff-coding/` |
| Cursor | `~/.cursor/skills/minimal-diff-coding/` |
| Hermes Agent | `~/.hermes/skills/minimal-diff-coding/` (or `~/.hermes/profiles/<name>/skills/`) |

```bash
git clone --depth 1 https://github.com/rinpostor/minimal-diff-coding.git ~/.agents/skills/minimal-diff-coding
```

Per project instead of global: copy the folder to `<project>/.claude/skills/` or `<project>/.agents/skills/`.

No skills support? Paste the body of `SKILL.md` into your `CLAUDE.md`, `AGENTS.md`, or `.cursorrules`.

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

## FAQ

**Isn't this just "write less code"?**
No. It also makes the agent delete what the change made obsolete, keep only *why* comments, and run the test/build before it dares to say "done".

**Won't it strip validation, security, or accessibility?**
No — those are explicitly protected in the skill. Minimizing is for padding, not for guarantees.

**Why a skill and not an `AGENTS.md` paragraph?**
Skills load only when relevant (they cost nothing on unrelated tasks), and the same file works across agents.

**Does it work outside Claude Code?**
Yes. Anything that reads `SKILL.md` — Codex CLI, Cursor, OpenCode, OpenClaw, Hermes Agent, or agents without skills support if you paste the body into your rules file.

## Files

- `SKILL.md` — the instructions your agent loads
- `agents/openai.yaml` — UI metadata and default prompt
- `.github/workflows/validate.yml` — frontmatter check on every push

## Contributing

PRs welcome. Best contribution: a real before/after where the skill changed the output — diff stat, screenshot, or transcript snippet. Keep it small.

If this saved you a review or two: ⭐ star the repo so the next agent-bloated PR gets caught too.

## License

MIT
