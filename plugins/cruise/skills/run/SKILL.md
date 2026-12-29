---
description: Works through the project's ready tickets unattended. Takes each ticket through plan, implementation, review, and delivery for human review. Use when the user asks to run the factory or to work through ready tickets.
argument-hint: "[ticket reference or filter]"
---

# Run the factory

Take each ready ticket from the tracker to delivery. A human decides which tickets are ready, and a human reviews the delivered work. Do all the work between these two gates without a human.

Scope from the user: $ARGUMENTS

If the user gave no scope, work on all ready tickets. If the scope names tickets or gives a filter, work only on those tickets.

Do not ask the user a question during the run, because nobody is there to answer.

## Loop

1. Use the `/cruise:preflight` skill. If it shows a gap, stop and tell the user to run `/cruise:init`. A run without a fact guesses it.
2. Select one ticket in scope that has no open dependency and no blocker. First select a ticket that the factory took in an earlier run and did not deliver. Otherwise select the first ready ticket in the project's priority order.
   - A dependency with code is open until its code is in the branch that work starts from. The next ticket needs that code.
   - A dependency without code is open until it is finished.
3. Use the `/cruise:run-ticket` skill with the reference of this ticket. Wait for its result.
4. If the result says that the blocker stops all tickets, go to the final report.
5. Repeat from step 2 until step 2 finds no ticket. Then write the final report.

## Final report

Write a report that a human can read in two minutes. Start with the confirmed findings that were not fixed. Put the highest severity first. Then list each delivered ticket with a reference to its delivered work. List each blocked ticket with its question or blocker. List each ticket in scope that you did not select, with the reason. List the ideas for extras.
