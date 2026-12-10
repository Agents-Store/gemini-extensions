# remote-browser-ops (Gemini CLI extension)

A throwaway Chrome for an agent on a remote Linux server. A person signs in to it through a password-protected screen link (a quick tunnel), then the agent or a subagent drives the signed-in browser over CDP with short, predictable commands, and removes everything at the end. For consoles that only a person can sign in to: store consoles, cloud consoles, SaaS admin panels.

## Status

Consumer access to the Gemini CLI closed on 2026-06-18; this extension is maintained for **enterprise Gemini Code Assist**, which still runs the Gemini CLI extension format (the consumer-facing successor is Antigravity CLI).

## Install

```bash
gemini extensions install https://github.com/Agents-Store/gemini-extensions
```

The [geminicli.com](https://geminicli.com) gallery — and the `install <url>` form above — only resolve a repository that carries `gemini-extension.json` at its **root**. This extension ships from the `agents-store-gemini-extensions` monorepo, where every plugin lives in its own subdirectory, so it will not appear in the gallery and the command above will not resolve directly. Until that repository is split one-plugin-per-repo, install locally instead:

```bash
git clone https://github.com/Agents-Store/gemini-extensions
gemini extensions link gemini-extensions/remote-browser-ops
```

## Source

Canonical: https://github.com/agents-store/claude-public-plugins/tree/main/plugins/remote-browser-ops
