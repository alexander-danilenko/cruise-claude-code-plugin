# cruise

Claude Code plugin: a lightweight software factory that works through ready tickets unattended. It composes official Anthropic plugins, bundled skills, and native harness features. It owns only orchestration and pacing.

## Principles

- **Official only.** Build on bundled skills, official plugins, and harness features (dynamic workflows, hooks, statusline data). No third-party plugins or runtime dependencies.
- **Intent over names.** Describe each phase by intent ("review the diff and fix findings"), never by skill or command name. Anthropic renames them (`/simplify` became `/code-review` in v2.1.147). Let the model pick the tool.
- **Project-agnostic.** No knowledge of the ticket system, stack, or conventions. The target project's CLAUDE.md is the source of that.
- **The tracker is the log.** Factory state lives in the ticket tracker, not in the session. Claim a ticket (mark it as taken by the factory) before work starts. Every phase is idempotent: if a branch or PR already exists, continue it, never recreate it. Recovery must work after any crash, not only after a usage limit.
- **Do not reimplement the harness.** Claude Code already auto-continues after a usage limit and resumes interrupted workflows. Use that.
- **Pacing is optional and coarse.** Burn rate = `used_percentage / elapsed share of the window`, checked for both `five_hour` and `seven_day` (from statusline `rate_limits`). When either exceeds the target, pause. Pause only between tickets, never inside a ticket or between review lenses: a pause longer than the prompt cache TTL makes the next turn re-read everything at full price.
- **Two human gates.** A ticket enters only when it is ready (spec agreed). Work leaves as a PR for a human to merge. Everything between runs unattended.
- **Review economics.** Load the diff and its context once, fork one reviewer per lens (shared cached prefix, independent findings), then one fresh verifier tries to disprove each finding. Findings contract: file:line, concrete failure scenario, severity; zero findings is a valid result.

## Layout

- `.claude-plugin/marketplace.json` - single-plugin marketplace, so the repo installs with `/plugin marketplace add`.
- `plugins/cruise/` - the plugin root. Keep `CLAUDE.md` out of it (`claude plugin validate` warns, and it does not load as context there).

## Development

- Validate: `claude plugin validate ./plugins/cruise --strict`
- Try locally: `claude --plugin-dir ./plugins/cruise`
- Commits: Conventional Commits (`feat:`, `fix:`, `chore:`).
- Code, comments, and docs in English.
