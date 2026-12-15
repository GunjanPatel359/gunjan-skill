---
name: remember
description: Use when the user types /remember, when starting work in a git repo, and whenever a decision is made while working - the user rules on something, a commit or feature is dropped or kept, one approach is chosen over another, a default is picked, something was tried and ruled out, or a later session would otherwise re-ask or redo it.
---

# Remember: decisions in the repo's trail, out of git

Each repo keeps its decisions the way burrow-G does, with the `trail` CLI (`npm i -g @trailhq/trail-code`):

| Part | Where | What |
|---|---|---|
| Code map | `.trail/cache/` | built by `trail build`, read by `trail ask` |
| Decisions | `.trail/learnings/` | markdown written by `trail note`: one file per session, each decision a line under `

Unlike burrow-G, nothing is committed: `.trail/` and trail's `.claude/settings*.json` are listed in the repo's local exclude file, so git never sees them.

## Set up (once per repo)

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

## When

1. **Starting work in a repo:** run `trail ask "<the task>" .`. It prints the matching decisions above the code. Follow them. If the user now asks for the opposite, point at the decision before changing course.
2. **While working, without being asked:** save a decision as soon as it is made: a user ruling, something dropped or kept, an approach chosen over another, a default picked, an attempt ruled out.
3. **`/remember <text>`:** save that text as a decision.
4. **`/remember` alone:** save every decision from this session that is not in `.trail/learnings/` yet, then list what was saved.
5. **Before committing:** run `trail check .`. It flags a change that brings back something a decision ruled out.

## Saving a decision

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

## Not in a decision

Secrets, tokens or passwords; what `git log` already says; a transcript of the session.
