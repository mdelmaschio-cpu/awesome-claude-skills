# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

**awesome-claude-skills** is a curated collection of 1000+ production-ready skills for Claude Code, Codex, Cursor, Gemini CLI, Antigravity, and Windsurf. It includes a `connect-apps-plugin` that connects Claude to 500+ external apps via Composio. The repository mixes curated links (in README.md) with local skill directories and a large `composio-skills/` library (835+ subdirectories).

## Repository Layout

```
awesome-claude-skills/
├── connect-apps-plugin/          # Composio integration plugin (auto-connects 500+ apps)
├── composio-skills/              # 835+ Composio-generated skill directories
├── connect-apps/                 # Additional connect-apps configuration
├── connect/                      # Connection utilities
│
│   # Standalone skill directories (each has SKILL.md):
├── artifacts-builder/
├── brand-guidelines/
├── canvas-design/
├── changelog-generator/
├── competitive-ads-extractor/
├── content-research-writer/
├── developer-growth-analysis/
├── document-skills/
├── domain-name-brainstormer/
├── file-organizer/
├── image-enhancer/
├── internal-comms/
├── invoice-organizer/
├── langsmith-fetch/
├── lead-research-assistant/
├── mcp-builder/
├── meeting-insights-analyzer/
├── raffle-winner-picker/
├── skill-creator/
├── skill-share/
├── slack-gif-creator/
├── tailored-resume-builder/
├── template-skill/               # Reference template for new skills
├── theme-factory/
├── twitter-algorithm-optimizer/
├── video-downloader/
├── webapp-testing/
│
├── CONTRIBUTING.md
├── README.md                     # Master index (curated list + install guide)
└── LICENSE                       # Apache-2.0
```

## Skill Format

Every skill follows this structure:

```
skill-name/
├── SKILL.md           # Required: YAML frontmatter + skill instructions
├── scripts/           # Optional: Python/Bash tools
├── references/        # Optional: reference docs
└── assets/            # Optional: templates
```

**SKILL.md frontmatter:**
```yaml
---
name: Human-Readable Skill Name
description: One-line summary. Use when [trigger situation].
---
```

Skills load progressively: agents see only `name` + `description` at session start (~100 tokens). The full body loads on demand. Keep frontmatter tight.

## connect-apps-plugin

The flagship plugin that connects Claude to 500+ apps (Gmail, Slack, GitHub, Jira, Notion, Linear, etc.) via Composio:

```bash
# Install
claude --plugin-dir ./connect-apps-plugin

# Setup (requires Composio API key from dashboard.composio.dev)
/connect-apps:setup
```

Composio handles auth; no individual API keys needed per app.

## Skill Categories (in README.md)

| Category | Description |
|----------|-------------|
| Document Processing | docx, pdf, pptx, xlsx handling |
| Development & Code Tools | AWS, changelogs, building blogs |
| Data & Analysis | CSV summarizer, deep research, PostgreSQL, recursive research |
| Business & Marketing | Brand guidelines, competitive analysis, domain brainstorming |
| Communication & Writing | Article extraction, content writing, brainstorming |
| Creative & Media | Design analysis, canvas art, image generation |

## Key Conventions

### Adding a New Skill

1. Create `skill-name/SKILL.md` with frontmatter (`name`, `description`)
2. Keep `description` to one line; it must work as a standalone trigger phrase
3. Add optional `scripts/`, `references/`, `assets/` subdirectories as needed
4. Update `README.md` under the appropriate category section
5. Use `template-skill/` as a starting point for new skills

### Adding to composio-skills/

The `composio-skills/` directory is generated from the Composio SDK — do not hand-edit individual files here. Update via Composio tooling or bulk re-generation.

### README Structure

The README is the primary discovery surface. When adding a curated skill from an external repo:

```markdown
- [skill-name](URL) - One-line description. *By [@author](URL)*
```

Rules:
- One line per skill
- Always link to the source repo
- Attribute the author
- Use the matching category section

### connect-apps-plugin Editing

The plugin lives in `connect-apps-plugin/` with its own `.claude-plugin/plugin.json`. When adding new app integrations, update the manifest and the `/connect-apps:setup` skill.

## License

Apache-2.0. Only link to or include skills with compatible (MIT, Apache-2.0, or similar permissive) licenses. Attribution is required for derived skills.
