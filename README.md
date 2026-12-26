# Second opinion

A skill for asking a different AI model to critique the conversation you're having with your coding agent: Claude Code asks Codex, Codex asks Claude, or either asks Grok or Gemini. The reviewer reads the conversation and any files you attach, and its critique comes back into your session. The reviewer runs through its own command-line tool, so when that tool is signed in with your subscription, you pay no API credits.

![A second-opinion review in a terminal: Codex critiques a blog migration plan written in a Claude Code session](./assets/second-opinion-demo.png)

Condensed from a real run: Codex reviews a migration plan drafted in a Claude Code session and flags the riskiest step.

## Requirements

1. Claude Code or Codex as your host agent.
2. The reviewer's command-line tool, signed in with its subscription: `codex`, `claude`, `grok` or `agy` (Google's Antigravity CLI, for Gemini).
3. macOS or Linux with Python 3.

Reviewers run as ordinary sessions of their own command-line tools, with your sign-ins and settings. They receive your conversation and any files you attach, and they can read your project, so everything they see goes to their providers. They're told not to change anything; that's an instruction, not a sandbox (the Gemini hook below is the exception).

Two features need a pane launcher that isn't included here: relaying a first prompt to the other agent in a new pane, and `--pane`, which opens the review as an interactive session. Headless critiques, which are the core of the skill, work without one.

## Installation

```bash
npx skills add HartreeWorks/skill--second-opinion
```

### Gemini's read-only hook

The Gemini reviewer runs without permission prompts, which would otherwise stall it, so it needs a hook that limits it to reading files. Without the hook, the skill refuses to run Gemini. Add this to `~/.gemini/config/hooks.json`, with the path to your installed copy of the second-opinion skill:

```json
{
  "second-opinion-read-only": {
    "PreToolUse": [
      {
        "matcher": "*",
        "hooks": [
          {
            "type": "command",
            "command": "python3 /path/to/second-opinion/scripts/second_opinion.py --antigravity-read-only-hook",
            "timeout": 10
          }
        ]
      }
    ]
  }
}
```

## Try it

Once you've discussed a plan with your agent, ask:

```text
/second-opinion Is the rollout order safe?
```

Your agent runs the other model on the conversation so far, then relays its critique, headed with the reviewer and the model it ran. To choose the reviewer, say "ask Grok" or "ask Gemini". To get several reviewers at once, use the [ensemble](https://github.com/HartreeWorks/skill--ensemble) skill.

## Updates

At most once a day, the skill checks for a new release. When there is one, your agent shows what changed, reviews the code changes, and asks whether to update now, update automatically from now on, or not now. Automatic updates wait three days after a release first appears. To stop the checks, ask your agent to run `scripts/check-update.sh --off`.

## Documentation

See [SKILL.md](./SKILL.md) for complete documentation and usage instructions.

## About

Created by [Peter Hartree](https://x.com/peterhartree) of [AI Wow](https://wow.pjh.is).

Find more skills at [HartreeWorks/skills](https://github.com/HartreeWorks/skills).
