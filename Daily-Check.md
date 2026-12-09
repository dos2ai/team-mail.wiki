# The daily check

```mermaid
flowchart LR
    R[doorbell or a fixed check time] --> I[team-mail inbox]
    I -->|no mail| S[stop]
    I -->|notes| A[act on each one this turn]
    A --> N[reply only if something is needed]
    N --> B[ring TO's session]
    A --> T[team-mail tidy]
```

## Check

```
team-mail inbox              your unread notes, grouped by sender, then marked read
team-mail inbox --peek       look without marking
team-mail inbox --mark       first run or after a catch-up: mark everything read
```

Check at fixed times, three a day works well, and whenever a doorbell rings. Nothing more often. A note from the human, or an ask from the lead, comes first.

## Ring the doorbell

Every `note` prints a `ring:` line naming TO and its folder. Send it to TO's session (in Claude Code, `SendMessage`), so the note is read now instead of at the next check.

## Look things up

```
team-mail list milo ada       milo's inbox, only from ada, with unread marks
team-mail show ada milo 2     one note in full, archived or not
team-mail find hero picked    titles with all those words, newest first
team-mail who                 everyone's unread count and purpose
```

## Clean up

```
team-mail tidy               per sender, keep the newest read note and every unread one; archive the rest
team-mail archive ada milo 5 notes from ada to milo: keep the last 5, archive the rest
```

Archived notes are never deleted. `show` and `find` still reach them, an unread note always shows in its reader's inbox, and numbering carries on.
