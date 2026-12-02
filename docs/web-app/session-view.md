# The session view: reading a session in turns

A session is a conversation between people and an agent that can run for
hours: hundreds of calls, dozens of messages, background work, plans,
retrospectives. The new session view (`/s/<id>`, hyperstructure/fctl
`web/src/routes/session-next.tsx` and `web/src/components/session/turns.tsx`)
is designed for two ways of reading it:

- **Following** it live: what is the agent doing now, did it finish, is it
  my turn?
- **Catching up** on it: what was asked, what came of each ask, what changed,
  and where to look closer.

It reads the session as **turns**, each a chapter: what someone asked, the
work the agent did about it, and how it ended. It keeps the classic view's
transcript parts (calls, runs, thoughts, notices; see
[transcript](transcript.md)) and the details rail, so finding, loading
earlier activity and opening things all work the same in both views.

## Two views, one switch

The classic view stays the default while the new one proves itself:
people switch with `v`, with the ⋯ menu ("Try the new view" / "Back to the
classic view") or in Settings → Appearance. The browser keeps the choice
(`localStorage` `fctl:session-view`, synced across tabs), and the switch is a
view transition, so the page cross-fades rather than jumps. When a second
design competes with a working one, ship it beside the first behind a
switch people can flip back, and let them compare on real sessions.

## The page, top to bottom

1. **The header** (sticky): the session's orb, its title, its status
   ("Working", "Waiting · Waiting for a background task"), and its actions.
   It has no border: the transcript blurs as it scrolls under it. While the
   agent works, a soft line of the accent runs along the header's lower
   edge, out of nowhere and back into it (a 1 px gradient sweeping), the
   only line there; where motion is reduced it holds still, brightest in
   the middle, as the other [signs of work](motion.md#signs-of-work-loops)
   do.
2. **The turn bar** (sticky, under the header): once the reader scrolls
   past the start of the turn they're in, a bar slides out from under the
   header with who asked and what ("Ada · Fix the flaky login test") and a
   "Turns" button that lists every turn. A click on the bar goes back to the
   turn's start. Like the header, and the find bar that takes its place
   while the reader searches, it has no border.
3. **The cover**: the session's title (large), its description, who started
   it and when, its branch, and **the session at a glance** (below).
4. **The turns**, one after another, with the gap between two marked when
   the next came much later.
5. **The footer** (sticky): the [now line](now-line.md) and the way back to
   the newest work, over the message box.
6. **The details rail** on the right on a computer (a sheet on a phone, `d`
   toggles it): changes, pull requests, the plan, the turns, the
   retrospective, memory, work figures, the session's facts. An
   autopilot's own session leads with its autopilot instead, and leaves
   out what it doesn't keep ([autopilots](autopilot.md#in-sessions)). It is
   `bg-surface/40`, a shade lighter than the canvas, with no border at its
   edge, and its sections are divided by space and their headings, not by
   lines.

## The cover and the glance

The cover answers "what is this session and how far did it get?" before the
reader reads a word of the transcript.

- **The title** is the session's, large. The header shows it too, at the top
  of the page as everywhere else: a header that hid its title while the
  cover's showed, and faded it in as the cover's scrolled under it, looked
  as if its title were missing. Screen readers hear it once, from the
  header's `h1`; the cover's is `aria-hidden`.
- **The figures**: turns, the agent's time, steps, files changed with lines
  added and removed (`+120 −34`, green and red). The counts roll to their new
  value as the session moves (the same rolling number as everywhere).
- **The ribbon**: every turn as a stretch of a thin bar, each as wide as the
  square root of its time (an hour's turn shows beside a minute's without
  crushing it), colored by how it went: finished in `ink-4`, cut short in
  amber, failed in red, stopped in `line-strong`, and the turn under way in
  the accent with a light running through it. A stretch is a button (a full
  24 px tall for fingers) that goes to the turn, labelled "Fix the login
  test: finished in 4m 3s". Past 24 turns the stretches close up to a pixel
  apart; past 150 the ribbon goes, and the figures and the turn list remain.
  When earlier activity isn't loaded, the ribbon waits (it would lie).
- **The pull requests**: one chip each, with its state icon, `#123`, "Open ·
  checks running", and its checks' icon, linking to GitHub.

## A turn

```
      ╭─────────────────────────────────────────────╮
      │ (Ada) Ada Lovelace  08:52                 ⧉ │   the ask card
      │ Fix the flaky login test. It fails on CI.   │
      ╰┬────────────────────────────────────────────╯
       │ ⬡ Sandbox ready in 183 ms                       milestones
08:53  │ I'll look at the test first.                    what the agent said
       │ ▣ Ran 7 commands, searched for 4 patterns  3 s  a run of calls
08:55  │ ▣ Edit login.test.ts           +3 −1             a call
       │ The test waits for the redirect now.
08:57  ◎ Finished in 1m 5s   14 steps   Edited 2 files +12 −3 ⌄   ⋯   the outcome
```

The times at the left are [when each line came](#when-each-line-came), in the
margin.

### The ask card

What someone asked opens the turn, in a card: avatar, name, the time,
where it came from when it wasn't the web (" · from the CLI", " · from the
Claude app"), and the message, whole, with its line breaks, and its
attachments; a note fctl added (a schedule's) sits under a hairline. A
copy button sits at the card's corner where a pointer rests on it (not on
touch screens: nothing rests there, and selecting the text works). In the
light theme the card lifts off the page with a soft shadow; the thread hangs
from its lower left corner, which is all but square there.

Messages from fctl itself (a review's findings, a pull request merged, a
Linear ticket delegated) keep the classic transcript's look, which shows
what happened there. A turn the agent started on its own (a background task
ended, a schedule fired) has no card: it starts with a quiet line, "The agent
went on without a message", with a sparkle on the rail.

### The thread

What the agent did about the ask hangs from the card on a **thread**: a 1 px
vertical line down the rail where the steps' icons sit (24 px wide, the line
at 11.5 px), with the agent's words beside it, set in from the rail.

- The thread is drawn per row, as a `border-left` on a `::before` (a border,
  not a background, so Windows' contrast themes keep it), behind the row's
  content (`isolation: isolate` on each row, `z-index: -1` on the line). The
  icons sit on a disc of the page's color, so the line runs behind them, not
  through them.
- **Flat rows, not nested chapters.** Each part of the transcript stays one
  row of one list, with the classic transcript's keys; the turn is drawn
  with classes on those rows (`thread-start`, `thread-end`, `thread-live`).
  Nesting parts inside turn elements would remount them when earlier
  activity gives a turn its ask, and the logic that keeps the reader's place
  measures the list's direct children.
- A consequence: a dropdown inside a row is covered by the rows after it
  (each isolates its stacking), so menus in the thread open upward.
- The end of the turn under way fades out (a mask over its last 3 rem): what
  comes next isn't there yet.
- **Arrivals draw**: a part that comes while the reader watches draws its
  stretch of thread down to it (560 ms) and settles in. Parts that loaded
  with the page don't.

### The outcome

Where the thread ends, the turn says how it went, beside a rail icon in the
outcome's color: "Finished in 1m 5s" (or "Ended after…", "Failed after…",
"Cut off after…", "Stopped after…"), its steps, how many failed, and "Edited 2
files +12 −3", which opens into the list of files, each a click from its
diff. Its facts wrap beside the icon, separated by space, not dots (a dot
would start a wrapped line).

When a turn ends while the reader watches, a light runs down the last ten
rows of its thread to its end (2.5 s), and the end's icon pops.

The ⋯ at its end (opening upward) copies the turn as Markdown, to paste
where people talk about it (who asked what, what the agent said, how it
ended, the files it edited), or a link that opens the session at that turn
(`/s/<id>?turn=<seq>`). Copying says whether it worked: browsers refuse the
clipboard on plain http and without focus.

### Between turns

When the next turn came half an hour or more later, a line between them says
so: "35 minutes later", "8 hours later", "2 days later", with hairlines fading
in from both sides and the exact time on hover.

### When each line came

People go back through a session to see about when something happened: when
the tests first failed, how long the agent was on a file, what it was doing at
half past two. Each line says when it came (`components/session/times.tsx`,
the looks in `styles/app.css`, `.row-time`), without the transcript turning
into a log.

- **On a computer, in the margin** left of the rail: 11 px tabular figures,
  right-aligned 12 px from the rail so that minutes line up, each at the middle
  of its line's first line (its icon in the rail, or the first line of the
  agent's words). Each is anchored by its right edge: one longer than its clock
  keeps room for (a locale's longer time of day) grows to the left, away from
  its line, rather than into it.
- **Quieter than the quietest ink**: `ink-4` a quarter of the way to the page,
  15% on the light page, where `ink-4` is quieter already. The times are there
  to look up, not to read along.
- **Only where the minute changes.** A time shows where its minute differs from
  the line's before it; through a busy minute the margin stays quiet. The
  others show where the pointer rests on their line, or where the keyboard's
  focus is in it, and the line's time brightens to `ink-3`. A person's card
  that opens a turn says when it came in its header and has no time in the
  margin, but the times after it go on from its minute. fctl's messages that
  open a turn (a review, a follow-up, a ticket, Slack) keep the transcript's
  look rather than a card's, so theirs is in the margin like any line's.
  Screen readers hear only the times that show.
- **The day** (10.5 px, `ink-3`, medium) goes above the first time of each day,
  and above the transcript's first when that isn't today: times alone would
  read 23:58 then 00:03 as five minutes apart in the same night, which they
  are, but not which night. It rides with its time, which always leads (its
  minute is new): it shows wherever the times that lead show, and on a phone
  comes in with the swipe.
- **The moment in full** is its tooltip, to the second: "Wed 2 Dec 2026,
  14:32:07". Each is a `<time>` with its `datetime`.
- **A 12-hour clock** sets its AM or PM ("PM", "午後") smaller, 9.5 px, beside
  the digits in the locale's order ("2:32 PM", "午後2:32"), and the margin is
  wider for it.
- **A run that opens** gives each of its steps after the first a time of its
  own, beside the step's icon but in the same column as the rows': the run's
  line has the first's.
- **Room.** The column is at most 760 px, in the middle. Where its margin is
  narrower than the times need (their width and 24 px), as on a laptop with
  the sidebar and the details open, the column moves over by as much as the
  margin falls short, and no more. The find bar and the message box move with
  it, so that the rail, the cards and the message box still line up.
- **Arrivals**: a line that comes while the reader watches fades its time in as
  its thread draws to it.
- **A touch screen wide enough for the margin** (a tablet, 768 px and up) shows
  the times that lead, and no more: the repeated ones say nothing the time
  above them didn't, and with no pointer to rest, nothing shows them, nor the
  full moment. The swipe is only where there is no margin, below 768 px.
- **On a phone** there is no margin. The times wait past the right edge, and a
  finger that swipes the transcript left draws them in, as Messages does: the
  transcript follows the finger as far as the times are wide, then gives a
  little with resistance; every time shows, the repeated ones at 60%; letting
  go slides it back (380 ms, `--ease-out`; at once where motion is reduced).
  Only a leftward swipe that is more sideways than up or down: scrolling is
  still the browser's, at once (`touch-action: pan-y pinch-zoom` on the list;
  a `touchmove` listener that could cancel would make every scroll wait for the
  page), the drawer still comes in from the left edge, what scrolls sideways
  itself (code, diffs) keeps the finger, a finger that rested first is
  selecting text, and the finger that swiped clicks nothing as it lets go.
- **Placing them.** Each row's time is measured once its row is laid out, from
  layout positions (`offsetTop`), not the screen's: a row that rises as it
  comes would place its time 6 px low, where it was in the middle of rising.
  A step's time needs no measuring: a run lays its steps out the same way each
  time.

## Finding your way

- **`j` and `k`** go to the next and previous turn's start; the turn bar's
  button and the details list every turn.
- **A turn's row** (in the bar's list and the details) shows who started it
  (avatar, fctl's mark, or a sparkle for the agent itself), its title (the
  ask's first line without Markdown's marks, cut at 160 characters; for
  fctl's messages what happened: "SHOP-419: Danish for the shop"), when, its
  steps and files, how it ended (an icon), and a hairline as long as its
  share of the session's time. The current turn is marked with the accent.
- **The details list** shows the newest six turns, and always the one the
  reader is in; "Show 3 earlier turns" opens the rest in place. It never
  scrolls inside the rail, which scrolls itself: a scroll inside a scroll
  traps the wheel and hides that there's more.
- **A link to a turn** opens the page there, loading earlier activity until
  it has the turn, then the address forgets the turn (so the same link works
  again). A turn that can't be found goes nowhere rather than somewhere wrong.
- **Going to a turn** lets go of the bottom and scrolls its start under the
  header, smoothly unless motion is reduced.

## Coming back

- **The way back** ("4 new", "Latest", or up to where the new part starts):
  see [the now line](now-line.md#beside-it-the-way-back).
- **The new line**: when the reader comes back to the tab, a pink hairline
  with "New" marks where what came while they were away starts, once. It's
  placed by event sequence number (never by counting items) before the first
  row from there on that shows, even when that is a turn's end or when the
  conversation alone shows.
- **Your turn**: when the agent hands over while the reader watches, a ring
  of the accent spreads out from the message box once (*invite*, 1.6 s), and
  the now line rolls to "Your turn".

## The session's snapshot

Where a session has a snapshot that a resume on another runner would restore, the rail's Session section shows it
under *Runner* (components/session/snapshot.tsx): "Snapshot 12 MB · 2 hours ago" (the time to the minute in its
title), and under it in 11.5 px `ink-4` what it holds, where and until when, as `fctl show` says it: "Its
conversation and uncommitted work, saved on aws-7, kept by fctl. A resume on another runner restores it until Dec
23." A snapshot in a bucket names the bucket ("in s3://acme-fctl") and one that left something out says what ("Its
conversation, without its images"). Runner and bucket names don't break at their hyphens. Only the session's
details carry it, not the live state, so the page reads them again when the session stops, which is when a new one
is saved. People who never look see nothing of it: when a resume restores one, the transcript says so in one line.

## Whose subscription

A session runs on the Claude subscription of whoever started it (or last
resumed or took it over), and a message keeps it there: the rail's
*Billing* says whose ("Your Claude subscription", "Ada's Claude
subscription"). Moving it is a choice of its own, never a side effect of
writing to it:

- While it waits for its subscription's limit to reset, the line over the
  message box (where "… is typing" goes, which wins when both would show)
  says so, quietly, with a link-styled button: "Ada's subscription is at
  its limit. **Continue on mine**" ("This subscription…" when it is yours
  and you have another connection), short enough for a phone's width.
- The ⋯ menu has *Continue on my subscription* whenever it rests (paused,
  idle, stopping, stopped) on someone else's subscription, or on another
  of your connections than the one its workspace's sessions use now (the
  one you chose for it, else your default, else your newest), for whoever
  may message it.
  Never where the server would only refuse.
  Not for review agents' sessions, nor for an autopilot's own, which move
  with the autopilot.
- Both ask first, with the same title either way: "Continue it on your
  subscription?" "It runs on Ada's Claude subscription." (on your own
  session: "It runs on another of your Claude connections.") Then "It
  starts again on yours" ("It resumes on yours" for a stopped one), "the
  connection you chose for this workspace in Settings → Claude, and Claude
  continues the same conversation. Messages from then on run on yours
  too." [Cancel] [Continue on mine]. The connection it moves to is the one
  the workspace's sessions use: the one you chose for it, else your
  default, else your newest. The session starts again at once; what the server
  refuses (your plan at its limit too, it runs on that connection already)
  comes back as a toast that says what to do.
- Where Claude refused the connection it runs on, the transcript's card says
  so and moves it in two steps, connect Claude again, then continue on the new
  connection ([the transcript](transcript.md#a-claude-connection-claude-refused-claude-refusedtsx)),
  and the menu offers *Continue on my subscription* for a session of yours whose
  connection stopped working once another works.

## Only the conversation

The speech-bubbles button in the header (in the ⋯ menu on a phone) leaves
out the agent's work: what remains is what people asked, what the agent
said and asked, its retrospectives, the screenshots it published, reviews it
posted, and failures. Opening the find bar shows everything again (finding
must reach every match), and asking for the conversation alone puts the find
bar away.

## The plan

When the agent keeps a to-do list (Claude Code's `TodoWrite`), the details
show it: a bar of how much is done ("2 of 6"), then the steps, each with a
mark: a filled accent check (drawn in as it's checked off while the reader
watches), a ring with a pulsing dot for the one at hand (in the words the
agent uses while doing it), an empty ring for those to come. The now line
leads with the step at hand and ends with a ring that fills ("2/6").
Only a plan written in the turn under way leads the now line; an older one
stays in the details as it was left, without its step pulsing.

## Retrospectives

When the agent finishes a piece of work it records a retrospective (what it
worked on, its approach, what got in the way, what a future agent should
know, and how the work ended). The transcript shows each **at a glance**
(`web/src/components/session/retrospective.tsx`):

```
╭───────────────────────────────────────────────────────────────╮
│ ▤ Retrospective  (✓ Completed)                     Show all ⌄ │
│ Worked on   Moved the app from Django 4.2 to 5.2 and fixed    │
│             the three deprecations it hit (bookings#51).      │
│ Approach    Fixed the deprecations while still on 4.2, wher…  │
│ Challenges  index_together needed a migration; RenameInde…    │
│ Insights    Run the tests with python -Werror manage.py t…    │
╰───────────────────────────────────────────────────────────────╯
```

- **The gist**: the outcome, then each part in a line beside its name, its
  Markdown read as plain text and its lines run together; what it worked on
  (the lead) gets two lines, in `ink-2`; the rest one line each, quieter.
  A four-paragraph card became about half as tall, and a phone's about a
  third.
- **A click anywhere** opens it to all it says, where it is, gliding to its
  full height (320 ms, `--ease-out`); the header closes it. The gist shares
  the full view's grid (a 5.75 rem name column, a 20 px gap, 13.5 px text on
  22 px lines), so opening only grows it: nothing shifts sideways.
- **On a phone**, the name column would leave each line about twenty
  characters; a mark stands in for each name instead (a checklist for what
  it worked on, a route for the approach, a mountain for challenges, a
  lightbulb for insights), the name kept for screen readers. The mark's cell
  keeps a line's height so the mark centers on the first line.
- **An update** says "Retrospective updated", shows a changed outcome as
  "Partly done → Completed", marks the parts it changed with an accent dot,
  and steps the unchanged ones back (`ink-4`). The transcript keeps each
  retrospective's previous version to tell. An update that changed no part
  dims none.
- **Finding** opens a card to a match in it.

The details keep the latest retrospective (outcome, time, what it worked
on, "Read it" / "Read all 3"), opening all of them in a dialog, where an
insight can go into the project's memory ("Remember for later agents").

## Edge cases the page handles

- Earlier activity not loaded: the cover waits, the first turn may have no
  ask ("Earlier activity"), the ribbon hides, links to turns load until
  found.
- A message that comes while the agent works stays in the turn it works on,
  rather than starting a new one.
- What comes after a turn's end (a push, the session stopping) belongs to
  that turn, under its outcome.
- A session that stops or fails mid-turn ends the turn with that status.
- Another session opened in the same tab: overlays, choices and the find
  bar reset.
- Hundreds of turns: the ribbon steps aside, the list folds.

## Building a page like it

1. Decide the unit of reading (here a turn) and give it a start, a body and
   an end the reader can see at a glance.
2. Keep the units visual (classes on flat rows), not structural, so live
   updates and keeping place stay simple.
3. Give "now" one home (the pill) and "history" another (the transcript).
4. Summarize at the top (cover, glance) and at each end (outcome).
5. Make every summary a way in: figures, ribbon stretches, turn rows,
   files, all go somewhere.
6. Keep the reader's place; count what's new by sequence; mark where they
   left.
7. Fold what's long, in place, with the count of what's folded.
8. Check it live, on a phone, in both themes ([verifying](verifying.md)).
