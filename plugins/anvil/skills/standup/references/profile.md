# The user's profile: one-time setup

This skill is generic. The profile holds what it can't know about one user and
their team, so that nothing is asked twice and no setup has to be written by
hand.

**Where it lives:** `log.profile_path` from the script, which is
`~/standups/profile.md`. `log.profile` is that path when the file exists, and
`null` when it doesn't. It's private to this machine: never copy it into a
repo, the tracker or chat. It never holds passwords, tokens or keys.

## Setup, when `log.profile` is null

1. **Look it up first.** Read the user's own rules (`CLAUDE.md` in the home
   and project folders, the project's rule files, a ticketing profile), git's
   `user.name` and `user.email`, and the last reports. Check who the tracker
   and chat connectors are signed in as, and find the user in the tracker's
   member list. Rules that already exist stay where they are: point to them
   from the profile instead of copying them.
2. **Ask only for the gaps**, in the same message as this stand-up's
   questions, each with your recommended answer. Introduce them as "One-time
   setup: I have no stand-up profile for you yet":
   - who the user is in the tracker and in chat, when it isn't certain;
   - where the stand-up is posted (channel, bot or form), and its questions;
   - what the lead or reviewer checks, and what they've sent back before;
   - the ticket rules: required fields, size limit, who may post comments;
   - the working days, and the public holidays the team takes.
3. **When a connector is signed in as someone else**, say whose it is. Chat
   isn't read through it. For the tracker, ask whether to use it for changes,
   which will show under that person's name.
4. **Save it** from the template below once the user has answered, and give
   the path. An answer the user skips gets the skill's default, marked
   `(default)`. Don't hold up the stand-up for it.

## Keeping it right

- **A send-back, or a correction the user makes twice,** becomes one line
  under "What gets sent back" (SKILL.md step 9). Write the general rule, not
  the story of the ticket.
- **When today's facts contradict it** (another account is connected, the
  channel changed), say so and update that line.
- Merge lines that say the same thing. Remove one when the user says it no
  longer applies.

## Template

```markdown
# Stand-up profile

## Me
- Name: <name>   Git: <names and emails>
- Tracker: <tool, workspace, team key, my user id>
- Chat: <tool, my user id>
- My role: <what I own, and what I don't, e.g. "planning only, no build tickets">

## Connections
- Tracker: <connector>, signed in as <me | name>. Changes: <yes | text for me to paste>. Comments: <post | prefix with [Name] | text for me to paste>
- Chat: <connector>, signed in as me. Read only. <Connectors never to use, and why>

## The stand-up
- Posted in: <channel, bot or form>. I paste the answers myself.
- Questions: <the skill's five | the team's own, in order>
- Day off: <what to do or type>
- Working days: <Mon–Fri>. Holidays: <dates or calendar>

## Ticket rules
- Required: <estimate, due date, parent, done-when>
- Estimates: <1 point = 1 day, at most 3>
- Week plan: <Monday | none>

## What gets sent back
- <general rule> (<date>)

## My preferences
- <wording, what to leave out>
```
