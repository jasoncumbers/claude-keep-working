# keep-working: stop Claude from narrating and then quitting

You know the move. Claude finishes one piece, writes a neat summary, and stops, while your task list still has work
waiting. You come back an hour later to find nothing happened.

This hook fixes that. In a project you've switched it on for, when Claude tries to end a turn while your task file
still has open work, it gets sent back once, with the next item shown, unless the turn includes one of four honest
stop lines (each at the start of a line):

```
Waiting on you: <the one decision only you can make>
Blocked: <what's stopping the next step>
Closing: <why the session is wrapping up>
All clear: <how it checked there's nothing left>
```

So a turn either keeps going or tells you exactly why it stopped.

Built by Jason Cumbers.

## Switch it on per project

The hook does nothing until you switch it on for a project. The list lives in **your own** Claude folder, in
`~/.claude/keep-working.json` (never inside a project, so a repo you clone can't switch itself on):

```json
{ "projects": { "/Users/you/code/my-app": "ROADMAP.md" } }
```

Each entry is a project's root folder (the one with `.git`) and its task file, a path inside that project. Or just ask
Claude: "turn on keep-working for this project, my tasks are in TODO.md". The hook reads either a pointer comment or
the first unticked item (items inside code blocks or HTML comments don't count, and a pointer of "none" or "done"
means nothing is next):

```markdown
<!-- NEXT: wire up the login page -->
- [x] Set up the database
- [ ] Add the export button
```

**Why opt-in, and why the list is yours:** a task file in a repo you cloned was written by someone else. Only projects on
your own list are watched, and the open item is shown to Claude as a quote from the file, never as an instruction. Claude still decides whether it's
work you actually want done; if not, it stops with a stop line instead.

Using [/create](https://github.com/jasoncumbers/claude-create-skill)? Point `task_file` at `active/ROADMAP.md` (or a
track's own roadmap in a multi-track project).

## Install

Requires [Claude Code](https://claude.com/claude-code) and python3. macOS and Linux.

```bash
git clone https://github.com/jasoncumbers/claude-keep-working.git
cd claude-keep-working
./install.sh
```

The installer writes only to your own Claude folder (`~/.claude`, or `$CLAUDE_CONFIG_DIR` if you set it):

```
~/.claude/skills/keep-working/SKILL.md
~/.claude/hooks/keep-working.py
one "Stop" hook entry in ~/.claude/settings.json   (your settings file is backed up first)
```

It starts working in your next Claude Code session. To check the hook itself:

```bash
python3 ~/.claude/hooks/keep-working.py --selftest
```

## How it behaves

- It sends a turn back **at most once**, so it can't loop.
- It never touches headless runs (`claude -p`, the Agent SDK) or subagents. Those should end when their job is done.
- It reads only the current turn, so an old "Waiting on you" doesn't excuse a new stop. `Roadmap clear:` also counts
  as `All clear:`.
- Turn it off for one session: `KEEP_WORKING_OFF=1 claude`.
- It tells headless runs apart by Claude Code's own `-p` / `--print` flag, so an interactive session started with a
  prompt that itself contains " -p " is treated as headless and left alone.
- If anything goes wrong reading files, it stays silent and lets the turn end.

## Uninstall

```bash
./uninstall.sh
```

It removes the skill, the hook file, and only its own entry in `settings.json` (backed up first).

## License

MIT. See [LICENSE](LICENSE).
