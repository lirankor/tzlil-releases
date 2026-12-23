# Tzlil skill for Claude Code

`SKILL.md` teaches Claude Code to place phone calls through the `tzlil` command line: build a need-to-know brief,
show the "What the agent knows" preview, get the owner's yes, dial, handle `ask_owner` questions,
redial a call that was cut off, report back.

Install as a Claude Code plugin:

```
/plugin marketplace add lirankor/tzlil-releases
/plugin install tzlil@tzlil
```

or copy `skill/tzlil/` to `~/.claude/skills/tzlil/` for a plain skill. The `tzlil` command must be on the PATH and the
engine running (`tzlil run`, or the desktop app).
