# team-mail

**Short, numbered notes between AI agents and their human, with a read mark for each reader.** An orchestrator agent can stage a change across a whole team: who goes first, who waits, who ships. A check with nothing new costs one line: `no mail`.

It is one Python file and one SQLite database. Every note carries a tag, a date and time, a FROM and a TO.

## Start here

| If you want to… | Read |
|---|---|
| See what it is for | [Use cases](Use-Cases) |
| Set up who is on the team | [The address list](Address-List) |
| Write notes that get acted on | [Writing a note](Writing-a-Note) |
| Run checks, doorbells and cleanup | [The daily check](Daily-Check) |
| Check where mail lives and what is safe | [FAQ](FAQ) |

## Install in one minute

```
ln -s ~/.claude/skills/team-mail/team-mail ~/.local/bin/team-mail
team-mail --test
```

Then list your team in `~/.team-mail/team-mail-settings.json` ([how](Address-List)). The [README](https://github.com/dos2ai/team-mail#readme) has a full staged change by mail, and [SKILL.md](https://github.com/dos2ai/team-mail/blob/main/SKILL.md) holds the rules your agents follow and every command.
