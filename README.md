# gunjan-skill

My agent skills. Each one is a small set of rules that keeps generated code the way I write it.

## Skills

| Skill | What it does |
|---|---|
| [`short-comments`](skills/engineering/short-comments/SKILL.md) | A comment budget for code: no comment by default, one short line when a comment says a why the code cannot. Also trims comments in existing files. |
| [`remember`](skills/engineering/remember/SKILL.md) | Keeps every decision a session makes in the repo's `.trail/learnings/` with the [trail](https://www.npmjs.com/package/@trailhq/trail-code) CLI, out of git through the local exclude file. Read before working, checked before committing, saved on `/remember`. |
| [`user-view`](skills/engineering/user-view/SKILL.md) | Goes through a screen as a real user on a bad day, one item at a time, and reports what is too much, unclear, missing or broken. Reports and proposes; changes nothing until you say yes. |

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
    user-view/SKILL.md
```

## License

[MIT](LICENSE), Copyright (c) 2026 Gunjan Patel. You may use, change and share these skills. Keep the copyright and license notice with any copy.
