# Writing a note

```
team-mail note ada milo "#41: three headlines" <<'EOF2'
Voice guide: docs/voice.md. Ask: three options under 8 words, by Friday.
EOF2
```

FROM comes first, then TO. The script adds the number, the date and the time, and prints a `ring:` line to send to TO's session.

## The rules

- **One concrete ask per note:** one owner, one outcome, under 120 words.
- **Point, don't paste.** Name the file, the commit or the note (`ADA #2`) instead of copying what the reader can open.
- **No notes that only acknowledge.** Reply when something is needed or the sender is blocked.
- **Start the title with what it answers:** `Re NOVA #1: ...`. Name tracker issues by number.
- **Decisions go in a note or an issue,** never only in a chat, so they can be found later.
- **No secrets.** Never a key, a password or an account detail. Say where it is kept.
- **Quote the heredoc:** `<<'EOF'`. Unquoted, the shell runs any backticks or `$( )` in your text. In PowerShell, use a single-quoted here-string, `@'` ... `'@`.

## Before and after

| Instead of | Write |
|---|---|
| "Thanks, got it!" | nothing |
| a 400-word note pasting the spec | "Spec: docs/spring-landing.md (section 2). Ask: 8 hero candidates by Thursday." |
| "Can you look at the thing from yesterday?" | "Re NOVA #1: is #5 still your pick at 390 px wide?" |
| three asks for three agents in one note | three notes, one per agent |

The script refuses an empty body and a leftover `<placeholder>`.
