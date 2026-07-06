# Claude Code: Guide to Working with AI in Software Development

Claude Code is Anthropic's agentic coding tool. Instead of just answering questions, it can read your codebase, write and edit files, run commands, and carry out multi-step engineering tasks — from the terminal, an IDE extension (VS Code / JetBrains), or the desktop app. This guide collects the core building blocks you'll use when working with it day to day: memory, skills, commands, hooks, sub-agents, and a few workflow features for running it solo, in parallel, or remotely.

> 💡 Claude Code ships new features quickly. Treat this as a living notes file — revisit the official docs (linked at the bottom) whenever something here feels out of date.

---

## 1. Project Memory: `CLAUDE.md` and `/init`

`CLAUDE.md` is a plain markdown file that Claude automatically reads and keeps in context for **every prompt** in that project. It's the place to describe your stack, conventions, commands to run tests/builds, and anything else you'd tell a new engineer on day one.

- Run **`/init`** inside a project and Claude Code will scan your codebase and generate a starter `CLAUDE.md` for you.
- You aren't limited to one file. You can drop a `CLAUDE.md` into any subfolder — when Claude works with files in that folder, it loads that folder's `CLAUDE.md` too. This is useful for giving module-specific instructions (e.g., a different `CLAUDE.md` inside `/backend` vs `/frontend`).
- There's also a **user-level** memory file (in your home directory) that applies across *all* your projects, separate from the per-project one — handy for personal preferences (e.g., "always use pnpm, not npm").

> 💡 Tip: Keep `CLAUDE.md` short and high-signal. A bloated memory file wastes context on every single prompt.

## 2. Auto Memory (`MEMORY.md`)

Beyond the memory you write yourself, Claude Code can automatically notice and save important facts it learns while working, storing them in a `MEMORY.md` file so it "remembers" across sessions rather than starting fresh every time.

- Toggle this behavior on/off with **`/memory`**.
- Because this is Claude generating and saving its own notes, it's worth periodically skimming `MEMORY.md` to make sure what it's "learned" is actually correct — treat it like reviewing a teammate's notes, not a black box.

## 3. Skills

A **Skill** packages up reusable expertise that Claude can pull in *on its own* when it recognizes a matching task — you don't have to invoke it by name.

Typical folder layout:
```
skills/
  code-review/
    SKILL.md          # required — the main instructions
    references/
      ref.md           # optional — extra reference material, loaded only if needed
```

`SKILL.md` starts with YAML frontmatter, then the instructions Claude should follow:

```markdown
---
name: code-review
description: Review code for bugs, security or performance issues. Use this
  skill when asked to perform code reviews or after finishing major tasks or
  after refactoring code.
allowed-tools: Read
---

MODE: $ARGUMENTS

If Mode is one of the following, adjust the review as described:
- MODE == BUGS: Focus ONLY on logical or other bugs.
- MODE == SECURITY: Focus ONLY on security issues.
- MODE == PERFORMANCE: Focus ONLY on performance issues.

MODE can also be a combination like "BUGS,SECURITY" — combine those reviews.
If MODE is empty or anything else, perform a thorough, general code review.

Perform an in-depth review of the entire codebase, file by file. Don't rush —
understand the structure and architecture first. Produce a detailed report.
```

