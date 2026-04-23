# userconfig-probe

Minimal Claude Code plugin to diagnose the userConfig prompt/substitution bug
tracked in anthropics/claude-code#39455 and #39827.

## What it tests

Two `userConfig` fields, both with the full documented schema (`type`, `title`,
`description`, `sensitive`):

- `greeting` — non-sensitive, expected to substitute into slash-command bodies
- `api_token` — sensitive, expected to be stored in keychain and NOT substitute
  into non-MCP content

A single slash command `/userconfig-probe:echo` that renders both placeholders.
Whether they substitute tells us which surfaces are wired up correctly.

## Install

From this directory (move it somewhere stable on your machine first, e.g.
`~/src/userconfig-probe`):

```
/plugin marketplace add ~/src/userconfig-probe
/plugin install userconfig-probe@userconfig-probe
```

Questions to answer:

1. Did Claude Code prompt for `greeting` and `api_token` during install?
2. After install, does `/plugin` show a "Configure options" entry for the
   plugin?
3. Run `/userconfig-probe:echo` — do the placeholders get substituted?
4. Edit `~/.claude/settings.json` and add:
   ```json
   "pluginConfigs": {
     "userconfig-probe": { "greeting": "hello world" }
   }
   ```
   Restart Claude Code and rerun the command. Does `greeting` substitute now?

Answers to #1-#4 pin down exactly which userConfig surfaces work on your
build.
