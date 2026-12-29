# cruise

Claude Code plugin: a lightweight software factory that works through ready tickets unattended. It composes official Anthropic plugins, bundled skills, and native harness features. It owns only orchestration.

## Principles

These govern every change to the plugin. When a change conflicts with one of them, the principle wins.

- **Keep public contracts stable.** Skill and workflow names, arguments, `userConfig` keys, and documented behavior are contracts with users, and a silent change breaks their setups. Change one only for a real need. When a break is necessary, bump the major version and state the migration in the release notes.
- **Official dependencies only.** Build only on official Anthropic plugins, bundled skills, and native Claude Code features. Third-party plugins, MCP servers, and runtime packages add install steps and break on their own schedule.
- **Minimalism.** Make the smallest change that does the job: fewer instructions, fewer files, fewer options. Every line in a skill costs context in every run, so if the model already does the right thing without a line, delete it.
- **Git-flow agnostic.** Follow the branching model, branch naming, commit format, and merge strategy the project already uses, as stated in its CLAUDE.md or visible in its history. The plugin has no flow of its own.
- **Ticket-system agnostic.** Work with any tracker, from Jira and GitHub Projects to a folder of Markdown files the user edits by hand. Use only the concepts in GLOSSARY.md and let the model map them to the project's tracker.
- **Orchestrator, not dictator.** The plugin controls the execution loop, not the project. Skills work with whatever the project already has: infer project-specific details from the harness and the project's instructions, or leave them to the model. If a skill needs to say "the ticket must have X", the design is wrong.
- **Instructions over configuration.** The user's harness and project instructions, stated or inferred, decide behavior, so a plugin option is rarely the answer. If the project says to merge PRs automatically, the factory merges them. The plugin's own defaults apply only where the project is silent.
- **Trust the model.** Treat Claude as a brilliant new colleague: capable, but without this project's context. Give it the goal, the context, and the reason behind each constraint, then let it choose the steps. Write only what the current model would get wrong without the text, and drop workarounds for older models and harness versions.
- **Use the full harness.** Build on native Claude Code features: dynamic workflows, subagents, forks, auto-continue after a usage limit, and resume of interrupted workflows. Reimplementing them adds code that falls behind the next harness release.
- **Token efficiency.** Collect all needed context once, then run subagents as forks from that point. The forks share the cached input prefix instead of each loading the context again.
- **Limit friendly.** An unattended run keeps all data and progress when the 5-hour or 7-day limit is reached. Keep state outside the session (see The tracker is the log), so Claude's auto-continue after the limit reset resumes the work instead of restarting it.

## Vocabulary

GLOSSARY.md is the one source for the terms of this project.

- Before you name a concept, look for its term in the glossary. Use that term with its one meaning.
- If a project term is not in the glossary, add it with a one-sentence definition in the same change.
- If you rename or remove a term, update the glossary and each use of the term in the same change.
- Do not add common technical terms, such as API or commit. The glossary loads in every session, so each line costs context.

@GLOSSARY.md

## Design

- **Intent over names.** Describe each phase by intent ("review the diff and fix findings") and let the model pick the tool. Anthropic renames skills and commands (`/simplify` became `/code-review` in v2.1.147), so a name in a skill goes stale.
- **The tracker is the log.** Factory state lives in the tracker, not in the session. Mark a ticket as taken by the factory before work starts, using whatever the tracker offers. Every phase is idempotent: if work for the ticket already exists (branch, commit, PR, partial result), continue it instead of recreating it. Recovery works after any crash, not only after a usage limit.
- **Done means stop.** Give each phase a clear done condition, and when it is met, stop and report. Unasked extras (tests, docs, refactors, more review rounds) cost tokens and grow the diff the human reviews. The model can mention an extra in its report instead.
- **Two human gates.** A ticket enters when the project considers it ready to start. Work leaves in the form the project uses for review. Everything between runs unattended. If the project's instructions remove a gate (for example, merge PRs automatically), follow them.
- **Review economics.** Load the diff and its context once, fork one reviewer per lens (shared cached prefix, independent findings). The acceptance lens is the exception: it runs in a fresh subagent that does not see the author's reasons. Then one fresh verifier tries to disprove each finding. Findings contract: file:line, concrete failure scenario, severity. Zero findings is a valid result.

## Language

Write the text that you add or change in a skill, workflow, or agent prompt in ASD-STE100 Simplified Technical English. An agent obeys each instruction literally, so a word with two meanings, or a verb that sounds optional, gives two different behaviors.

- Write each step in the imperative, with one instruction in each sentence. A step has 20 words maximum. A descriptive sentence has 25 words maximum.
- Give the reason for a rule in one short sentence. The model applies the reason to cases the rule does not name.
- Tell the agent what to do. Use "do not" only for a hard boundary.
- Use calm wording. Do not use capitals for emphasis or words like "CRITICAL", because current models overreact to them.
- Use only the modals `can`, `will` and `must`. Do not use `should`, `may`, `might`, `could` or `would`.
- Put a condition before its command: "If X, do Y."
- Use one word for one concept in a skill. Do not change between synonyms, such as check, verify and validate.
- Do not use semicolons, contractions, idioms, `e.g.`, `i.e.` or `etc.`
- You can use a common technical term that has one meaning, such as API, commit, PR, JSON or webhook. For tickets, reviews, and the factory, use the terms in GLOSSARY.md.
- Keep code, identifiers, commands, paths, field names, and quoted text as they are, with their modals. Each one counts as one word.
- Write a reference to a cruise skill as `/cruise:{skillname}`, with the slash and the plugin name.

## Target model

- Write every skill for the latest Sonnet. Name the family, never a version.
- Before you create a skill or rewrite more than one section, read Anthropic's [prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md) and the latest Sonnet guide linked from its "Model-specific guidance" table. Apply them, but keep their rules out of this file: the pages change with each model release.
- To change how hard the model thinks, run the work in an agent with `effort:` in its frontmatter. An instruction to think less does not reliably work.
- If a skill or agent needs a stronger model, set `model:` in its frontmatter instead of making the model check which model it is.

## Layout

- `.claude-plugin/marketplace.json` - single-plugin marketplace, so the repo installs with `/plugin marketplace add`.
- `plugins/cruise/` - the plugin root. Keep `CLAUDE.md` out of it (`claude plugin validate` warns, and it does not load as context there).

## Development

These rules apply to this repository only, not to projects the plugin runs on.

- Validate: `claude plugin validate ./plugins/cruise --strict`
- Try locally: `claude --plugin-dir ./plugins/cruise`
- Commits: Conventional Commits (`feat:`, `fix:`, `chore:`).
- Code, comments, and docs in English.

## Cruise

These rules apply to this repository only, not to projects the plugin runs on.

- Tickets are GitHub issues in the project https://github.com/users/alexander-danilenko/projects/4. A ticket is ready when its status is "Ready to start".
- When you take a ticket, assign it to the user who runs the factory and set its status to "In Progress".
- Start branches from `master`. Open PRs against `master`.
- Deliver as a merged PR. Put `Closes #N` in the PR body. When the checks and the review are done, merge the PR with a merge commit. Do not wait for a human.
- After the merge, make sure that the issue is closed and its status is "Done".
- If a ticket needs a human, do not merge. Write the question in a comment on the issue, add the `blocked` label, set the status to "Human needed", and stop work on that ticket.
- Fix each confirmed P0 or P1 finding yourself. If you cannot fix one without a human, the ticket needs a human.
