![cruise, a minimalistic software factory: a terminal run takes a ticket from ready to start to a draft PR](assets/hero.svg)

# cruise

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**Your backlog does not care that you are tired. `cruise` does not get tired.**

`cruise` is a minimalistic software factory: a plugin for [Claude Code](https://code.claude.com). You mark tickets as ready to start. It does the work. You review the result and take the credit.

> Status: MVP. It works. It also has opinions about your tickets.

## ⚡ Quick start

1. Install the plugin:

   ```text
   /plugin marketplace add alexander-danilenko/cruise-claude-code-plugin
   /plugin install cruise@cruise
   ```

2. Answer a few questions about your project, one time. `cruise` saves the answers as instructions, usually in your `CLAUDE.md`:

   ```text
   /cruise:init
   ```

3. Start the factory. Then go to bed:

   ```text
   /cruise:run
   ```

## 💡 Why it exists

Claude Code can finish a full ticket. But you must sit there and type "continue", like a very expensive Enter key.

`cruise` types it for you. You keep two jobs:

1. **Before:** decide which tickets are ready to start.
2. **After:** review the result.

## ⚙️ How it works

🟡 You. 🔵 `cruise`. Count the yellow boxes. That is your workload.

```mermaid
flowchart LR
    ready["👤 You mark tickets<br/>as ready to start"] --> take["Take a ticket"]
    take --> work["Plan, implement, review"]
    work -- "done" --> deliver["Deliver a draft PR"]
    work -- "stuck" --> blocked["Write the question<br/>on the ticket"]
    deliver --> more{"More tickets?"}
    blocked --> more
    more -- "yes" --> take
    more -- "no" --> check["👤 You review the PRs<br/>and answer the questions"]

    classDef you fill:#fcd34d,stroke:#b45309,color:#1c1917
    classDef cruise fill:#bae6fd,stroke:#0369a1,color:#0c4a6e
    class ready,check you
    class take,work,deliver,blocked,more cruise
```

A draft PR is only the default. Your `CLAUDE.md` is the boss. If it describes a different process, `cruise` follows that process and does not start a debate.

> [!TIP]
> **Is one review still too much work?** Add this to your `CLAUDE.md`: "When the checks and the review pass, merge the PR and close the ticket." Now you only answer questions on blocked tickets. Be brave, or have good tests.

## 🎮 Commands

| Command | What it does |
|---|---|
| `/cruise:run` | Works through all tickets that are ready to start, one after another. |
| `/cruise:run PROJ-123` | Works on one ticket. |
| `/cruise:run only bugs` | Works on the tickets that match your filter. Plain words are fine. |
| `/cruise:run-ticket PROJ-123` | Ships one ticket without the preflight. It uses a safe default for each missing fact and records it as a decision. |
| `/cruise:preflight` | Shows what the factory knows about your project. Changes nothing. |
| `/cruise:init` | Asks you about the gaps and writes the answers into your instruction files. |

> [!IMPORTANT]
> `/cruise:run` does not guess. If a project fact is missing, it stops before it touches a ticket. Then run `/cruise:init`.

## 🧭 What cruise is not

- **Not a product manager.** It does not decide what to build. You still have to know that.
- **Not a new process.** It uses your branch names, your commit format, and your review form. It brings no ticket template. You are welcome.
- **Not a tracker.** Tickets stay where they are: Jira, Linear, GitHub Projects, or that folder of Markdown files you do not talk about.
- **Not a framework.** It uses only native Claude Code features and official Anthropic plugins. Your `node_modules` is heavy enough.

## 🛡️ Why you can leave it alone

- **It confesses.** It records each decision with its reason. By default, the decisions are in the PR description.
- **It doubts itself.** Reviewers look for defects. Then a separate verifier tries to disprove each finding.
- **It does not show off.** You get no unasked tests, docs, or refactors.
- **It asks before it guesses.** If a ticket needs your decision, you get the options, their pros and cons, and a recommendation on the ticket. The unfinished work waits in a `git stash` on the same computer and is never committed. Write your answer on the ticket and remove the blocked status. The next run continues from there.
- **It survives a crash.** Progress stays in your tracker and your repository. After a crash or a usage limit, the next run continues the ticket.

## 🧩 Optional plugins

`cruise` needs no other plugin. You can stop reading here. If one of these is installed, `cruise` can use it.

<details>
<summary>You did not stop reading. Show the plugins.</summary>

All of them are in the [official marketplace](https://github.com/anthropics/claude-plugins-official):

```text
/plugin install <name>@claude-plugins-official
```

| Plugin | What the factory gains |
|---|---|
| `github`, `gitlab`, `linear`, `asana` | Access to your tracker and code host. Install only the ones your project uses. |
| `typescript-lsp`, `gopls-lsp`, `pyright-lsp`, `rust-analyzer-lsp`, and others | Precise code navigation, and diagnostics after each edit. |
| `security-guidance` | Security warnings on edits and a security review of each diff. It adds token cost to every ticket. |
| `pr-review-toolkit` | More lenses for the review, such as silent failures and test coverage. |
| `session-report` | A token usage report after a run. Sit down before you open it. |
| `playwright` | Browser checks for UI tickets. |
| `frontend-design` | Better UI output for frontend tickets. |
| `feature-dev` | Exploration and architecture agents for the Plan phase. |
| `hookify` | Your own guardrails for unattended runs. |
| `claude-md-management` | `CLAUDE.md` updates from what a run learned. |

</details>

## 🛳️ The name

Cruise control: you choose the destination, and the machine holds the speed. Also a cruise: someone else steers the ship, and you are near the buffet.

## 📄 License

[MIT](LICENSE). Free, like the advice in your code reviews.
