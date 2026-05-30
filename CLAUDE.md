# Awesome Claude Skills

A curated community collection of Claude Code skills. Each subdirectory is a standalone skill or skill package that adds specialized capabilities to Claude.

## Repository Structure

```
awesome-claude-skills/
├── README.md                          # Full skill catalog with descriptions
├── CONTRIBUTING.md                    # Submission checklist and PR process
├── .github/                           # PR templates and CI workflows
├── template-skill/                    # Starter template — copy this to create a new skill
│   └── SKILL.md                       # Minimal skill template with required frontmatter
└── <skill-name>/                      # One directory per skill
    ├── SKILL.md                       # Required: skill instructions + YAML frontmatter
    ├── README.md                      # Recommended: usage, screenshots, install guide
    └── [supporting files]             # Scripts, data, assets as needed
```

## Skill Inventory

| Skill | Description |
|-------|-------------|
| `artifacts-builder` | Build and render interactive HTML artifacts |
| `brand-guidelines` | Apply brand voice, tone, and style |
| `canvas-design` | Design workflows for canvas-based tools |
| `changelog-generator` | Auto-generate changelogs from git history |
| `competitive-ads-extractor` | Extract and analyze competitor ad copy |
| `composio-skills` | Skills using Composio tool integrations |
| `connect-apps` | Connect external apps and services |
| `connect-apps-plugin` | Plugin-packaged version of connect-apps |
| `connect` | General connection and integration skill |
| `content-research-writer` | Research-backed long-form content writing |
| `developer-growth-analysis` | Analyze developer communities and growth metrics |
| `document-skills` | Document creation and transformation |
| `domain-name-brainstormer` | Generate and evaluate domain name options |
| `file-organizer` | Organize files by pattern, date, or type |
| `image-enhancer` | Image enhancement and optimization guidance |
| `internal-comms` | Internal communications and announcement drafting |
| `invoice-organizer` | Parse, categorize, and summarize invoices |
| `langsmith-fetch` | Fetch and analyze LangSmith traces |
| `lead-research-assistant` | Research and qualify sales leads |
| `mcp-builder` | Build MCP server configurations |
| `meeting-insights-analyzer` | Extract action items from meeting transcripts |
| `raffle-winner-picker` | Random selection with audit trail |
| `skill-creator` | Generate new SKILL.md files from descriptions |
| `skill-share` | Share and distribute skills across teams |
| `slack-gif-creator` | Create contextual GIF responses for Slack |
| `tailored-resume-generator` | Customize resumes to specific job descriptions |
| `template-skill` | Starter template for creating new skills |
| `theme-factory` | Generate color themes and design tokens |
| `twitter-algorithm-optimizer` | Optimize content for algorithmic reach |
| `video-downloader` | Download and process video content |
| `webapp-testing` | Web application testing workflows |

## SKILL.md Format

Every skill requires a `SKILL.md` with YAML frontmatter:

```yaml
---
name: skill-name-kebab-case
description: Trigger-phrase-rich description. Include symptoms, use cases,
  and exact phrases users would type. This drives skill selection.
version: 1.0.0
---

# Skill Title

[Instructions Claude follows when this skill is invoked]
```

The `description` field is the **primary invocation driver** — write it for discoverability by the AI, not for humans reading the README. Include: the exact task the skill handles, symptoms or situations that indicate it, and key domain vocabulary.

## Adding a New Skill

1. Fork the repository
2. Copy `template-skill/` to `<your-skill-name>/`
3. Edit `SKILL.md` with your skill instructions and rich frontmatter description
4. Add a `README.md` with usage examples and sample output
5. Open a PR — describe: what the skill does, when it is useful, how you tested it

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full checklist.

## Skill Quality Standards

- **One skill per directory** — never bundle unrelated skills
- **Unique names** — check existing skill names before creating; name conflicts will be rejected
- **`name` in frontmatter must match directory name exactly** (kebab-case)
- **Self-contained** — skills must work without undocumented external services
- **Include `README.md`** — skills without documentation are not maintained
- **No hardcoded secrets** — use `.env.template` patterns for API keys; never commit credentials

## Development Workflow

```bash
# Test a skill locally by installing it in Claude Code's skills directory
ln -s /path/to/skill ~/.claude/skills/skill-name

# Then invoke it in a Claude Code session:
/skill-name [your task]
```

## AI Assistant Guidelines

- When adding a skill, search existing skills first to avoid duplication — check both directory names and README descriptions
- The `description` frontmatter is more important than the skill body for invocation — if a skill is not being triggered, the description needs more trigger phrases
- `template-skill/SKILL.md` is the canonical starting point — keep it minimal and well-commented; do not add domain-specific content to it
- Do not modify other contributors' skills in a PR — open a discussion or separate PR for improvements to existing skills
- When generating new `SKILL.md` files, the `name` in frontmatter must exactly match the directory name
- Skills with external API dependencies must document: the API, required env vars, and failure behavior (what happens when the API is unavailable)
