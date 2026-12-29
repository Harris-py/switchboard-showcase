# Switchboard

Makes Claude Code and Codex work as one team, on your own computer.

[![Switchboard front page](images/cover.webp)](https://harris-py.github.io/projects/switchboard.html)

![Claude reaches its limit in the middle of a job and Codex carries on from the saved step](images/demo.gif)

*Claude reaches its limit mid-job, and Codex carries on.*

![The dashboard with demo data](images/dashboard.webp)

*The dashboard, with demo data.*

## How it works

1. **Shared context.** Every session starts with the task state, git status and what the other agent is doing.
2. **Smart routing.** Each job goes to the agent that suits it and has usage left.
3. **Hand-over.** When one agent reaches its limit, the next continues from the last checkpoint.
4. **Separate branches.** Each writing job gets its own git worktree.
5. **You merge.** Review the diff in the dashboard. Nothing reaches your branch without a merge.

It only starts the official `claude` and `codex` command-line tools. It never reads your logins.

**Built with** TypeScript, Node.js and MCP.

## Limits

- Supports Claude Code and Codex today. The others on the front page are planned.
- Early version for one user, made for macOS first.

## Source code

The source is private. This repository holds only the description and pictures, so there is nothing to install.

Questions: m.haris2124@gmail.com

Not affiliated with Anthropic, OpenAI or Google.