- **`description`** is what Claude matches against your request to decide *whether* to auto-trigger this skill — write it like you're explaining to a colleague when this is useful.
- **`allowed-tools`** restricts what the skill is permitted to use (e.g., `Read` only, so a "review" skill can't accidentally edit files).
- **`$ARGUMENTS`** is a placeholder Claude fills in from context/instructions when the skill runs.

> ⚠️ Correction note: keep only **one** `description:` key in the frontmatter block. Duplicating it (as in some early drafts of this file) is invalid YAML — the second one silently overwrites the first.

## 4. Slash Commands

A **Command** is a prompt shortcut *you* trigger manually by typing `/command-name`, instead of Claude deciding to use it. They live in a `commands/` folder as markdown files:

```
commands/
  code-review.md
```

```markdown
---
allowed-tools: Read(*)
description: Perform a code review
---

MODE: $ARGUMENTS
...
```

This looks almost identical to a Skill — same frontmatter idea, same `$ARGUMENTS` templating — but the key difference is *who* decides to run it:

- Type `/code-review SECURITY` → `$ARGUMENTS` becomes `SECURITY`.
- Claude never auto-runs a command on its own; you always call it explicitly.

## 5. Skills vs. Commands vs. Sub-Agents vs. Hooks

These four are easy to mix up when you're starting out. The short version:

| Concept | Triggered by | Lives in | Best for |
|---|---|---|---|
| **Skill** | Claude, automatically, when the task matches the `description` | `skills/<name>/SKILL.md` | Reusable expertise Claude should recognize on its own |
| **Command** | You, manually, via `/name` | `commands/<name>.md` | Quick, repeatable prompts you invoke yourself |
| **Sub-agent** | Claude (delegation) or you, explicitly | `agents/<name>.md` | Handing a focused sub-task to a specialized "persona" with its own tools/model |
| **Hook** | An event in Claude Code's lifecycle (e.g., after a file edit) | `settings.json` | Deterministic automation/guardrails — runs the same way every time, no AI judgment involved |

In short: **slash commands are manual shortcuts; hooks are automatic, deterministic triggers** that run in the background as rigid guardrails, with no AI decision-making in the loop.

## 6. Hooks

Hooks let Claude Code react to its own lifecycle events — for example, automatically running a formatter every time Claude edits or writes a file. They're configured in `settings.json`:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "npm run format"
          }
        ]
      }
    ]
  }
}
```

- **Event name** (e.g., `PostToolUse`) — other common events include `PreToolUse`, `UserPromptSubmit`, and `Stop`.
- **`matcher`** — a regex matched against tool names, so `"Edit|Write"` fires on either the Edit or Write tool.
- **`type`** — most commonly `"command"` (runs a shell command); check current docs for any other supported types in your version, since this list can grow over time.

> ⚠️ Correction note: the original snippet had a stray bracket that made the JSON invalid — `PostToolUse` should be an array of objects, each with its own `matcher` and `hooks`, as shown above.

## 7. `CLAUDE_PROJECT_DIR`

Inside a hook's `command`, Claude Code exposes an environment variable, `CLAUDE_PROJECT_DIR`, that always resolves to your project's root — regardless of what your current working directory happens to be. This makes hook commands portable:

```bash
cd "$CLAUDE_PROJECT_DIR" && npm run lint
```

## 8. Sub-Agents

A **sub-agent** is a specialized assistant with its own system prompt, its own restricted toolset, and optionally its own (cheaper/faster or more capable) model — useful for delegating a well-defined sub-task. You reference sub-agents in your `CLAUDE.md` so Claude knows they exist and when to use them.

```
agents/
  DocsExplorer.md
```

```markdown
---
name: DocsExplorer
description: Documentation lookup specialist. Use proactively when needing
  docs for any library, framework, or technology. Fetches docs in parallel
  for multiple technologies.
tools: WebFetch, WebSearch, Skill, MCPSearch
model: sonnet
---

