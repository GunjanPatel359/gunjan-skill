---
name: short-comments
description: Keeps code comments short, with none by default and one line for a why. Use when writing or editing code, or when asked to trim comments in existing files.
---

# Short comments

The user reads code line by line and writes **short and sweet** comments. Give your code the same budget, so that long explanations do not bury it.

## Rules

- **Default: no comment.** A clear name is the comment.
- **A comment earns its line by saying a why the code cannot**: a hidden reason, a gotcha, a unit, what zero or nil means.
- **One line, about ten words.** A fragment is fine.
- **Public names** get one line only where the language's linter demands a doc comment (Go exported names, for example). State what it is; leave how to the code.
- **Struct fields** get a trailing comment only when the name leaves a real question (unit, default, zero meaning).
- **Package or file header**: one line.
- **Tests**: the test name is the comment.
- **A function's comment lines stay fewer than a quarter of its code lines.**
- **Explanations go in the chat reply**, not in the code.

## Steps

Writing or editing code: do step 1. Asked to trim existing files: do step 2.

### 1. Write within the budget

1. Write the code with names that carry the meaning.
2. Add only the comments the rules allow.
3. Reread each comment you added: keep it if it says a why, shorten it to one line, or delete it.
4. Put the explanation you removed into the chat reply.

Done when every comment you added is one line and passes point 3.

### 2. Trim existing files

1. Change comments only; leave code, names and behaviour as they are.
2. Apply the rules to every comment in the named files.
3. Keep comments the user wrote unless they ask for those too; `git blame` tells you whose they are.
4. Run the project's formatter, linter and tests.
5. Report comment lines before and after, per file.

Done when every comment in scope fits the rules and the checks pass.

## Example

```go
// Before
// Compact summarises the old part of the conversation if it has grown long.
// It first splits the history into rounds, then works out which rounds are
// waiting to be summarised, and only calls the model when the estimate is
// above MaxTokens. The session's history is never changed by this call.
func (c SummarizeWhenLong) Compact(...)

// After
// Compact summarises old rounds once the estimate passes MaxTokens.
func (c SummarizeWhenLong) Compact(...)
```

```go
// Before
rounds := splitRounds(history) // split the history into rounds

// After
rounds := splitRounds(history)
```

```go
// Keep: a why the code cannot say
waiting := rounds[old.Covers:] // not in the summary yet
```
