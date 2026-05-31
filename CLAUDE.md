# CLAUDE.md — awesome-claude-skills

This file provides guidance to AI assistants working in this repository.

## Project Overview

**Awesome Claude Skills** is a curated list of 1,000+ production-ready Claude skills and plugins, maintained by Composio. It covers skills for document processing, development, data analysis, business operations, marketing, creativity, productivity, and app automation (via Composio's 500+ app integrations). The list is designed to work with Claude Code, Claude.ai, OpenAI Codex, Cursor, Gemini CLI, Antigravity, and Windsurf.

- **No build step** — pure Markdown curation + skill directories
- **License**: Apache-2.0

## Repository Layout

```
awesome-claude-skills/
├── README.md                         # Master curated list
├── CONTRIBUTING.md
│
├── composio-skills/                  # Skills using Composio app automation
│   └── <app>-automation/             # One directory per app (500+ apps)
│       └── SKILL.md
│
├── connect/                          # Composio connection guides
├── connect-apps/                     # App-specific connection docs
├── connect-apps-plugin/              # Plugin for 500-app connectivity
│   └── (Claude Code plugin manifest)
│
├── template-skill/                   # Minimal reference skill for contributors
│   └── SKILL.md
│
├── skill-creator/                    # Skill for creating new skills
│   └── SKILL.md
│   └── scripts/
│
├── skill-share/                      # Skill for sharing/publishing skills
│
├── <skill-category>/                 # Individual skill packages
│   ├── artifacts-builder/
│   ├── brand-guidelines/
│   ├── canvas-design/
│   ├── changelog-generator/
│   ├── competitive-ads-extractor/
│   ├── content-research-writer/
│   ├── developer-growth-analysis/
│   ├── document-skills/
│   ├── domain-name-brainstormer/
│   ├── file-organizer/
│   ├── image-enhancer/
│   ├── internal-comms/
│   ├── invoice-organizer/
│   ├── langsmith-fetch/
│   ├── lead-research-assistant/
│   ├── mcp-builder/
│   ├── meeting-insights-analyzer/
│   ├── raffle-winner-picker/
│   ├── slack-gif-creator/
│   ├── tailored-resume-generator/
│   ├── theme-factory/
│   └── twitter-algorithm-optimizer/
│
└── video-downloader/
```

## What Are Claude Skills?

Skills are reusable instruction packages installed in the AI tool's skills directory. Each skill is a folder with a `SKILL.md` file (YAML frontmatter + Markdown body) and optional `scripts/`, `references/`, and `assets/`.

```
<skill-name>/
└── SKILL.md          # Required: frontmatter (name, description) + body
    scripts/          # Optional: Python/shell helpers
    references/       # Optional: reference documents loaded on demand
    assets/           # Optional: images, data files
```

Skills load progressively: the AI sees only `name` + `description` (~100 tokens) at session start; the full body loads only when the skill is relevant to the current task.

### Installation Paths

| Tool | Project path | Global path |
|------|-------------|-------------|
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Gemini CLI | `.gemini/skills/` | `~/.gemini/skills/` |
| Cursor | `.cursor/skills/` | `~/.cursor/skills/` |
| Codex | `.agents/skills/` | `~/.agents/skills/` |
| Windsurf | `.windsurf/skills/` | `~/.codeium/windsurf/skills/` |
| Antigravity | `.agent/skills/` | `~/.gemini/antigravity/skills/` |

## Composio Integration

The `connect-apps-plugin` connects Claude to 500+ apps using Composio as the integration layer (auth, API calls, webhooks). To activate:

```bash
claude --plugin-dir ./connect-apps-plugin
# Then: /connect-apps:setup
# Paste your Composio API key
```

Each `composio-skills/<app>-automation/SKILL.md` describes how Claude should use that app's Composio integration.

## Contributing a New Skill

1. Create a directory: `<skill-name>/SKILL.md`
2. Write YAML frontmatter:
   ```yaml
   ---
   name: skill-name-in-kebab-case
   description: Trigger-phrase-rich description. Include specific situations, user phrases, and symptoms that should invoke this skill.
   version: 1.0.0
   ---
   ```
3. Write the skill body (under 500 lines)
4. Add the skill to the appropriate section in `README.md`
5. Open a PR — describe what it does, when it's useful, and what makes it non-obvious

### Description Quality

The `description` field is the primary invocation mechanism — write it for **machine retrieval**, not for humans:

- **Include trigger phrases**: exact user queries and symptoms that should activate the skill
- **Be specific**: "PostgreSQL migration rollback" beats "database management"
- **Active verb first**: "Generate X" or "Analyze Y" over "X generation"

### Adding a Composio App Skill

1. Check if the app already exists under `composio-skills/`
2. If not, copy `template-skill/SKILL.md` to `composio-skills/<app-name>-automation/SKILL.md`
3. The skill body should describe: how to authenticate via Composio, available actions, and common use cases
4. Add to `README.md` in the "App Automation via Composio" section

## Key Conventions

- **One skill per directory** — never bundle multiple independent skills in one folder
- **Kebab-case everywhere** — directory names and `name` frontmatter must match exactly
- **Progressive disclosure** — top-level `description` ≤ 100 tokens; body ≤ 500 lines; load large references on demand
- **No absolute paths** — use `$HOME` or relative paths in scripts; never hardcode machine-specific paths
- **Scoped tools** — declare only the tools the skill actually needs; avoid `"tools": ["*"]`
- **README parity** — every skill directory must have a corresponding entry in `README.md`