You are a documentation specialist that fetches up-to-date docs for
libraries, frameworks, and technologies...
```

- **`tools`** scopes exactly what the sub-agent can touch (here, no file-editing tools at all — it can only search and fetch).
- **`model`** lets you pick a different model for this sub-agent than your main session — e.g., a smaller/cheaper model for a narrow, repetitive job.

## 9. The "Ralph" Loop (`ralph.sh`)

This is a community-popularized pattern (nicknamed the "Ralph" technique) for running Claude Code **unattended, in a loop**, so it keeps working through a backlog of tasks without you approving every single step.

- Run with: `./ralph.sh <number_of_iterations>`
- Because it runs without a human in the loop, you typically need to enable an unattended/sandboxed permission mode in `settings.json` (e.g., a `"sandbox": true`-style setting) so Claude doesn't stop and wait for confirmation on every action.
- Good for rapid prototyping; **costs more** because it's making many autonomous model calls in sequence, and mistakes can compound across iterations if nothing is watching.

> ⚠️ Note: this is a community-developed workflow pattern, not a single first-party Anthropic command, and the exact permission/sandbox flags have changed across Claude Code versions. Double-check the current docs before relying on it, and always review what it did once a run finishes.

## 10. Remote Environments & Dispatch

- **`/remote-env`** — offloads a task to a cloud-hosted environment instead of running it on your own machine, so long-running work doesn't tie up your laptop.
- **Dispatch** — send a task from your phone to your laptop, or start work on one device and pick it back up on another.
- **`/remote-control`** — continue/steer a session that was started on a different device (e.g., started on desktop, checked on mobile).

## 11. Git Worktrees

Worktrees are a **Git** feature (not unique to Claude Code) that Claude Code workflows lean on heavily for parallel work: `git worktree` lets you check out a second branch into a completely separate folder, as an independent copy of the repo, while your main checkout stays untouched.

Why this matters for AI-assisted coding: you can run **multiple Claude Code sessions in parallel**, each in its own worktree/branch, without them stepping on each other's changes. When a session's work is ready, you merge that worktree's branch back into your main branch and remove the worktree.

## 12. IDE & Desktop Features

A few workflow features available in the IDE extensions / desktop app:

- **Preview** — configure via `launch.json` so Claude Code knows how to launch/preview your app.
- **Tasks** — integrates with your editor's task runner.
- **Diff** — review Claude's proposed changes as a diff before accepting them.
- **Plan mode** — Claude proposes a step-by-step plan and waits for your go-ahead *before* touching any files — good for bigger or riskier changes.
- **Terminal** — an integrated terminal inside the Claude Code interface.

## 13. Channels (Chat Integrations)

Claude Code can be connected to a chat platform (e.g., a Slack channel), letting you send prompts and get responses without opening a terminal or IDE at all — useful for quick asks or keeping a team in the loop on a shared channel.

## 14. Scheduling Tasks (`/schedule`)

**`/schedule`** lets you set up Claude Code to run a task automatically later, or on a recurring basis — e.g., "run the test suite every night and report failures" — similar in spirit to a cron job, but driven by a natural-language task description.

---

## Quick Reference Cheat Sheet

| Feature | Command / File | Purpose |
|---|---|---|
| Project memory | `CLAUDE.md`, `/init` | Persistent project context in every prompt |
| Auto memory | `MEMORY.md`, `/memory` | Claude's self-generated running notes |
| Skill | `skills/<name>/SKILL.md` | Auto-triggered reusable expertise |
| Command | `commands/<name>.md` | Manual `/name` shortcut, supports `$ARGUMENTS` |
| Hook | `settings.json` → `hooks` | Deterministic automation on lifecycle events |
| Sub-agent | `agents/<name>.md` | Delegated specialist with scoped tools/model |
| Ralph loop | `ralph.sh <n>` | Unattended repeated iterations (community pattern) |
| Remote env | `/remote-env` | Offload a task to the cloud |
| Remote control | `/remote-control` | Resume a session from another device |
| Worktrees | `git worktree add ...` | Parallel Claude Code sessions, isolated branches |
| Plan mode | (IDE feature) | Approve a plan before Claude edits anything |
| Scheduling | `/schedule` | Recurring/future automated runs |

## Where to Learn More

Claude Code changes fast, and some of the workflow features above (remote environments, dispatch, channels, scheduling, the Ralph loop) are newer or community-driven, so it's worth checking the official docs for the latest exact syntax and availability:

- Claude Code overview: https://docs.claude.com/en/docs/claude-code/overview
- Claude Code docs map (good starting index): https://docs.anthropic.com/en/docs/claude-code/claude_code_docs_map.md
