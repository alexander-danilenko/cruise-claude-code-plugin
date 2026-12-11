---
description: Finds the project facts that the factory needs, asks the user only about the facts it cannot prove, and writes them as instructions. Use before the first run in a project.
disable-model-invocation: true
---

# Set up the factory

`/cruise:run` works without a human, so it cannot ask about a project fact that it cannot find. Find these facts now, while the user is here. Write each missing fact as an instruction that the run will read.

Change only instruction files. Do not change the tracker, the code, or the git state. This skill prepares a run and does not start one.

## Facts

The run needs these facts:

- **Tracker**: where the project keeps its tickets.
- **Ticket marks**: how the project shows that a ticket is ready, taken, delivered, or blocked.
- **Git flow**: the branch that work starts from, and the branch that a PR targets.
- **Delivery**: the form of delivered work, such as a draft PR, a ready PR, or a merged PR. Include what changes on the ticket after delivery, such as its status or its assignee.

## 1. Find proof

Look for proof of each fact in these sources, in this order:

1. Instructions: the project's and the user's instruction files, such as `CLAUDE.md` and `CLAUDE.local.md`.
2. Memory.
3. The repository: git history, branch names, ticket keys in commits, PR history, and CI configuration.

If two sources disagree about a fact, the fact is a gap. A fact with no proof is also a gap.

The conversation is not proof. A statement there can be old, or about a different project. Do not search the conversation history or earlier sessions.

For a gap about the tracker, look at the connected tools: MCP servers and command-line tools. A tool that is connected and authorized gives the suggested answer. A tool that is connected but not authorized gives no suggestion. A connected tool is a suggestion and not proof, because the user can have access to a tracker that this project does not use.

## 2. Show the preflight

Show one table with a row for each fact: the fact, its value, and its proof. Mark each gap.

## 3. Ask about the gaps

If there are no gaps, ask nothing and go to step 4.

Ask all the questions in one dialog, one question for each gap. Put the suggested answer first.

- If two trackers are authorized and the repository does not show which one the project uses, give both as options. Suggest neither, because a wrong tracker makes the full run wrong.
- If you found no tracker, ask where the tickets are. Do not create a tracker or a folder for tickets.
- As the last question, ask if there is anything else that the factory must know about this project.

## 4. Write the instructions

Write one instruction for each fact that the instruction files do not state. This includes a fact with proof only in memory or in the repository. Memory stays on one computer, and a teammate or a different session does not have it. Do not repeat a fact that the instruction files already state, because two copies can become different.

Write each instruction as an imperative sentence that the run can obey. Use the project's own names for statuses and branches.

Put the instructions below a `## Cruise` heading. If the heading is already in the file, update that section. Do not add a second section.

Select the file for each instruction:

- An instruction for each person who works on the project goes into the project's `CLAUDE.md`.
- An instruction for this user in this project goes into `CLAUDE.local.md`.
- An instruction for this user in all projects goes into the user's `CLAUDE.md`.

Show all the changes together, with the file for each change. Ask the user for approval one time. The user can change an instruction or move it to a different file. Then write the files.

<example>

```markdown
## Cruise

- Tickets are in Jira project SHOP. A ticket is ready when its status is "Ready for Dev".
- Set the status to "In Progress" when you take a ticket, and to "Code Review" when you deliver it.
- Start branches from `develop`. Open PRs against `develop`.
- Deliver as a draft PR. Do not merge.
```

</example>

## 5. Do a dry run

List the tickets that `/cruise:run` would select now, in order. Only read from the tracker. If you cannot reach the tracker or the code host, name it and show the error.

Done: the user knows which tickets the run will take, or what stops the run.
