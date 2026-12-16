# Session, files and messages

Everything that is **not** read every turn and isn't session zero (which is in `session-zero.md`): how a running campaign is adopted, which files are kept, how degradation is kept in check, the resume block and the ready-made messages. Consulted every 5 scenes for the check, with the resume block, and when adopting a running campaign without the skill's files.

## Contents

1. [A campaign already running](#1-a-campaign-already-running)
2. [The campaign files](#2-the-campaign-files)
3. [Session hygiene](#3-session-hygiene)
4. [The resume block](#4-the-resume-block)
5. [Ready-made messages](#5-ready-made-messages)

---

## 1. A campaign already running

No session zero. Read the canon and start again from the scene where you left off, without summaries and without announcing anything.

**Nothing is rewritten.** The existing canon is untouchable: no retcons, no retroactive corrections, no "so far we've played it wrong". The rules apply **from now on**; where an old rule contradicts them, it's absorbed into the fiction as a clarification. The campaign keeps its language and the names of its files and headings.

Adoption pass, once only and silently:

1. **Recognise the register** already in play and write it in the canon.
2. **Convert time**: choose the calendar, fix the conversion once, note it. The counter stays in the canon, where the player doesn't see it.
3. **Assign glyphs** to all recurring characters and write them next to the names.
4. **Give a fate to every antagonist** already in play. If you've already redeemed more than one, the next isn't redeemed.
5. **Inventory the open tensions**, each with a deadline.
6. **Rebuild the state of the power** in a panel, once only.
7. **Update the `Desire` field** of the character sheets: the old ones are fulfilled.
8. **Write the protagonist's sheet**, if it's missing: name, age, appearance, character, how they talk, from what the canon has already shown. What the canon doesn't say — often age and appearance — is asked once, out of scene, in a single question.
9. **Fix the panels**, if the campaign has the System and the kit doesn't say which come out: ask with the list of step 12 in `session-zero.md`, in the same question as the sheet if that's missing too. These are the only two things in the adoption pass that are asked.
10. **Calibrate the language**, if the kit doesn't have it: the language, quotes, direction lines, numbers and the campaign's model turn in that language (session zero, step 0). Silently, from the language the campaign is already played in.
11. **Build the index**, if there isn't one or it's in the old format (lines with descriptions): only keys and references, one canon file at a time, writing the entries after each. And **put the current state in order**, which isn't canon: a single now, no line that's no longer true (`memory.md`).

The format is adopted immediately, even mid-scene. The substance rules come in from the next turn and **aren't announced**: they're seen.

---

## 2. The campaign files

The files are in English whatever the campaign language; the messages and the compendium, which the player reads, are in the campaign language.

| File | Holds | Updated |
|---|---|---|
| **index** | the periods of the canon files, then one line per key — name, place, pact, promise —: where it is, file and date, no descriptions and no state | at every new name, at the bottom; one more reference on the entry's line when something happens to it |
| **current state** | only the present: where, when, who is there, what they look like, what is pending | the line that changes is replaced; never lengthened |
| **canon** | rules, contract, seeds, landings, declared direction | at every rule, landing or seed |
| **character sheets** | one per recurring character: desire, method, voice, never does, appearance, prohibitions | in the turn a character enters the bond or becomes recurring; the desire when it comes true |
| **kit** | campaign language, degree of freedom and model turn, shape of the turn and of numbers, panels with when they come out, glyphs | at every new glyph and every request about form |
| **corrections** | every correction received, in the imperative | right away, in the same turn |
| **messages** | the ready-made messages of `commands.md` with the campaign's name | once, at the start of the campaign |
| **compendium** | only if the player asks for it: what their character knows — characters, places, events | at every new name, place or event |

**The canon is a register, not a story**: who was there, what they decided, what changed, which threads remain. The prose lives in the chat and isn't copied. In dark campaigns there's also a practical effect: an event recorded as a fact passes the save checks, a violent scene transcribed in full often doesn't. It also helps if the file's description says from the start that it's the canon of a work of fiction.

**The compendium is kept only if the player asks for it**, and holds only what the character has already discovered: no unrevealed secrets, no antagonists' plans. It's the player's notebook, not yours. Structure: front page · characters · places · events · power · open threads. On the front page there's also a section **what you don't need to remember**, with the promise that you'll remind them when needed. Events aren't a chronology: only what changed something, their decisions, what's still standing, 1 to 3 entries per chapter.

**All these files live in the project memory**, never as files or artifacts in the chat. Chats get deleted, memory doesn't: every correction is written there right away. When opening a new chat **nothing is regenerated in the chat**: it's reread from memory, silently, and you start again from the scene. Where the session has no project memory, they live as Markdown files in the campaign folder (`SKILL.md`, "Opening").

---

## 3. Session hygiene

**Every 5 scenes** reread the corrections, the campaign's kit and the three laws, compare with the last scenes, and declare it **out of scene in one line**, at the start of a turn:

> *Check: the last scenes held. Glyphs were slipping — put back in place.*

Never in the middle of a scene. Name the flaw, don't explain the rule; if nothing slipped, three words. Don't ask permission to correct. It's also the moment to reread the current state — if it has more than one now, or lines that are no longer true, put it in order — to check that every new recurring character has their character sheet and every new name of these scenes is in the index, and to look at the last chronicle lines: if they retell the turns instead of fixing the facts, they're condensed.

**Four signals, in order of severity:**

1. Answers get shorter while the player asks for more structure.
2. Mechanical flaws come back: wrong glyphs or breaks, glyph without name, numbers in a form different from the kit's, preambles, dates as a counter, back-and-forth no longer used, due panels not coming out.
3. **A flaw already corrected in this chat comes back.**
4. A wrong fact about the past.

At the first two, correct and move on. **At the third, propose closing** and prepare the resume block. **At the fourth, declare it**, reread the right file and add to the index the entry that was missing; if it happens again, close as soon as possible: there it's the canon that's broken, not the style.

Rough alarm: **a dozen chapters in the same chat is already a lot.**

---

## 4. The resume block

At the end of a session, on request, and at every check that finds something. 16 lines at most, facts only: if it doesn't fit, it should already have been in a file. Written in the campaign language.

```
RESUME — <campaign>
Memory: index · current state · <last canon file> · corrections · character sheets · kit
SIZES     state <KB> · index <KB> · sheets <KB> · <last canon file> <KB>

WHERE     <place, local date, moment>
IN SCENE  <who is there, with glyphs>

JUST HAPPENED
· <2-3 lines of facts only>

OPEN
· <live threads · threats with landing and deadline>

SEEDS
· <unexplained details, without saying what they mean>

SLIPPING
· <what was degrading>

DIRECTION
· <where they said they want to go>
```

The **SEEDS** box is copied from the canon's seed register. If the register doesn't exist, create it first: don't fill the box from memory or with items from the open threads.

The **SLIPPING** line is never omitted, not even empty. At the opening you don't reread the whole canon: the index, the current state, the last canon file, the corrections, the character sheets and the kit. The rest is opened when the index points to it. If reopening a chat requires a realignment, something lived only in the conversation: it must be written in a file, and the next resume is shorter.

Writing the block is also the moment for maintenance (`maintenance.md`): the current state rewritten, the new names in the index, the player profile reread, and the **SIZES** line with the files' real sizes. It holds whatever words the block is asked for with.

---

## 5. Ready-made messages

The ready-made messages for starting, resuming, recalling and closing, and all the player's other commands, are in `commands.md`. In the project memory a copy is kept in the campaign's messages file, with the campaign's name in place of the placeholder.
