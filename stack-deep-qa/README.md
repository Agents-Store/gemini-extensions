# stack-deep-qa (Gemini CLI extension)

Deep autonomous QA and security testing of an application: web, Android, APIs and security, iOS (simulator when a Mac is available, static otherwise), MCP servers, command-line and terminal programs, and Telegram bots (their offline layers, with Mini Apps). Derives user flows from the code and the live interface, runs them as a user would, tests security inside a human-written scope, and leaves plain regression tests behind. Heavy work runs in a remote session on a leased Docker host. Open-source engines; every action above observing is checked, rate-limited and logged by a stdlib guard.

## Status

Consumer access to the Gemini CLI closed on 2026-06-18; this extension is maintained for **enterprise Gemini Code Assist**, which still runs the Gemini CLI extension format (the consumer-facing successor is Antigravity CLI).

## Install

```bash
gemini extensions install https://github.com/Agents-Store/gemini-extensions
```

The [geminicli.com](https://geminicli.com) gallery — and the `install <url>` form above — only resolve a repository that carries `gemini-extension.json` at its **root**. This extension ships from the `agents-store-gemini-extensions` monorepo, where every plugin lives in its own subdirectory, so it will not appear in the gallery and the command above will not resolve directly. Until that repository is split one-plugin-per-repo, install locally instead:

```bash
git clone https://github.com/Agents-Store/gemini-extensions
gemini extensions link gemini-extensions/stack-deep-qa
```

## Source

Canonical: https://github.com/agents-store/claude-public-plugins/tree/main/plugins/stack-deep-qa
