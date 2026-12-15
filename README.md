# gunjan-skill

My agent skills. Each one is a small set of rules that keeps generated code the way I write it.

## Skills

| Skill | What it does |
|---|---|
| [`short-comments`](skills/engineering/short-comments/SKILL.md) | A comment budget for code: no comment by default, one short line when a comment says a why the code cannot. Also trims comments in existing files. |
| [`remember`](skills/engineering/remember/SKILL.md) | A decision trail per repo in `.remember/decisions.md`, kept out of git. Read before working, added to while working, or on `/remember`. |

## Install

### Claude Code

```
/plugin marketplace add GunjanPatel359/gunjan-skill
/plugin install gunjan-skills@gunjan
```

Then use a skill by name, for example `/gunjan-skills:short-comments path/to/file.go`. Skills with a description also fire on their own when they apply.

### Any other agent

Copy the skill's folder from `skills/` into the place your agent reads skills from.

## Layout

```
.claude-plugin/     plugin.json and marketplace.json
skills/
  engineering/
    short-comments/SKILL.md
    remember/SKILL.md
```
