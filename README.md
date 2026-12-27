# persistent-mode

A Claude skill for working unattended while you are away or asleep.

Say "persistent mode", how long you will be gone, and what you want done. Claude then:

1. **Asks for everything it needs before you leave**, one thing at a time, in plain
   language (sign-ins, permissions, what to leave open).
2. **Works through your list alone**, making best guesses instead of asking questions,
   and parking anything that cannot be undone.
3. **Gets each finished job cross-checked** by Antigravity (`agy`), falling back to a
   Claude reviewer if that fails.
4. **Survives usage-limit pauses** with a timed wake-up every 30 minutes and a progress
   file it resumes from.
5. **Leaves a short report** of what was done, guessed, and left for you.

## Install

Copy this folder to `~/.claude/skills/persistent-mode/`:

```
git clone https://github.com/swamie/persistent-mode ~/.claude/skills/persistent-mode
```

## Needs

- Claude Code (desktop app or CLI) with scheduled wake-ups (`CronCreate`)
- Optional: the Antigravity CLI (`agy`), signed in, for the second opinion
- The app left open and the computer awake for the whole run

## Limits

- Wake-ups live in the session. Closing the app or letting the computer sleep ends the run.
- Resuming after a real usage-limit pause has not been tested yet.
