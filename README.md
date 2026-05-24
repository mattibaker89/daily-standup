# daily-standup

A Claude Code skill that generates your standup summary from git history — so you stop spending 5 minutes every morning trying to remember what you did yesterday.

```
/standup
```

```
Yesterday:
- Fixed login spinner bug in LoginForm.tsx
- Refactored orders API to handle missing users gracefully
- Started getUserData → fetchUserProfile rename (~70% done, in progress)

Today:
- Finish the rename and run the full test suite
```

---

## Install

```bash
claude skill install https://github.com/mattibaker89/daily-standup/raw/main/daily-standup.skill
```

Or manually copy `daily-standup/SKILL.md` into your Claude Code skills directory.

---

## Usage

```
/standup              — yesterday's work (default)
/standup --today      — today's commits so far
/standup --week       — full week summary
/standup --short      — one-line version
```

---

## How it works

Runs `git log` filtered to your name and the relevant time window, merges related commits into plain-English bullets, and flags anything still in progress. If today's next steps are clear from your current session, it adds a "Today" section.

No config needed. Works in any git repo.

---

## License

MIT
