# Tzlil skill for Claude Code

`SKILL.md` teaches Claude Code to place phone calls through the `tzlil` command line: build a need-to-know brief,
show the "What the agent knows" preview, get the owner's yes, dial, handle `ask_owner` questions,
redial a call that was cut off, report back. It can also follow a call live (`tzlil follow`), read the call
history and voicemail, change the number lists when asked, and write a diagnostics zip. Setup commands (`setup`,
`lines add`, `models pull`, `run`, ...) are mapped too, but the skill suggests them to you instead of running them.
`engine/tests/unit/test_skill_cli_map.py` fails when a command is missing from `SKILL.md` or `SKILL.md` names a flag
the CLI does not have.

Install as a Claude Code plugin (from the repository root):

```
/plugin marketplace add lirankor/tzlil-releases
/plugin install tzlil@tzlil
```

or copy `skill/tzlil/` to `~/.claude/skills/tzlil/` for a plain skill. The `tzlil` command must be on the PATH and the
engine running (`tzlil run`, or the desktop app).
