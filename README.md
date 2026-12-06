# Project Companion

A read-only [opencode](https://opencode.ai) agent that explains what your
coding agent is doing – in plain language.

AI coding agents (opencode, Claude Code and others) make statements, ask
questions with several options, and want to run commands or change code. If you
are not a developer, it is often hard to tell what you are agreeing to.
The Project Companion sits in a **second terminal** next to your main agent.
You paste in whatever the main agent wrote, and the companion explains it.

## What it explains

| You paste…                     | The companion tells you…                                             |
|--------------------------------|----------------------------------------------------------------------|
| a **statement**                | what exactly it says, why the agent says it, and what follows from it |
| a **question with options**    | the background, every option with pros, cons and risks, and an optional recommendation |
| a **command or code**          | what it does step by step, what it changes, whether it can be undone, and the risks |

For risky commands (`rm`, `sudo`, `git push`, `git reset --hard`,
installations, `curl … | bash`, overwriting data) it always adds an explicit
warning, even if the main agent did not.

## What it does *not* do

- It never decides for you – it explains, you decide.
- It runs nothing and changes nothing: no shell, no file edits, no subagents,
  no web access. It may only read local files (not `.env` files), and only when
  that genuinely improves the explanation.
- It does not talk to the main agent. There is no automatic hand-off; it only
  works with what you paste.
- It does not invent facts. If something is unclear or missing, it says so.

## Installation

The repository contains two files:

```
.opencode/
├── agents/project-companion.md               # the agent (permissions + instructions)
└── skills/project-companion/SKILL.md         # the skill (procedure + output formats)
```

**For a single project:** copy the `.opencode` folder into the root of your
project.

**For all projects:** copy the two files into your global opencode
configuration:

```bash
mkdir -p ~/.config/opencode/agents ~/.config/opencode/skills
cp .opencode/agents/project-companion.md ~/.config/opencode/agents/
cp -r .opencode/skills/project-companion ~/.config/opencode/skills/
```

## Usage

1. Run your main agent in one terminal as usual.
2. Open a second terminal, start `opencode` and switch to the
   **project-companion** agent (Tab key).
3. Copy the main agent's message, question, permission prompt or command into
   the companion and send it.
4. Read the explanation – then go back and make your decision in the main
   agent.

> **Important: use the agent, not just the skill.**
> The protection against running commands comes from the **agent's
> permissions** (`bash: deny`, `edit: deny`, …). If you load the skill inside
> another agent instead – for example by typing `/project-companion` in
> opencode's default *build* agent – that agent keeps its shell and editing
> tools. Then only the skill's instructions hold the model back, and a model
> may stretch them, e.g. by running a "harmless" read-only command such as
> `ls`. For the read-only guarantee, always switch to the
> **project-companion** agent first.

## License

Copyright (c) 2026 Uzuguburul.

[MIT](LICENSE)
