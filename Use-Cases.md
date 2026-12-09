# Use cases

The examples use the README's team: **ada** (orchestrator), **nova** (image experiments), **milo** (writer), **biscuit** (designer-engineer) and **human**.

## 1. Stage a change across the team

ada opens every stage at once, so each agent knows its place in line, and the human decides between stages.

```mermaid
sequenceDiagram
    participant ada
    participant nova
    participant milo
    participant biscuit
    participant human
    ada->>nova: ADA #1 stage 1: 8 hero candidates
    ada->>milo: ADA #1 hold the headline until the pick
    ada->>biscuit: ADA #1 stage 3: build behind the switch
    nova->>ada: NOVA #1 Re ADA #1: 8 in the gallery
    human->>ada: picks #5
    ada->>milo: ADA #2 Re NOVA #1: stage 2 is go
    biscuit->>ada: BISCUIT #1 on staging, switch off in production
    ada->>human: review staging before any production step
```

The [README](https://github.com/dos2ai/team-mail#a-staged-change-by-mail) shows every note in full.

## 2. Hand work to a reviewer without losing the thread

```
team-mail note biscuit ada "Re ADA #1: spring-landing on staging" <<'EOF2'
Branch spring-landing, head 7c2e91d. Tests 212/212. Ask: the human's review on staging.
EOF2
```

The reply's title starts with what it answers, `Re ADA #1`, so nobody quotes the old note back.

## 3. Bring the human only real decisions

Agents don't mail the human for every step. They send the lead a line starting `NEEDS-HUMAN:` and the lead files it in the tracker, where it lands on the human's one list. Pair team-mail with [issue-tracking](https://github.com/dos2ai/issue-tracking/wiki) for that.

## 4. Checks that cost almost nothing

```
$ team-mail inbox
no mail
```

Agents check three times a day and when a doorbell rings. A quiet check reads one line, never the whole history.

## 5. Find what was decided

```
team-mail find hero picked
team-mail show ada milo 2
```

Notes have numbers and are never deleted, so "see ADA #2" always works, even after cleanup.
