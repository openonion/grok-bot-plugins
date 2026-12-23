# OpenOnion plugins for Grok Bot and Cursor

These skills guide an agent through the local [ConnectOnion CLI](https://github.com/openonion/connectonion). Install only the plugins you need. They contain instructions and metadata and require a terminal on the machine that holds your data.

| Plugin | Skills | Try asking |
| --- | --- | --- |
| [ConnectOnion](plugins/connectonion/skills/) | `connectonion`, `co-wechat` | “Check my installation without making changes.” or “Find the delivery date in my WeChat chat with Lin.” |
| [REM](plugins/rem/skills/rem/SKILL.md) (experimental) | `rem` | “What did we decide about the launch? Cite my existing REM pages.” |
| [Handoff](plugins/handoff/skills/handoff/SKILL.md) (experimental) | `handoff` | “Preview this session for Alex and stop before sending.” |

## Install the plugins

Start with a local checkout of [openonion/grok-bot-plugins](https://github.com/openonion/grok-bot-plugins). The [xAI catalog](.grok-plugin/marketplace.json) points to the three local plugin folders. You can use them before any public directory listing.

### Grok Bot

For the [Grok Build terminal](https://docs.grok.com/build/features/skills-plugins-marketplaces), copy the desired plugin directories from `plugins/` into the target project's `.grok/plugins/`, including hidden files. For example, the REM manifest should land at `.grok/plugins/rem/.grok-plugin/plugin.json`. Start a new session in that project.

### Cursor

The [Cursor marketplace manifest](.cursor-plugin/marketplace.json) lists all three plugins. Each plugin has its own `.cursor-plugin/plugin.json` and uses the same `skills/` directory as Grok Bot.

For manual installation, use [project skills](https://docs.grok.com/build/agents-window/skills). Copy the individual folders inside each selected plugin's `skills/` into the target project's `.cursor/skills/`. For example, copy `plugins/connectonion/skills/co-wechat/` to `.cursor/skills/co-wechat/`. Keep each `SKILL.md` in its own folder. Open the project and choose the skill from the slash menu or ask a question below.

## Check the local CLI

Use the same Python environment as the agent. The 1.9.8a26 preview declares Python 3.10+. Use Python 3.11+ for the current source tree.

```sh
pip install connectonion
co --version
co doctor
co commands
```

The last two commands diagnose the installation and list available commands. Check the installed version for experimental features. Installing a plugin alone starts no collection.

## Choose what to enable

- **Setup** — `co init` sets up the machine identity, links bundled skills into Claude Code and Codex, starts the background Host and builds the first REM notebook. It can read sessions and connected mailboxes, include future mailboxes and schedule upkeep without prompting. Use `co init --no-rem` to skip REM setup or `co init --no-rem --no-host` to skip both services. Use `co init ./` for the current project.
- **WeChat** — Read only your own WeChat for Mac history on macOS. Nothing is sent through WeChat. Missing local history or database access can leave gaps.
- **REM** — Inspect existing pages first. Collection requires consent. Pages stay local, but configured models may process source material.
- **Handoff** — A draft can include the full session and code. Remove secrets and approve the exact text and recipient before sending.

[Documentation](https://docs.connectonion.com) · [REM](https://rem.openonion.ai) · [Handoff](https://handoff.openonion.ai) · [MIT license](LICENSE)

Other editions · [Codex](https://github.com/openonion/codex-plugins) · [Claude Code](https://github.com/openonion/claude-plugins)
