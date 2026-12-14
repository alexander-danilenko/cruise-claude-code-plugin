---
description: Finds proof for each project fact that the factory needs and shows the gaps. Changes nothing. Use before a run or a setup of the factory.
---

# Preflight

Find proof for each fact that the factory needs. Show the result. Do not change files, the tracker, or the git state, because a caller decides what to do with the gaps.

## Facts

The factory needs these facts:

- **Tracker**: where the project keeps its tickets.
- **Ticket marks**: how the project shows that a ticket is ready, taken, delivered, or blocked.
- **Git flow**: the branch that work starts from, and the branch that a PR targets.
- **Delivery**: the form of delivered work, such as a draft PR, a ready PR, or a merged PR. Include what changes on the ticket after delivery, such as its status or its assignee.
- **Decision log**: where the factory records each decision. If this fact has no proof, show the default value: the delivered work. Do not mark it as a gap, because the default is safe.

## 1. Find proof

Look for proof of each fact in these sources, in this order:

1. Instructions: the project's and the user's instruction files, such as `CLAUDE.md` and `CLAUDE.local.md`.
2. Memory.
3. The repository: git history, branch names, ticket keys in commits, PR history, and CI configuration.

If two sources disagree about a fact, the fact is a gap. A fact with no proof is also a gap.

The conversation is not proof. A statement there can be old, or about a different project. Do not search the conversation history or earlier sessions.

## 2. Show the result

Show one table with a row for each fact: the fact, its value, and its proof. Mark each gap.

Done: each fact has proof or is marked as a gap.
