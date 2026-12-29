# Glossary

Skills use only these terms, each with one meaning. A tracker name, field, status value, or label from one project is wrong in the next. Add a term only when this project uses it with its own meaning.

## Tickets

- **Tracker** - the system where the project keeps its tickets.
- **Ticket** - a unit of work. **Sub-ticket** - a ticket that is part of a bigger one.
- **Status** - where a ticket is in its lifecycle. Read the project's own statuses instead of assuming names like "To Do" or "Done".
- **Reference** - a link from a ticket to anything else (spec, PR, commit, another ticket).
- **Dependency** - a ticket that must be finished before another can start. **Blocker** - anything that stops a ticket now.

## Factory

- **Factory** - the plugin at work on tickets without a human. **Run** - one execution of the factory, from the first ticket to the final report.
- **Phase** - one step of the work on a ticket: Take, Plan, Implement, Review, Deliver.
- **Ready to start** (short form: **ready**) - a human decided that work on the ticket can start.
- **Taken** - the factory marked the ticket as its own.
- **Blocked** - the ticket has a blocker and the factory stopped work on it.
- **Delivered** - the work is in the form the project uses for review.
- **Decision** - a choice that the factory made alone between two or more valid options.
- **Decision log** - the place where the factory records each decision with its options, its reason, and its tradeoffs.

## Review

- **Lens** - one point of view for a review, such as security.
- **Finding** - one defect that a reviewer reports.
- **Severity** - how bad a finding is:
  - **P0** - data loss, a security hole, or a broken main flow.
  - **P1** - wrong behavior in a common case.
  - **P2** - wrong behavior in a rare case.
  - **P3** - no change in behavior, such as naming or style.

## Setup

- **Fact** - one piece of project context that the factory needs.
- **Proof** - the source that shows a fact is true.
- **Gap** - a fact that has no proof.
