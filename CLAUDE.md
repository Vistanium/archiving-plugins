# archiving-plugins

The Archivi.ng plugin for Claude Code, Codex, Antigravity and Gemini CLI: four research skills plus the connection to the archive's MCP server. There is no runtime, only JSON manifests and `skills/*/SKILL.md`. The README maps which file serves which assistant.

## This repository is public

Everything here is published, including commit history. Keep it to what a stranger installing the plugin should see: no internal hostnames, private repository names, people's names, account details or notes about internal work. Commit under a GitHub noreply email address. There are no GitHub Actions in this repo, and we're keeping it that way.

## Changing the plugin

- Install the hook per the README. `scripts/check-plugin.sh` skips each assistant's validator quietly when that CLI isn't installed, so a passing commit doesn't mean all three validators ran.
- A rename or new field usually touches every manifest. The MCP server is called `archive` in the plugin manifests and `archivi-ng` in the direct-connect commands in the README; keep each set consistent.
- Skills describe the order to use the archive tools in, and leave how search works to the server's own instructions. Keep them as short as the existing ones.

## Evals

- `evals/` holds one case per skill with a stand-in archive (`evals/mocks/archive/`). `_tools.json` copies the live server's tool list, and each case's `mocks/archive/_server.md` mirrors its instructions. When the server's tools or instructions change, update both and any skill that relies on them.
- Run the suite (command in the README) when a skill or mock changes, not on every edit: each run costs Claude usage.
