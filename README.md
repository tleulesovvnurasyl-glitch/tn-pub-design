# tn-pub-design

Claude skill with the design system of **tn pub** (Java learning app): tokens, components, 27-screen catalog, linked Figma UI kit v2.

## Install

In Claude Code:

```
/plugin marketplace add tleulesovvnurasyl-glitch/tn-pub-design
/plugin install tn-pub-design@tn-pub-design
```

Restart Claude Code after installing.

## Use

Ask for any tn pub screen, e.g. "make the quiz question screen as HTML". The skill triggers automatically.

## Update

Edit `skills/tn-pub-design/`, bump `version` in `plugins/tn-pub-design/.claude-plugin/plugin.json`, add a line to `CHANGELOG.md`, commit and push. Without a version bump installed copies do not update.
