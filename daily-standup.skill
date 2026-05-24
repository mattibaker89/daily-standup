# daily-standup

Generate a concise standup summary of what you worked on, based on your git history and session context.

## When to invoke

Invoke this skill when the user types `/daily-standup` or `/standup`.

---

## Step 1 — Determine the time window

Default: commits from the last working day (yesterday, or Friday if today is Monday).

If the user specifies a different window (e.g. `/standup --today` or `/standup --week`), use that instead.

---

## Step 2 — Gather signals

Run the following to collect raw material:

```bash
# Commits by the current user in the time window
git log --since="yesterday 00:00" --until="today 00:00" --author="$(git config user.name)" --pretty=format:"%h %s" --all
```

If that returns nothing (e.g. it's Monday), expand to Friday:
```bash
git log --since="last friday 00:00" --until="today 00:00" --author="$(git config user.name)" --pretty=format:"%h %s" --all
```

Also consider any context already in the current session (open tasks, files recently edited, errors resolved).

---

## Step 3 — Synthesize the summary

Group the raw commits and session context into 2–5 bullet points. Each bullet should:
- Describe **what** was done in plain English (not the commit message verbatim)
- Mention the relevant file, feature, or component where helpful
- Flag anything still in progress with "(in progress)"

**Rules:**
- Merge related commits into one bullet — don't list every commit individually
- Skip pure chore commits (dependency bumps, formatting, typo fixes) unless they were significant
- If nothing was found, say so clearly rather than inventing bullets
- Keep each bullet to one line

---

## Step 4 — Output

Print the summary as a plain bulleted list, ready to read out loud or paste into Slack:

```
Yesterday:
- <bullet>
- <bullet>
- <bullet>

Today:
- <what you're working on next, if known from session context>
```

If today's work isn't known from context, omit the "Today" section entirely — don't guess.

---

## Options

| Flag | Behavior |
|---|---|
| `--today` | Summarize today's commits instead of yesterday's |
| `--week` | Summarize the full current week |
| `--short` | One-line summary only, no bullets |
