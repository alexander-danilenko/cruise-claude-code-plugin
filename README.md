# cruise

A lightweight software factory for [Claude Code](https://code.claude.com). It takes ready tickets and drives each one through plan, implement, review, and PR without supervision, at a token pace you choose.

cruise owns only orchestration and pacing. Everything else comes from official Anthropic plugins and native Claude Code features, so it improves when they do.

> Status: early scaffold, nothing to run yet.

## Install

```text
/plugin marketplace add alexander-danilenko/cruise-claude-code-plugin
/plugin install cruise@cruise
```

## License

MIT
