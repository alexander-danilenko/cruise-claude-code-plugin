![cruise: a terminal run takes a ticket from ready to a draft PR](assets/hero.svg)

# cruise

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**Set the destination. Claude Code does the driving.**

`cruise` is a software factory for [Claude Code](https://code.claude.com). You mark tickets as ready. It plans, builds, reviews, and delivers each one for your review. Nobody needs to watch it.

> Status: MVP.

## 🏭 What is a software factory?

A software factory turns tickets into code that is ready for review, with no human between the start and the end. A human does two jobs: decide what is ready, and review what comes out. The factory does all the work between.

It has three purposes:

- **Your backlog moves while you are away.** Tickets go to review while you sleep, sit in meetings, or work on the hard problem.
- **Each ticket gets the full process.** Plan, checks, review, PR. No step is skipped on a busy day.
- **Your time goes to decisions.** You decide what to build and whether the result is good. The factory does the typing between.

## 🚀 Why cruise

**🧭 It works your way:**

- **Your rules, not ours.** Your tracker, branch names, commit format, and review form. `cruise` reads them from your `CLAUDE.md` and your git history. It brings no process of its own.
- **Any tracker.** Jira, Linear, GitHub Projects, or a folder of Markdown files that you edit by hand.
- **Only the gates you want.** By default you approve what starts and review what comes out. If your instructions say to merge PRs automatically, `cruise` merges them.

**🛡️ It earns your trust:**

- **Every decision explained.** Each choice that the factory makes alone goes into the PR description, with the options and the reason.
- **Reviews without false alarms.** Each finding has a file, a line, and a failure scenario. A separate verifier tries to disprove it before anything gets fixed.
- **Small diffs.** Each phase stops when it is done. No unasked tests, docs, or refactors for you to review.
- **Survives limits and crashes.** Progress lives in the tracker and the branch. After a usage limit or a crash, the run continues the ticket. It does not start again.

**⚓ It lasts:**

- **Thin on purpose.** `cruise` owns only the loop. Each new model needs fewer instructions, so a large prompt set gets worse with each release. `cruise` writes only what the current model gets wrong without it.
- **Fresh context for each ticket.** Ticket 10 gets the same clean start as ticket 1, so a long run does not drift.
- **Zero dependencies.** It runs on a clean Claude Code install, with native features and official Anthropic plugins only.
- **A stable contract.** Skill names and arguments do not change without notice. A breaking change gets a major version and a migration note.

## ⚙️ How it works

For each ready ticket, `cruise`:

1. **Takes** the ticket and marks it as taken in your tracker.
2. **Plans** the change, or goes straight to the work when the ticket is clear.
3. **Implements** it in an isolated worktree until your project's checks pass.
4. **Reviews** the diff from several points of view, removes the false findings, and fixes the real ones.
5. **Delivers** it in the form that your project uses for review, then takes the next ticket.

🙋 If a ticket needs a human answer, `cruise` writes the question on the ticket, marks it as blocked, and goes to the next one.

## ⚡ Quick start

1. Install the plugin:

   ```text
   /plugin marketplace add alexander-danilenko/cruise-claude-code-plugin
   /plugin install cruise@cruise
   ```

2. Set up the project one time. The factory shows what it knows, asks only about what it cannot find, and writes the answers into your `CLAUDE.md`:

   ```text
   /cruise:init
   ```

3. Start the factory:

   ```text
   /cruise:run
   ```

## 🎮 Commands

| Command | What it does |
|---|---|
| `/cruise:run` | Works through all ready tickets, one after another. |
| `/cruise:run PROJ-123` | Works on one ticket. |
| `/cruise:run only bugs` | Works on the tickets that match a filter in plain words. |
| `/cruise:run-ticket PROJ-123` | Ships one ticket without the preflight. It uses safe defaults, such as a draft PR, and records each one in the PR description. |
| `/cruise:preflight` | Shows what the factory knows about your project. Changes nothing. |
| `/cruise:init` | Finds the missing facts, asks you about them, and writes them into your `CLAUDE.md`. |

`/cruise:run` starts with a preflight. It looks for your tracker, ticket statuses, git flow, and delivery form. If one is missing, the run stops before it touches a ticket and tells you to run `/cruise:init`.

## 🧩 Recommended plugins

`cruise` needs no other plugin. The plugins below are optional. When one is installed, the factory uses it. All of them come from the official marketplace:

```text
/plugin install <name>@claude-plugins-official
```

| Plugin | What the factory gains |
|---|---|
| [`github`](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/github), [`gitlab`](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/gitlab), [`linear`](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/linear), [`asana`](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/asana) | Access to your tracker and code host. Install the one your project uses. These are vendor-maintained MCP servers. |
| LSP plugin for your language ([`typescript-lsp`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/typescript-lsp), [`gopls-lsp`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/gopls-lsp), [`pyright-lsp`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/pyright-lsp), [`rust-analyzer-lsp`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/rust-analyzer-lsp), and others) | Precise code navigation and diagnostics after each edit. |
| [`security-guidance`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/security-guidance) | Security warnings on edits and a security review of each diff. It adds token cost to every ticket. |
| [`pr-review-toolkit`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/pr-review-toolkit) | More review points of view, such as silent failures and test coverage. |
| [`session-report`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/session-report) | A token usage report after a run, which shows what each ticket cost. |

Useful for some projects:

- [`playwright`](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/playwright) - browser checks for UI tickets.
- [`frontend-design`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/frontend-design) - better UI output for frontend tickets.
- [`feature-dev`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/feature-dev) - exploration and architecture agents for the planning phase.
- [`hookify`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/hookify) - your own guardrails for unattended runs.
- [`claude-md-management`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/claude-md-management) - turns what a run learned into `CLAUDE.md` updates.

## 🛳️ The name

Cruise control: you choose the destination, the machine holds the course, and your hands stay near the wheel. Also a cruise: a comfortable trip on a ship that someone else steers.

## 📄 License

[MIT](LICENSE)
