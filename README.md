![cruise, a minimalistic software factory: a terminal run takes a ticket from ready to start to a draft PR](assets/hero.svg)

# cruise

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**Set the destination. Claude Code does the driving.**

`cruise` is a **minimalistic software factory**: a plugin for [Claude Code](https://code.claude.com). You mark tickets as ready to start. It does the work. You review the result.

> Status: MVP.

## 💡 Why it exists

**The problem:** Claude Code can finish a full ticket, but you must keep it moving.

- You pick each ticket and explain it.
- You ask for the plan, the checks, the review, and the PR.
- You start again after a usage limit or a crash.

**When you leave, the work stops.**

**The fix:** `cruise` keeps it moving. You keep only two jobs:

1. **Before:** decide which tickets are ready to start.
2. **After:** review the result.

Your backlog moves while you sleep.

## 🧭 What cruise is and is not

| cruise IS | cruise IS NOT |
|---|---|
| ✅ **Is a loop over tickets that are ready to start.**<br>It takes them one after another, from the tracker to delivery. | ❌ **Is not a product manager.**<br>It does not decide what to build or which tickets are ready to start. |
| ✅ **Is a guest in your project.**<br>It follows your branch names, commit format, and review form. | ❌ **Is not a new process.**<br>It brings no git flow, ticket template, or required fields. |
| ✅ **Is a worker on your tracker.**<br>Jira, Linear, GitHub Projects, or a folder of Markdown files. | ❌ **Is not a tracker.**<br>Your tickets and their progress stay where they are now. |
| ✅ **Is unattended between two gates.**<br>You approve what starts and review what comes out. | ❌ **Is not a replacement for your review.**<br>It merges PRs only if your instructions say so. |
| ✅ **Is a thin layer on Claude Code.**<br>It uses native features and official Anthropic plugins only. | ❌ **Is not a framework.**<br>It adds no third-party packages, servers, or services. |

## ⚙️ How it works

🟡 Yellow = you. 🔵 Blue = `cruise`.

```mermaid
flowchart LR
    ready["👤 You mark<br/>tickets as ready to start"] --> take["1. Take<br/>a ticket"]
    take --> plan["2. Plan<br/>the change"]
    plan --> implement["3. Write<br/>the code"]
    implement --> review["4. Review<br/>and fix"]
    review --> deliver["5. Open<br/>a draft PR"]
    deliver -- "next ticket" --> take
    deliver -- "no tickets left" --> check["👤 You review<br/>the PRs"]

    classDef you fill:#fcd34d,stroke:#b45309,color:#1c1917
    classDef cruise fill:#bae6fd,stroke:#0369a1,color:#0c4a6e
    class ready,check you
    class take,plan,implement,review,deliver cruise
```

- **Stuck on a ticket?** `cruise` writes the question or the problem on the ticket, marks it as blocked, and takes the next one.
- **No PRs in your project? No ADRs?** `cruise` does not force a process on you. Describe how your project works in its `CLAUDE.md`, and `cruise` follows it.

> [!TIP]
> **🤖 Want a fully automated workflow?** You decide what "done" means for a ticket. By default, the last step is yours: you check the work and merge it. To remove that step, add an instruction to your `CLAUDE.md`, for example: "When the checks and the review pass, merge the PR and close the ticket."

## 🔩 What is inside

You type one command: `/cruise:run`. It starts the rest.

```mermaid
flowchart LR
    you["👤 You"] -- "start" --> run["<b><code>/cruise:run</code></b><br/>loops over tickets"]

    run -- "uses first" --> preflight["<b><code>/cruise:preflight</code></b><br/>finds project facts"]
    run -- "uses for each ticket" --> one["<b><code>/cruise:run-ticket</code></b><br/>ships one ticket"]
    one -- "starts" --> reviewers["Reviewers<br/>look for defects"]
    reviewers -- "findings" --> verifier["Verifier<br/>filters false alarms"]

    preflight -- "reads" --> rules[("CLAUDE.md<br/>your rules")]
    run -- "picks tickets" --> tracker[("Your tracker")]
    one -- "updates" --> tracker
    one -- "pushes code" --> repo[("Your repository<br/>branch and PR")]

    classDef you fill:#fcd34d,stroke:#b45309,color:#1c1917
    classDef cruise fill:#bae6fd,stroke:#0369a1,color:#0c4a6e
    classDef yours fill:#bbf7d0,stroke:#15803d,color:#052e16
    class you you
    class run,preflight,one,reviewers,verifier cruise
    class rules,tracker,repo yours
```

🟢 Green = things you already have. `cruise` keeps its progress there, not in a database of its own.

## ⚡ Quick start

1. Install the plugin:

   ```text
   /plugin marketplace add alexander-danilenko/cruise-claude-code-plugin
   /plugin install cruise@cruise
   ```

2. Set up the project, one time. Answer the questions. It saves the answers in your `CLAUDE.md`:

   ```text
   /cruise:init
   ```

3. Start it, then walk away:

   ```text
   /cruise:run
   ```

## 🎮 Commands

| Command | What it does |
|---|---|
| `/cruise:run` | Works through all tickets that are ready to start, one after another. |
| `/cruise:run PROJ-123` | Works on one ticket. |
| `/cruise:run only bugs` | Works on the tickets that match a filter in plain words. |
| `/cruise:run-ticket PROJ-123` | Ships one ticket without the preflight. It uses safe defaults, such as a draft PR, and records each one in the PR description. |
| `/cruise:preflight` | Shows what the factory knows about your project. Changes nothing. |
| `/cruise:init` | Finds the missing facts, asks you about them, and writes them into your `CLAUDE.md`. |

If `/cruise:run` does not know your project well enough, it stops before it touches a ticket. Then run `/cruise:init`.

## 🛡️ Why you can leave it alone

- **No hidden decisions.** Each choice it makes alone is written down with the reason. By default, look in the PR description.
- **Fewer false alarms.** A separate verifier tries to disprove each review finding before `cruise` fixes it.
- **No giant diffs.** You get no unasked tests, docs, or refactors.
- **No lost work.** After a usage limit or a crash, the next run continues the ticket.
- **No mixed-up tickets.** Each ticket gets its own context.
- **No surprise changes.** A breaking change gets a major version and a migration note.

## 🧩 Optional plugins

**You can skip this section.** `cruise` needs no other plugin. If one of these is installed, `cruise` uses it.

<details>
<summary>Show the plugins</summary>

All of them come from the official marketplace:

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

</details>

## 🛳️ The name

Cruise control: you choose the destination, the machine holds the course, and your hands stay near the wheel. Also a cruise: a comfortable trip on a ship that someone else steers.

## 📄 License

[MIT](LICENSE)
