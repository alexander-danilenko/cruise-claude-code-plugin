![cruise: a terminal run takes a ticket from ready to a draft PR](assets/hero.svg)

# cruise

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**Set the destination. Claude Code does the driving.**

`cruise` is a software factory for [Claude Code](https://code.claude.com). It takes the tickets your project marks as ready and drives each one through plan, implementation, review, and delivery while you do something else. You stay at the only gates you care about.

It is a thin plugin on purpose. `cruise` owns only the loop. The model, the harness, and your project's own instructions do the rest.

> Status: MVP. `/cruise:run` works through tickets one at a time, and `/cruise:run-ticket` ships one. `/cruise:init` fills in what the factory cannot find.

## Why another factory

Most software factory plugins are large instruction sets that take over how the work is done. That has a cost, and it grows with every model release.

**Instructions age faster than models.** Each new model needs fewer instructions to understand a task. A workflow tuned for last year's model spends this year's context on things the model already knows, and extra instructions lower accuracy as well as raise cost. `cruise` writes only what the current model would get wrong without the text.

**Universal means tuned for the weakest.** A plugin that supports several harnesses must write for the least capable one. `cruise` is for Claude Code only. It uses what the harness already gives: workflows, subagents, forks, worktrees, scheduling, and resume after a usage limit.

**A factory is a dependency, not a product.** A community plugin with auto-update can change its public contract on any day, and your unattended setup breaks overnight. `cruise` builds only on Anthropic's official plugins and native features, and keeps its own skill names, arguments, and settings stable. A breaking change gets a major version and a migration note.

**Your project already has rules.** It has a tracker, a branching model, a commit format, and a code style. Claude Code already knows them from your `CLAUDE.md` and your history. `cruise` does not bring its own.

## What `cruise` does

1. Takes a ticket your project considers ready and marks it as taken.
2. Plans it, or goes straight to the work when the ticket is clear.
3. Implements it in an isolated worktree until your project's checks pass.
4. Reviews the diff from several angles, tries to disprove each finding, and fixes the confirmed ones.
5. Delivers it in the form your project uses for review, then takes the next ticket.

A ticket that needs a human answer is marked as blocked with the question, and the run moves on.

## What you get

- **Zero dependencies.** `cruise` runs on a clean Claude Code install. Official plugins are [recommended](#recommended-plugins), never required.
- **Zero configuration.** `cruise` infers the tracker, the git flow, and the review process from your project. If your instructions say to merge PRs automatically, it merges them.
- **Any tracker.** Jira, Linear, GitHub Projects, or a folder of Markdown files you edit by hand.
- **Any git flow.** Your branch names, your commit format, your merge strategy.
- **Only the gates you want.** By default a human decides what is ready and reviews what comes out. Your project's instructions can remove either gate. The goal is not to take control from you. The goal is to leave you only the decisions you want to make.
- **Runs that survive limits and crashes.** Progress lives in the tracker, not in the session. After a usage limit resets or a session dies, the run continues the ticket instead of starting it again.
- **Small diffs.** A phase stops when it is done. No unasked tests, docs, or refactors for you to review.
- **Reviews you can trust.** Each finding has a file, a line, and a concrete failure scenario, and a separate verifier tries to disprove it. Zero findings is a valid result.
- **Lower token cost.** Context is collected once and shared by the subagents through the prompt cache.

## The name

Cruise control: you choose the destination, the machine holds the course, and your hands stay near the wheel. Also a cruise: a comfortable trip on a ship that someone else steers.

## Install

```text
/plugin marketplace add alexander-danilenko/cruise-claude-code-plugin
/plugin install cruise@cruise
```

## Usage

```text
/cruise:run                 # all ready tickets, one after another
/cruise:run PROJ-123        # one ticket
/cruise:run only bugs       # a filter in plain words
/cruise:run-ticket PROJ-123 # one ticket, no preflight checks
/cruise:preflight           # what the factory knows, read-only
```

Each ticket runs in its own fresh context, so a long run does not slow down or drift.

`/cruise:run` starts with a preflight: it looks for the tracker, the ticket statuses, the git flow, and the delivery form in your instructions and history. If one is missing, the run stops before it touches a ticket and asks you to run:

```text
/cruise:init
```

It shows what the factory already knows about your project, asks only about what it cannot find, and writes the answers into your `CLAUDE.md`. It ends with the list of tickets a run would take. `/cruise:run-ticket` skips the preflight: it uses safe defaults, such as a draft PR, and records each one as a decision in the PR description.

## Recommended plugins

`cruise` needs no other plugin. It runs on native Claude Code features alone. The plugins below are optional: when one is installed, the factory uses it. All of them come from the official marketplace:

```text
/plugin install <name>@claude-plugins-official
```

| Plugin | What the factory gains |
|---|---|
| [`github`](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/github), [`gitlab`](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/gitlab), [`linear`](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/linear), [`asana`](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/asana) | Access to your tracker and code host. Install the one your project uses. These are vendor-maintained MCP servers. |
| LSP plugin for your language ([`typescript-lsp`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/typescript-lsp), [`gopls-lsp`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/gopls-lsp), [`pyright-lsp`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/pyright-lsp), [`rust-analyzer-lsp`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/rust-analyzer-lsp), and others) | Precise code navigation and diagnostics after each edit. |
| [`security-guidance`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/security-guidance) | Security warnings on edits and a security review of each diff. It adds token cost to every ticket. |
| [`pr-review-toolkit`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/pr-review-toolkit) | Extra review lenses, such as silent failures and test coverage. |
| [`session-report`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/session-report) | A token usage report after a run, which shows what each ticket cost. |

Useful for some projects:

- [`playwright`](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/playwright) - browser checks for UI tickets.
- [`frontend-design`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/frontend-design) - better UI output for frontend tickets.
- [`feature-dev`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/feature-dev) - exploration and architecture agents for the planning phase.
- [`hookify`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/hookify) - your own guardrails for unattended runs.
- [`claude-md-management`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/claude-md-management) - turns what a run learned into `CLAUDE.md` updates.

## License

[MIT](LICENSE)
