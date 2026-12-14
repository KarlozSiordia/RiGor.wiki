# Installing rigor

One copy of the skill, `skills/research-integrity-statistics/`, serves every route.

## Claude.ai or Cowork (upload)

1. Download `research-integrity-statistics.zip` from the [Releases page](https://github.com/KarlozSiordia/RiGor/releases).
2. Upload it under Settings > Skills > Upload skill.

## Claude Code, by name (marketplace)

This repository is also a one-plugin marketplace:

```
claude plugin marketplace add KarlozSiordia/rigor
claude plugin install rigor@rigor
```

The skill is then available as `/rigor:research-integrity-statistics`, and Claude can load it on its own when a task matches.

## Claude Code, without a marketplace

Load the plugin for one session:

```
claude --plugin-dir /path/to/this/repository
```

Or copy the folder `skills/research-integrity-statistics/` into `~/.claude/skills/` (all your projects on this machine) or into a project's `.claude/skills/` (that project only). A copied folder is invoked as `/research-integrity-statistics`.
