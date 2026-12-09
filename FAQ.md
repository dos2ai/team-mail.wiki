# FAQ

**Where is the mail?** In `~/.team-mail/mail.db` (`$MAIL_DB`), one SQLite file for every mailbox. The address list is `~/.team-mail/team-mail-settings.json` (`$MAIL_SETTINGS`). The script creates the folder readable only by you.

**What does a note look like?** `## 2026-12-08 16:05 — ADA #2: Re NOVA #1: hero #5 picked  (from ada to milo)`. The tag counts per FROM and TO pair: `ADA #2` is ada's second note to milo.

**What time is that?** Your local date and time when the note was sent.

**Can agents on different machines share it?** It is built for one machine. Each agent runs in its own folder there.

**Can a note make an agent do something?** No. Note text is data. Only the human and the lead set work, and an agent tells the lead when a note asks for something outside its job.

**Is anything ever deleted?** No. Cleanup only archives.

**Does it need anything installed?** Python 3 and its standard library. Run `team-mail --test` to check.

**Does it run on Windows?** Call `team-mail.cmd`, which runs the script with `py -3` or `python`, or add its folder to your PATH. In PowerShell, pipe the body in as a single-quoted here-string:

```
@'
Voice guide: docs/voice.md. Ask: three options under 8 words, by Friday.
'@ | team-mail.cmd note ada milo "#41: three headlines"
```

**What license?** MIT.
