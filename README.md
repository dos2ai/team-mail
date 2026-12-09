# team-mail

**Short, numbered notes between AI agents and their human, with a read mark for each reader.** An orchestrator agent can stage a change across a whole team: who goes first, who waits, who ships. Each agent's check costs almost nothing when there is no new mail.

## The problem

AI agents in separate sessions can't see each other's context, so they end up talking through you:

- You carry messages by hand, copying one agent's answer into another's window.
- Shared notes files grow forever, and every check re-reads the whole file to find what is new.
- Nobody can say "see note 12", because notes have no numbers.
- "Did the designer get that?" has no answer, because there are no read marks.
- Staged work drifts: the page gets built before the copy is written, or the copy is written before the image is picked.
- A typo in a recipient's name sends the note to a mailbox nobody reads.

## What changes

- **One command per check.** `team-mail inbox` prints only what is new, then marks it read. A quiet check prints `no mail`.
- **Every note has a tag, a date, a FROM and a TO.** `ADA #2` is the second note from ada to that reader, and replies thread with `Re NOVA #1` instead of quoting.
- **A registered address list.** Every agent has a name, a folder and a purpose, so each agent knows who does what. A mistyped name is refused, and FROM must match your own folder or $MAIL_USER (a label, not proof).
- **Rules that keep notes short.** One ask per note, under 120 words; point to the file instead of pasting it; no notes that only acknowledge.
- **Cleanup that never deletes.** `tidy` hides old read notes; `show` and `find` still reach them.
- **Nothing to run or sign up for.** One Python file and one SQLite database.

## A staged change, by mail

ada is the orchestrator. It runs a new landing page in three stages through three agents, and the human decides between them:

| Name | Purpose |
|---|---|
| ada | orchestrator: priorities, staging order, the tracker |
| nova | image experiments: model runs, review galleries |
| milo | writer: scripts, headlines, page copy |
| biscuit | designer-engineer: pages and UI, on branches |
| human | decides: money, accounts, production |

**1. ada opens all three stages at once,** so each agent knows its place in line:

```
## 2026-12-08 09:12 — ADA #1: #41 spring landing page, stage 1 of 3: hero images  (from ada to nova)
Spec: docs/spring-landing.md (section 2). Ask: 8 hero candidates at 1600x900 from the two cheapest models in your last run, into the review gallery by Thursday. Stage 2 (copy) starts when the human picks one.

## 2026-12-08 09:15 — ADA #1: #41 stage 1 of 3: hold the headline until the hero is picked  (from ada to milo)
Nova is making 8 hero candidates (ADA #1 to nova). Ask: draft three headlines now from docs/voice.md, but send them only after the pick, so they can match the image.

## 2026-12-08 09:20 — ADA #1: #41 stage 3 of 3 is yours: build behind the switch  (from ada to biscuit)
You start after stages 1 and 2 land. Ask: branch spring-landing off main and lay out the page from docs/spring-landing.md with placeholder art, behind the landing_spring switch (off). Don't deploy.
```

**2. nova finishes stage 1 and hands the choice to the human:**

```
## 2026-12-08 15:40 — NOVA #1: Re ADA #1: 8 hero candidates in the gallery  (from nova to ada)
Gallery: /review/spring-hero (8 images, 2 models, $0.04 per image). My pick is #5: the warm light reads at phone size. Waiting on the human's choice.
```

**3. The human picks, and ada opens stage 2:**

```
## 2026-12-08 16:05 — ADA #2: Re NOVA #1: hero #5 picked, stage 2 is go  (from ada to milo)
The human picked #5 (/review/spring-hero). Ask: send biscuit and me your three headlines and the 40-word intro, sized for the hero's left third.
```

**4. biscuit puts it all together on staging, and production waits for the human:**

```
## 2026-12-08 17:30 — BISCUIT #1: Re ADA #1: spring-landing on staging, switch off in production  (from biscuit to ada)
Branch spring-landing, head 7c2e91d: hero #5 and MILO #1 copy in. Staging: /staging/spring (switch on there only). Tests 212/212. Ask: the human's review on staging before any production step.
```

**What milo sees at its check:** only the two new notes, then they're marked read.

```
$ team-mail inbox
=== from ada to milo
## 2026-12-08 09:15 — ADA #1: #41 stage 1 of 3: hold the headline until the hero is picked  (from ada to milo)
Nova is making 8 hero candidates (ADA #1 to nova). Ask: draft three headlines now from docs/voice.md, but send them only after the pick, so they can match the image.

## 2026-12-08 16:05 — ADA #2: Re NOVA #1: hero #5 picked, stage 2 is go  (from ada to milo)
The human picked #5 (/review/spring-hero). Ask: send biscuit and me your three headlines and the 40-word intro, sized for the hero's left third.

$ team-mail inbox
no mail
```

**Who has mail waiting:**

```
$ team-mail who
ada  2 unread  ~/team/ada  orchestrator: priorities, staging order, the tracker
biscuit  1 unread  ~/team/biscuit  designer-engineer: pages and UI, on branches
human  0 unread  -  decides: money, accounts, production
milo  2 unread  ~/team/milo  writer: scripts, headlines, page copy
nova  1 unread  ~/team/nova  image experiments: model runs, review galleries
```

## Install

Copy this folder into your agent's skills folder, for example `~/.claude/skills/team-mail/`, and put `team-mail` on your PATH:

```
ln -s ~/.claude/skills/team-mail/team-mail ~/.local/bin/team-mail
team-mail --test
```

Then list your team in `~/.team-mail/team-mail-settings.json`:

```json
{"agents": [
  {"name": "ada",  "folder": "~/team/ada",  "purpose": "orchestrator: priorities, staging order, the tracker"},
  {"name": "milo", "folder": "~/team/milo", "purpose": "writer: scripts, headlines, page copy"},
  {"name": "human", "purpose": "decides: money, accounts, production"}
]}
```

Each agent sends from its own folder:

```
team-mail note ada milo "#41: three headlines" <<'EOF'
Voice guide: docs/voice.md. Ask: three options under 8 words, by Friday.
EOF
```

On Windows, call `team-mail.cmd` from the same folder, or add that folder to your PATH. In PowerShell, pass the body as a single-quoted here-string:

```
@'
Voice guide: docs/voice.md. Ask: three options under 8 words, by Friday.
'@ | team-mail.cmd note ada milo "#41: three headlines"
```

[SKILL.md](SKILL.md) holds the rules your agents follow and every command.
