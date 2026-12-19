# OpenKnowledge plugins for Claude Code, Antigravity and Cursor

OpenKnowledge Cloud hosts your team's knowledge in shared knowledge bases that people and AI agents read and edit together: pages, text and code files, diagrams, images, PDFs and other files, with version history and comments.

This repository holds the OpenKnowledge plugins for Claude Code, Google Antigravity and Cursor. The Antigravity and Cursor plugins connect your agent to the hosted OpenKnowledge MCP server at `https://app.openknowledge.com/mcp`, and you sign in through your browser with your OpenKnowledge account. You never handle an API key.

With the Antigravity or Cursor plugin, your agent can:

- Read, write, move and organize pages and files, and search across a knowledge base.
- Upload images, PDFs, video and other files, and read them back.
- Follow links between pages and find broken ones.
- Read and add comments, and browse or restore version history.
- Use the knowledge base's own skills, saved alongside its content.
- Manage who can access a knowledge base, and share a single page.

Through those plugins, every change the agent makes to pages and files is saved in version history and credited to you, so your team can see what it did and restore an earlier version. Access and sharing changes aren't part of version history, so restoring a version doesn't undo them; change access again to reverse one. Deleted content goes to a trash you can restore from for seven days. Anything deleted for good, including by emptying the trash, can't be brought back. The agent reaches only the knowledge bases your account can access.

## Claude Code

The Claude Code plugin adds only the `openknowledge` discovery skill. It needs the `openknowledge` CLI or a compatible OpenKnowledge MCP connection.

**Install.** Add this repository as a plugin marketplace, then install the plugin:

```text
/plugin marketplace add inkeep/openknowledge-plugins
/plugin install openknowledge@openknowledge-plugins
```

The optional `write-skill` plugin adds `openknowledge-write-skill` for authoring Agent Skills in OpenKnowledge Cloud. It requires the `openknowledge-cloud` CLI or a Cloud MCP connection.

```text
/plugin install write-skill@openknowledge-plugins
```

Added the older `open-knowledge-skills` marketplace? Remove it with `/plugin marketplace remove open-knowledge-skills`. Removing a marketplace also uninstalls every plugin you installed from it, and its starter packs are not in this marketplace. That repository no longer changes; OpenKnowledge v0 apps, the releases that run the `ok` command, still list and install skills from it.

## Google Antigravity

**Install.** Install the Antigravity CLI and make sure `agy` is on your `PATH`, then run:

```bash
agy plugin install https://github.com/inkeep/openknowledge-plugins
```

**Sign in.** In the app, open **Customizations**, then **Installed**, and choose **Authenticate** next to OpenKnowledge. In the CLI, run `/plugin`, expand **openknowledge** under Installed and choose **Sign in**. OpenKnowledge opens in your browser. Sign in, approve access, then paste the code Antigravity shows back into Antigravity.

## Cursor

**Install.** The Cursor editor and the `cursor-agent` CLI load plugins from `~/.cursor/plugins/local`. Clone this repository there, then run **Developer: Reload Window** or restart Cursor:

```bash
git clone https://github.com/inkeep/openknowledge-plugins ~/.cursor/plugins/local/openknowledge
```

On an Enterprise plan, an admin must first turn on **Allow local plugin imports** under **Dashboard**, **Settings**, **Marketplace and plugins**.

**Sign in.** When Cursor asks you to authenticate OpenKnowledge, it opens in your browser. Sign in or create an account and approve access.

## Other AI tools

Copy `skills/openknowledge` from this repository into your tool's personal skills folder. Use the `openknowledge` CLI or a compatible MCP connection. The Antigravity and Cursor plugins already include this skill.

For Cloud only, you can also copy `plugins/openknowledge-write-skill/skills/openknowledge-write-skill` into the same folder.

| Tool | Personal skills folder |
| --- | --- |
| Codex | `~/.agents/skills/` |
| OpenClaw | `~/.agents/skills/` |
| GitHub Copilot CLI | `~/.copilot/skills/` |
| OpenCode | `~/.config/opencode/skills/` |
| Pi | `~/.pi/agent/skills/` |
| LM Studio | `~/.lmstudio/skills/` |
| Hermes | `~/.hermes/skills/` |
| Antigravity | `~/.gemini/config/skills/` |
| Cursor | `~/.cursor/skills/` |

## Try it

- "List the OpenKnowledge knowledge bases I can access."
- "Search our team's knowledge base for what we decided about authentication."
- "Write up what we just figured out as a page in our knowledge base."

## What's in this repository

- `.claude-plugin/marketplace.json`: the Claude Code plugin marketplace.
- `.antigravity-plugin/plugin.json` and `mcp_config.json`: the Antigravity plugin.
- `.cursor-plugin/plugin.json` and `mcp.json`: the Cursor plugin.
- `skills/openknowledge`: the discovery skill for Claude Code, Antigravity and Cursor.
- `plugins/<name>/skills/<skill>`: optional plugins, each listed in the marketplace. `plugins/openknowledge-write-skill` holds the skill for writing Agent Skills.
- `assets/logo.png`: the logo.

For a folder that lives only on your computer, use the `openknowledge` CLI or a local MCP connection. The hosted MCP server cannot read files on your computer.

## Links

[Website](https://openknowledge.com) · [Support](https://github.com/inkeep/openknowledge/issues) · [Privacy Policy](https://openknowledge.com/legal/privacy-policy)
