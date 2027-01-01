---
name: remember
description: Keeps each decision in the repo's .trail/learnings/, out of git. Use when starting work in a git repo, when a decision is made (a ruling, a choice, something dropped or ruled out), or when the user types /remember.
---

# Remember: decisions in the repo's trail, out of git

Save each decision with the `trail` CLI (`npm i -g @trailhq/trail-code`), so that a later session does not ask again or redo what was ruled out.

| Part | Where | What |
|---|---|---|
| Code map | `.trail/cache/` | built by `trail build`, read by `trail ask` |
| Decisions | `.trail/learnings/` | markdown written by `trail note`: one file per session |

## Rules

- Commit nothing from trail: `.trail/` and its `.claude/settings*.json` stay in the repo's local exclude file.
- Keep secrets, tokens, passwords, session transcripts and what `git log` already says out of decisions.

## Steps

### 1. Set up, once per repo

Check first: `test -d "$(git rev-parse --show-toplevel)/.trail/learnings"`. If it is missing:

```bash
root=$(git rev-parse --show-toplevel)
exclude="$(git rev-parse --git-common-dir)/info/exclude"
for line in /.trail/ /.claude/settings.json /.claude/settings.local.json; do
  grep -qxF "$line" "$exclude" || echo "$line" >> "$exclude"
done
git -C "$root" ls-files --error-unmatch .claude/settings.json 2>/dev/null && echo "STOP: settings.json is tracked"
cd "$root" && trail init --team --no-agents --no-global .
git -C "$root" status --short   # must show nothing new
```

- Exclude before `init`, or `init` leaves files git can see.
- `--team` puts learnings inside the repo; `--just-me` would put them in `~/.trail` instead.
- If the repo tracks `.claude/settings.json`, stop and ask the user: `init` would change a committed file.
- Never edit `.gitignore` for this. It is tracked, so the change would land in a commit.

Done when `.trail/learnings/` exists and `git status` shows nothing new.

### 2. Read before you work

Run `trail ask "<the task>" .`. It prints the matching decisions above the code. Follow them. If the user now asks for the opposite, point at the decision before you change course.

Done when you have read the matching decisions.

### 3. Save each decision as it is made

Save without being asked: a user ruling, something dropped or kept, an approach chosen over another, a default picked, an attempt ruled out.

- `/remember <text>`: save that text.
- `/remember` alone: save every decision of this session that is not saved yet, then list what you saved.

```bash
trail note --title "Catalog logos only, no favicon fallback" --touches src/logo.js . <<'EOF'
## Decided
Connector logos come from the catalog only (`logoFor` in src/logo.js); a hand-added connector shows the plug tile. Decided by the user.

## Tried and ruled out
A website favicon fallback: OAuth servers refuse anonymous requests, so the fetch fails for most of them.

## Watch out
The UI's hand-added logo upload has no backend behind it until this changes.
EOF
```

- Title: the decision in plain words.
- Sections: `## Decided` is required; add `## Tried and ruled out` and `## Watch out` when they have content. Say who decided (the user, or Claude for a ruling the user can undo) and why.
- Name the code it is about (a file or `file#Symbol`) in the text and in `--touches`, so `trail ask` and `trail check` find it.
- A reversed decision gets a new note with `--replaces <old file name>`.
- `--always-follow` only when the user says it must hold even against a later request.
- If trail turns a note away as a repeat, read the existing one and add only what is new.

Done when every decision of the session is in `.trail/learnings/`.

### 4. Check before you commit

Run `trail check .`. It flags a change that brings back something a decision ruled out.

Done when every flag is fixed or shown to the user.
