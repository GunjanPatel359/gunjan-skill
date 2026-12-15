---
name: remember
description: Use when the user types /remember, when starting work in a git repo, and whenever a decision is made while working - the user rules on something, a commit or feature is dropped or kept, one approach is chosen over another, a default is picked, or a later session would otherwise re-ask or redo it.
---

# Remember: the repo's decision trail

Every repo keeps one decision trail at `.remember/decisions.md` in its root. It is local to this clone and never committed. Sessions read it before working and add to it while working, so a decision is made once.

## Where it lives

| What | Value |
|---|---|
| Trail file | `<repo root>/.remember/decisions.md`, one file, newest entry last |
| Repo root | `git rev-parse --show-toplevel` (a worktree has its own root, so its own trail) |
| Kept out of git | the line `/.remember/` in `$(git rev-parse --git-common-dir)/info/exclude` |

Never add it to `.gitignore`: that file is tracked, so the change would land in a commit.

## Set up (first use in a repo)

```bash
root=$(git rev-parse --show-toplevel)
exclude="$(git rev-parse --git-common-dir)/info/exclude"
mkdir -p "$root/.remember"
grep -qxF '/.remember/' "$exclude" || echo '/.remember/' >> "$exclude"
[ -f "$root/.remember/decisions.md" ] || printf '# Decisions: %s\n' "$(basename "$root")" > "$root/.remember/decisions.md"
git -C "$root" check-ignore -q .remember/decisions.md && echo "trail ignored by git"
```

`git rev-parse --git-common-dir` is relative inside the main checkout and absolute in a worktree; both work from the repo root.

## When

1. **Starting work in a repo:** read `.remember/decisions.md` if it exists. Follow what it says; if the user now asks for the opposite, point at the entry before changing course.
2. **While working, without being asked:** add an entry as soon as a decision is made. A decision is: a user ruling, something dropped or kept, an approach chosen over another, a default picked, a scope drawn.
3. **`/remember <text>`:** record that text as an entry.
4. **`/remember` alone:** add every decision from this session that is not in the trail yet, then list what was added.

## An entry

```markdown
## 2026-03-04 Dropped the retry wrapper around the payment client
- Decision: calls to the payment API are not retried by the client.
- Why: the API is not idempotent for captures, so a retry after a timeout can charge twice.
- Instead of: three retries with backoff (kept on the branch `retry-wrapper`).
- Decided by: user
- Until then: a timed-out capture is reported to the caller, who checks its status before trying again.
```
- Heading: the date (absolute, `YYYY-MM-DD`) and the decision in a few words.
- `Decision`, `Why`, `Instead of`, `Decided by` (user, or Claude for a ruling the user can undo) are required. `Until then` only when something is left broken or pending. Commits, files and paths go in the lines they explain.
- Append with a heredoc (`cat >> … <<'EOF'`); never rewrite earlier entries. A reversed decision gets a new entry that names the old one.

## Not in the trail

Secrets, tokens or passwords; what `git log` already says; step-by-step narration of the work.
