# skillhub-ops

> Operate a SkillHub skills registry with the agents-store CLI: publish a skill from any project folder through the skills repository, keep every project in sync with the library, add a library skill to a project, give a person a read-only key, and check what is installed and what can be updated.

Canonical source: https://github.com/agents-store/claude-public-plugins/tree/main/plugins/skillhub-ops

## Skills

- **examples** — Worked walkthroughs of the skillhub-ops plugin with demo data: first setup of a machine, publishing a skill to the shared shelf, improving a skill once and updating it in every project, and handling a client-name refusal or a local-changes conflict. Use when the user asks for "an example of publishing a skill", "show me how the skill library works step by step", "walk me through the sync", or «покажи пример, как залить skill в библиотеку», «пример обновления skill во всех проектах».

- **skillhub-library** — Operate a SkillHub skills registry with the agents-store CLI: publish a skill from any project folder, keep every project in sync with the library, add a library skill to a project, pin a version, give a person a read-only key, and check what is installed and what can be updated. Use when the user asks to "publish this skill", "push the skill to the library", "update the skill in all projects", "add a skill from the library", "which skills are installed", "give a colleague a key to the library", "what is on the shared shelf", "pin a skill version", or mentions a shelf, the skills repository or agents-store. Russian examples: «залей skill», «залей skill в библиотеку», «обнови skill во всех проектах», «полка», «ключ библиотеки», «добавь skill из библиотеки в проект».


## Commands

- `/add` — Add a library skill to a project - writes the entry into .agents-store-skills.json (sorted, unique) and runs the sync
- `/publish` — Publish a skill folder to a shelf of the skills registry through the skills repository (a signed git commit and push), with a client-name guard and a rebase on a rejected push
- `/setup` — Set up this machine for a SkillHub registry - check node, npm and the agents-store CLI, write the machine config, report the signing key of the publish, explain how to store a key, and run whoami
- `/status` — Read-only report of a project's library skills - config, who the key belongs to, installed versions, available updates, local changes and unlisted library skills
- `/sync` — Install and update the library skills a project lists in .agents-store-skills.json, showing what each update changes; the project's own skills are never touched
