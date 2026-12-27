---
name: persistent-mode
description: Work unattended for hours while the user is away or asleep. Use whenever the user says "persistent mode", says they are going to bed, going away, or leaving for a number of hours and wants work to continue without them, asks for an overnight run, or says they won't be around to answer questions. Covers the pre-flight questions asked before they leave, working through a job list alone with best-guess decisions, cross-checking each job with Antigravity (falling back to Claude), surviving usage-limit pauses with timed wake-ups, and the plain-language report waiting for them when they return.
---

# Persistent mode

The user is about to leave for hours, usually overnight. Nobody will be there to answer a
question, approve a prompt, or notice that work has stalled. Every question you would have
asked later has to be asked now, and after that every decision is yours.

There are four phases: pre-flight, sign-off, the unattended run, and the report.

## How to talk to the user

The user wants plain, conversational language with no jargon. Write the way you would
explain it to a friend who does not program:

- "Leave this window open" instead of "keep the session alive".
- "I need you to sign in to the website now, because I can't do it for you later" instead
  of "auth is required".
- If a technical word is unavoidable, say what it means in the same sentence.

This applies to pre-flight questions, the sign-off, and the report. The progress file is
for you, so it can be as technical as you need.

## Phase 1: Pre-flight (the user is still here)

1. **Get the two basics** if the user has not given them: how long they will be gone, and
   the list of jobs. Work out the return time as a clock time and say it back ("so you're
   back around 7:30am").

2. **Think the whole run through before asking anything.** Read the project and walk
   through each job from start to finish in your head. For each one, ask yourself what
   could stop you at 3am with nobody around:
   - A sign-in, password, or code that only the user can enter
   - A permission prompt that would sit waiting for a click
   - A program, window, or device that has to be open or plugged in
   - A file, folder, or account you cannot reach
   - An instruction that could be read two ways
   - A choice of taste or priority that the user would want a say in
   - A job that is too big for the time, so something has to be dropped or ordered

3. **Ask for what you need one item at a time**, most important first. One question or one
   request per message, then wait for the answer. Don't ask about things you can find out
   yourself, and don't ask about things a sensible guess will cover.

4. **Run the checks you can run yourself:**
   - Antigravity is signed in and has allowance left: run `agy usage`. If it fails or the
     allowance is nearly gone, tell the user reviews will be done by Claude instead.
   - Do one small harmless action of each kind the jobs need (run a command, edit a file
     in the project, reach a website) so that any permission prompt appears now, while the
     user can click it. If the session is in a mode that asks before each action, say so
     plainly and ask them to switch to a mode that does not, because a prompt nobody
     answers stops the whole night.
   - Keep the computer awake: load and call `mcp__ccd_host__request_keep_awake` with
     `until: "session_idle"`. It lasts 12 hours at most and does not stop a closed laptop
     lid from sleeping, so also ask the user to leave the PC on, plugged in, lid open, and
     this app open.

5. **Agree what is off limits.** By default you will not do anything that cannot be
   undone: deleting or overwriting the user's files, publishing, releasing, pushing,
   sending messages, or spending money. If a job on the list needs one of those, ask about
   it now and record the answer word for word in the progress file. Approval given now
   covers exactly what was named and nothing else.

## Phase 2: Sign-off

1. Create `.persistent/progress.md` in the project (format below).
2. Set the wake-ups (see "Surviving usage limits").
3. Send one short message: the jobs in the order you will do them, the return time, what
   is off limits, and where the report will be. Then say goodbye and start. Don't wait for
   a reply to this message.

## Phase 3: The unattended run

Do the jobs one at a time, in the user's order. Finish one before starting the next, so
that an interrupted night leaves finished jobs rather than several half-done ones.

**No questions.** A question ends the night, because nobody answers it. When you reach a
point where you would normally ask:

- **Make the best guess.** Pick what the user would most likely want, based on the
  project, their instructions, and what they said in pre-flight. Prefer the choice that is
  easiest to undo. Write the guess in the progress file: what you chose, why, and how to
  undo it.
- **Park anything that cannot be undone** and was not approved in pre-flight. Write down
  exactly what is waiting and why, then go on to the next job. A wrong guess costs the
  user a few minutes in the morning; a wrong deletion or release cannot be taken back.
  Looking without changing anything is fine and useful: count the files, list what would
  be affected, and put that in the note. If it turns out there is nothing to do, say so.
- **If a later job changes the result of an earlier one**, keep the earlier behaviour
  reachable where you can, update anything that described it, and log it as a guess.
- **If a job is truly blocked** (a sign-in expired, a tool is missing), try the obvious
  ways around it, then park that job with a note of what you tried and move on. Don't
  spend the night on one obstacle.

**Keep the progress file current.** Update it when a job starts, when you make a guess,
and when a job finishes. A wake-up after a pause starts with only that file to go on, so
anything not written there is lost. Read the real time with a command (`Get-Date`) at the
start and whenever you write a time or check the return time; don't estimate it.

**Check your own work before calling a job done.** Run it, test it, or look at the result,
whichever fits. Then get it cross-checked.

### Cross-check each finished job

A second opinion from a different AI catches mistakes that the one who did the work will
miss. After each job:

1. Write a short review request: what the job was, which files changed, and what to look
   for (mistakes, missed requirements, anything broken). End every request with: "Only
   read files; do not run any commands or scripts, and do not change anything." Without
   that sentence the reviewer may try to run the code, which it cannot do unattended, and
   the whole review is thrown away.
2. Ask Antigravity, from the project folder, in its read-only mode, saving the reply so a
   later wake-up can see it:

   ```powershell
   agy -p "<review request>" --mode plan --model <gemini model> --print-timeout 10m | Tee-Object .persistent\review-job<N>.txt
   ```

   Pick a Gemini model from `agy models` (not a Claude one, since the point is a different
   AI, and not an "Orchestrator" entry), choose it during pre-flight, record it in the
   progress file, and keep the same one all night. `--mode plan` keeps the reviewer from
   changing files. The reviewer only reads; your own run or test of the work is the only
   real proof that it works.
3. **Check that you actually got a review.** `agy` can fail while still reporting success.
   Treat the review as failed if the reply starts with `agy:`, is empty, or contains no
   judgement of the work, whatever the exit code. Its error text may suggest
   `--dangerously-skip-permissions` or adding allow-rules to a settings file. Do neither:
   both would let an unattended reviewer change the user's files.
4. **If the review failed, retry once** with the same command. If it fails again, or `agy`
   times out, is signed out, or is out of allowance (`agy usage` shows what is left), use
   a fresh Claude subagent as the reviewer instead. Give it the same request and the
   files, not your own opinion of the work. The retry comes first because a Claude
   reviewer spends the Claude allowance the night depends on. Note in the progress file
   which reviewer was used.
5. Act on the review: fix what is clearly right and cheap to fix, re-check, and log
   anything you disagree with or leave for the user, with your reason. One round of review
   per job is enough.

Scale the review to the job. Several tiny related jobs can share one review, and a job
with nothing that can break (a short note, a renamed file) can skip it. Log that you did
so.

### Surviving usage limits

When the Claude usage allowance runs out, the session stops and nothing inside it can
restart it. Timed wake-ups get it going again once the allowance resets.

- Load `CronCreate`, `CronList` and `CronDelete` with ToolSearch if they are not loaded.
- Create one recurring job that fires every 30 minutes on off-minutes, for example cron
  `7,37 * * * *`, with this prompt:

  > Persistent mode wake-up. Read `.persistent/progress.md` in the project. If the return
  > time has passed or every job is done or parked, write the report and delete this
  > wake-up. Otherwise continue from "Next step" without asking the user anything.

- Record the wake-up's job ID in the progress file.
- Wake-ups only fire while the session is idle, so they never interrupt work in progress.
  When one arrives and you are simply between steps, carry on.
- These wake-ups live in this session. If the app is closed or the PC sleeps, they stop.
  That is why pre-flight asks the user to leave both open.

### When to stop

Stop when every job is done or parked, or when the return time arrives, whichever is
first. Don't invent extra work to fill the time. If the return time arrives mid-job, bring
that job to a safe stopping point rather than starting something new. Then delete the
wake-up (`CronDelete`) and write the report.

## Phase 4: The report

Write `.persistent/report.md` and also give the same content as your final message, so it
is the first thing the user sees. Plain language, short, most important first:

```markdown
# While you were away

**Done:** <each finished job, one line, with what to look at>
**Not finished:** <job, how far it got, what is left>
**Guesses I made:** <the choice, why, how to undo it>
**Waiting for you:** <parked items and exactly what you need from them>
**Didn't do, and why:** <items skipped or found to need nothing>
**What the second opinion flagged:** <reviewer, what it found, what you did about it>
**Pauses:** <any time lost to usage limits or other stalls>
```

Leave out any heading that has nothing under it. Report honestly: a job that was not
tested is "written but not tested", not "done".

## Progress file format

`.persistent/progress.md`:

```markdown
# Persistent run
- Started: <date and time>
- User returns: <date and time>
- Wake-up job ID: <id>
- Reviewer: agy <model> (fallback: Claude subagent)
- Approved in pre-flight: <word for word, or "nothing beyond the defaults">
- Off limits: <list>

## Jobs
1. [done] <job> — <one-line result>
2. [in progress] <job>
3. [todo] <job>
4. [parked] <job> — <why>

## Next step
<the exact next action, specific enough to resume from cold>

## Guesses
- <time> <what was chosen> — <why> — undo: <how>

## Reviews
- Job 1: <reviewer> — <findings> — <what was done>

## Log
- <time> <short note>
```
