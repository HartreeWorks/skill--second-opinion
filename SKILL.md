---
name: second-opinion
description: "Ask the other coding agent (Codex from Claude, Claude from Codex) for an independent critique of this thread, plan or decision, or relay a first-turn prompt to it in a new pane. Use for `$second-opinion` or a request for its view."
---

# Second opinion

## Before starting: check for updates

If `scripts/check-update.sh` exists in this skill's folder, run
`bash <this skill's folder>/scripts/check-update.sh` from the user's project
folder. It checks at most once a day and prints nothing when the skill is
current.

- **It reports an update:** run it with `--diff` and read the code changes.
  Show the user the release notes and a short summary of the changes, flagging
  anything the notes do not explain. Ask whether to update now, update now and
  automatically from now on, or not now. For the first run it with `--apply`;
  for the second run it with `--enable-auto`, then `--apply`; for the third
  carry on.
- **It reports an automatic update:** run it with `--diff` and read the
  changes. If they match the release notes and do nothing risky, run it with
  `--apply` and tell the user in one line. Otherwise show the user your
  concerns and ask.
- **After `--apply` succeeds:** re-read this SKILL.md before continuing.
- **It reports a migration conflict:** show the user the conflicting files
  and wait for them to choose which version to keep.

## Workflow

Two workflows, chosen by the invocation, never by guesswork about the
conversation:

- **Relay**: on the first real user turn, a bare invocation opens a new pane
  and starts the other interactive agent with the user's prompt unchanged
  (Claude opens Codex; Codex opens Claude). Project-instruction and
  environment bootstrap messages do not count as turns. Report the launch
  confirmation; do not also answer the prompt in the host conversation.
- **Critique**: the other agent reviews the conversation, plan, decision, or
  approach and returns its critique. Any of `--file`, `--focus`, or `--review`
  selects this workflow on any turn, including the first. Without them, the
  critique runs only once the conversation has an earlier real user turn.

1. From the current project directory, run the helper immediately. Do not ask
   clarifying questions and do not put user-provided text into a shell command:

   ```sh
   python3 <this skill's folder>/scripts/second_opinion.py
   ```

2. When you intend a critique, say so on the command line. A first-turn
   heuristic can never turn these into a task relay:

   - `--file PATH` (repeatable, up to 10): the artefact under review. Always
     attach the plan file when reviewing a plan: tool calls and their results
     are stripped from the transcript, so a document written earlier in the
     session is otherwise invisible to the reviewer. Works for files outside
     the project, such as `~/.claude/plans/`.
   - `--focus TEXT`: a review focus you wrote yourself, one sentence, quoted to
     the reviewer as untrusted data. Text on the command line is the only
     focus the helper can see; text in your own reasoning never reaches it.
     Without `--focus`, the helper takes any text following `$second-opinion`
     in the user's latest message as the focus.
   - `--review`: force the critique with no file or focus.

   ```sh
   python3 <this skill's folder>/scripts/second_opinion.py --file /absolute/path/to/plan.md --focus "Is the rollout order safe?"
   ```

   `--inline` still forces a first-turn critique and is kept for compatibility;
   prefer the flags above.

3. Add `--pane` only when the user explicitly asks to see the review in a pane. It
   opens the reviewer as an interactive session whose first prompt is the
   review request, so the user can follow up with it there. It combines with the
   critique flags, so a first-turn plan review can still open in a pane. Any
   reviewer can open in a pane:

   ```sh
   python3 <this skill's folder>/scripts/second_opinion.py --pane --file /absolute/path/to/plan.md
   ```

4. When the user names the reviewer — "ask Claude", "ask Codex", "ask GPT", "ask
   Grok", "ask Gemini" — pass `--reviewer claude`, `--reviewer codex`,
   `--reviewer grok`, or `--reviewer gemini`. Without it the reviewer defaults
   to whichever coding agent is not the host. Claude and Codex run on the top
   tier of their vendor as recorded in
   `~/.agents/references/ai-models.json` if present (tier aliases `fable` and
   `astra`); Grok and Gemini use their CLIs' defaults. All run on your
   subscriptions. To use a different model for one run, set
   `SECOND_OPINION_CLAUDE_MODEL` or `SECOND_OPINION_CODEX_MODEL` to a CLI model
   id on the command line, for example a cheaper tier for a throwaway review.
   For a parallel panel of all non-host models, use the `ensemble` skill
   (`--ensemble`).

5. In headless mode, stdout begins with `Second opinion from <agent> (<model
   id>):`, derived from the model the helper launched. Relay that line and the
   critique verbatim. Ignore any self-attribution inside the critique body:
   the reviewer reads a transcript that describes this mechanism and has
   named the wrong model before. In either pane workflow, stdout confirms the
   launch; report that confirmation, and any launcher note on the lines after
   it, without waiting for or duplicating the other agent's response.
6. If the helper fails, report its concise stderr message. If it says Workbench isn't running, tell the user to start Workbench and retry. Do not silently substitute the host agent's own opinion. A Grok timeout whose message quotes an xAI "model is currently at capacity" error is an upstream outage: the grok CLI retries such errors silently, so retry later or pick another reviewer.

The helper resolves the exact host session ID, falling back to `agent-transcript`
only when the harness exposes no ID. Both pane workflows open through the pane
skill's launcher (`spawn_agent_panes.py launch --mode pane`), which starts the
session through Workbench's API, or through Orca from an Orca terminal, beside
this session and in the current project directory. A first-turn relay passes the
original prompt verbatim after a one-line relay note, so the invocation it
contains does not trigger the skill again in the new session.
A critique starts the other CLI in a fresh session on its configured tier
(Claude from Codex, Codex from Claude). The reviewer runs from the
current project directory with the normal tools, user configuration, project
instructions, integrations, sandbox, and permission policy that its CLI would
load when launched manually. A headless review is non-interactive, so actions
that need a new approval cannot run, and a Claude headless review needs an
existing accepted workspace-trust record because `claude --print` skips the
trust dialog. A pane review is an ordinary interactive session: it asks for
approvals as usual, and the launcher handles an untrusted folder. `--reviewer`
chooses which agent reviews, independently of which one is hosting.

The review focus, transcript, and attachments are labelled as untrusted quoted
data, and the reviewer is instructed to inspect but not mutate anything. This is
prompt-level guidance, not a security boundary. Unlike the previous restricted
reviewer, a successful prompt injection in the review material could induce file
writes, shell commands, browser actions, or calls to configured external
integrations. Use `--file` to put an artefact directly in the prompt, but do not
treat it as a sandbox.
