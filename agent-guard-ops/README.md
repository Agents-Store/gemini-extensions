# agent-guard-ops (Gemini CLI extension)

Safety guards for Claude Code, three PreToolUse hooks that ask before the riskiest operations and stay silent on everyday work: irreversible deletion, takeover of the host or of the guards themselves, and secrets leaving the machine. One hook for Bash, one for MCP tools, one for the file tools. Asks and never forbids; a command that only has to be written clearer goes back to the agent without a prompt, and every prompt is explained by the agent in the language the user writes in. The host's own production paths, trusted domains and API hosts are set once in the plugin options, nothing is built into the code.

## Status

Consumer access to the Gemini CLI closed on 2026-06-18; this extension is maintained for **enterprise Gemini Code Assist**, which still runs the Gemini CLI extension format (the consumer-facing successor is Antigravity CLI).

## Install

```bash
gemini extensions install https://github.com/Agents-Store/gemini-extensions
```

The [geminicli.com](https://geminicli.com) gallery — and the `install <url>` form above — only resolve a repository that carries `gemini-extension.json` at its **root**. This extension ships from the `agents-store-gemini-extensions` monorepo, where every plugin lives in its own subdirectory, so it will not appear in the gallery and the command above will not resolve directly. Until that repository is split one-plugin-per-repo, install locally instead:

```bash
git clone https://github.com/Agents-Store/gemini-extensions
gemini extensions link gemini-extensions/agent-guard-ops
```

## Source

Canonical: https://github.com/agents-store/claude-public-plugins/tree/main/plugins/agent-guard-ops
