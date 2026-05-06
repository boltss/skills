# skills

A personal collection of [Agent Skills](https://agentskills.io) I use daily. Skills here capture workflows I've found worth promoting to first-class capabilities in my coding agent — bits of know-how I'd otherwise have to re-explain every session.

Each skill is a directory under [`skills/`](./skills) containing a `SKILL.md` and supporting files. The skills are designed for [Claude Code](https://claude.com/claude-code) but should work with any agent that follows the [open Agent Skills spec](https://agentskills.io).

## Skills in this repo

| Skill | Description |
|-------|-------------|
| [`native-ios-perf-testing`](./skills/native-ios-perf-testing) | Test native iOS app performance autonomously from the CLI — measure FPS during scroll, drive touch input via idb, capture screenshots, run before/after A/B comparisons. Built around React Native / Expo apps. |

## Install

These skills are installable via the [`skills`](https://github.com/vercel-labs/skills) CLI from Vercel Labs.

### Install everything globally (available across all your projects)

```bash
bunx skills add boltss/skills -g -a claude-code
```

### Install one specific skill

```bash
bunx skills add boltss/skills --skill native-ios-perf-testing -g -a claude-code
```

### Install into a specific project (committed with the project)

```bash
cd <your-project>
bunx skills add boltss/skills --skill native-ios-perf-testing -a claude-code
```

### Other agents

The `skills` CLI supports 50+ coding agents (Cursor, Codex, OpenCode, Gemini CLI, etc.) — swap `claude-code` for the agent name from [the supported-agents table](https://github.com/vercel-labs/skills#supported-agents). Drop the `-a` flag entirely to be prompted interactively.

### Updating

```bash
bunx skills update -g
```

## Local development

If you cloned this repo to hack on the skills themselves, symlink the relevant skill directly into your agent's skills folder so edits go live immediately without going through the install pipeline:

```bash
git clone git@github.com:boltss/skills.git ~/Projects/skills
ln -sfn ~/Projects/skills/skills/native-ios-perf-testing ~/.claude/skills/native-ios-perf-testing
```

That's the setup I run on my own machine — the canonical copy lives in `~/Projects/skills/`, and `~/.claude/skills/<name>` symlinks point at it. Edits to a `SKILL.md` are picked up by Claude Code on the next conversation without any reinstall step.

## Authoring a new skill

A skill is just a directory with a `SKILL.md` at its root containing YAML frontmatter:

```markdown
---
name: my-skill
description: One paragraph explaining when to use this and what it does. The agent uses this to decide whether to load the skill — be specific about trigger phrases.
---

# My Skill

Instructions for the agent…
```

For a fresh template:

```bash
bunx skills init my-new-skill
```

Then drop the directory under `skills/` in this repo and open a PR (or push if you have access).

## License

MIT — see [LICENSE](./LICENSE).
