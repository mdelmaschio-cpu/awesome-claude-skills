# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

A curated "awesome list" of 1000+ production-ready Claude Skills and Plugins, maintained by Composio. Covers skills for Claude.ai, Claude Code, and cross-platform AI coding agents (Codex, Cursor, Gemini CLI, Windsurf, Antigravity, etc.).

## Structure

The repository is primarily documentation:

```
awesome-claude-skills/
├── README.md                   # The curated list — main content, organized by category
├── CONTRIBUTING.md             # Submission guidelines and quality standards
└── <skill-folders>/            # Featured skills installable directly (e.g., artifacts-builder/,
                                #   connect/, brand-guidelines/, etc.)
```

Each skill folder is a self-contained skill package with its own `SKILL.md` and is also listed in `README.md`. There is no build system.

## What Skills Are

Skills are folder-based instruction packages:
- Required: `SKILL.md` with YAML frontmatter (`name`, `description`) and Markdown instructions
- Optional: `scripts/`, `templates/`, `resources/` subdirectories
- Skills load lazily — the agent sees only name + description (~100 tokens) at session start; the full body loads only when the skill is relevant to the task
- Skills ≠ MCP servers (MCP handles system connections) ≠ tools (tools are callable functions). Skills define workflow behavior.

## README Categories

`README.md` is organized by: Document Processing · Development & Code Tools · Data & Analysis · Business & Marketing · Communication & Writing · Creative & Media · Productivity & Organization · Collaboration & Project Management · Security & Systems · App Automation via Composio

The App Automation section lists 78+ pre-built workflow skills for SaaS apps via Composio's Rube MCP. These use real tool slugs from Composio's API and are updated as the API evolves.

## Contributing a New Listing

1. Ensure the skill is based on a real, tested use case
2. Check for duplicates in `README.md` before adding
3. Test across Claude.ai, Claude Code, and the API
4. Submit a PR adding a single line in the correct category section:

```markdown
- [Skill Name](URL) - One sentence: what it does and when to use it. *By [@author](author-url)*
```

For skills hosted in this repo (folders at root), include a `SKILL.md` with standard frontmatter:

```yaml
---
name: skill-name
description: When to activate this skill and what it does.
---
```

## Composio-Maintained Skills

The `connect/` directory and all automation skills (Slack, GitHub, Gmail, Jira, etc.) are maintained by Composio. These depend on Composio's Rube MCP for auth and API access — a free key is required from `dashboard.composio.dev`. Do not modify these skills' tool slugs or auth flows without verifying against the live Composio API.
