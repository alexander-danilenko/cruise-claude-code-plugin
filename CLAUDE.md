# cruise

Claude Code plugin: a lightweight software factory that works through ready tickets unattended. It composes official Anthropic plugins, bundled skills, and native harness features. It owns only orchestration and pacing.

## Values

These govern every change to the plugin. When a change conflicts with one of them, the value wins.

- **Keep public contracts stable.** Skill and workflow names, arguments, `userConfig` keys, and documented behavior are contracts with users. Do not change or remove them without a real need. When a break is necessary, bump the major version and state the migration in the release notes.
- **Official dependencies only.** Depend only on official Anthropic plugins, bundled skills, and native Claude Code features. No third-party plugins, MCP servers, or runtime packages.
- **Minimalism.** The smallest change that does the job. Fewer instructions, fewer files, fewer options. Every line in a skill costs context in every run: if the model already does the right thing without it, delete it.
- **Git-flow agnostic.** Work with any branching model, branch naming, commit message format, and merge strategy. Never prescribe one. Follow what the project already does, as stated in its CLAUDE.md or visible in its history.
- **Ticket-system agnostic.** Work with any tracker, from Jira and GitHub Projects to a folder of Markdown files the user edits by hand. Do not prescribe its structure. Use only concepts that every tracker has (see Ticket vocabulary) and let the model map them to the project's tracker.
- **Orchestrator, not dictator.** The plugin takes control of the execution loop, not of the project. Skills require nothing from the user: no ticket template, no spec format, no labels, no folder layout. Anything project-specific is inferred from the harness and the project's own instructions, or left to the model. If a skill needs to say "the ticket must have X", the design is wrong.

## Ticket vocabulary

Skills talk about tickets only in these terms. Never name a specific tracker, field, status value, or label.

- **Ticket** - a unit of work. **Sub-ticket** - a ticket that is part of a bigger one.
- **Status** - where a ticket is in its lifecycle. Read the project's own statuses; do not assume names like "To Do" or "Done".
- **Reference** - a link from a ticket to anything else (spec, PR, commit, another ticket).
- **Dependency** - a ticket that must be finished before another can start. **Blocker** - anything that stops a ticket now.

## Design principles

- **Intent over names.** Describe each phase by intent ("review the diff and fix findings"), never by skill or command name. Anthropic renames them (`/simplify` became `/code-review` in v2.1.147). Let the model pick the tool.
- **The tracker is the log.** Factory state lives in the tracker, not in the session. Mark a ticket as taken by the factory before work starts, using whatever the tracker offers. Every phase is idempotent: if work for the ticket already exists (branch, commit, PR, partial result), continue it, never recreate it. Recovery must work after any crash, not only after a usage limit.
- **Do not reimplement the harness.** Claude Code already auto-continues after a usage limit and resumes interrupted workflows. Use that.
- **Pacing is optional and coarse.** Burn rate = `used_percentage / elapsed share of the window`, checked for both `five_hour` and `seven_day` (from statusline `rate_limits`). When either exceeds the target, pause. Pause only between tickets, never inside a ticket or between review lenses: a pause longer than the prompt cache TTL makes the next turn re-read everything at full price.
- **Two human gates.** A ticket enters when the project considers it ready to start. Work leaves in the form the project uses for review. Everything between runs unattended.
- **Review economics.** Load the diff and its context once, fork one reviewer per lens (shared cached prefix, independent findings), then one fresh verifier tries to disprove each finding. Findings contract: file:line, concrete failure scenario, severity; zero findings is a valid result.

## Layout

- `.claude-plugin/marketplace.json` - single-plugin marketplace, so the repo installs with `/plugin marketplace add`.
- `plugins/cruise/` - the plugin root. Keep `CLAUDE.md` out of it (`claude plugin validate` warns, and it does not load as context there).

## Development

These rules apply to this repository only, not to projects the plugin runs on.

- Validate: `claude plugin validate ./plugins/cruise --strict`
- Try locally: `claude --plugin-dir ./plugins/cruise`
- Commits: Conventional Commits (`feat:`, `fix:`, `chore:`).
- Code, comments, and docs in English.
