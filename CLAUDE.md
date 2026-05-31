# Awesome Claude Skills — Codebase Guide

This file documents the repository structure, conventions, and workflows for AI assistants working in this codebase.

## Project Overview

Awesome Claude Skills is a curated, community-maintained collection of 1000+ production-ready Claude Skills and Plugins. Skills are reusable instruction packages that extend Claude's capabilities across Claude.ai, Claude Code, the Claude API, and third-party coding agents (Codex, Cursor, Gemini CLI, Windsurf, Antigravity).

The repository is maintained by [Composio](https://composio.dev) and licensed under Apache 2.0. It also ships a **connect-apps** plugin that lets Claude take real actions (send email, create issues, post to Slack) across 500+ SaaS apps using the Composio MCP backend.

## What Is a Claude Skill?

A Claude Skill is a folder containing a `SKILL.md` file with YAML frontmatter plus Markdown instructions. Skills are **not** MCP servers and **not** tools:

- **MCP** — defines how an agent connects to external systems (auth, transport, tool discovery).
- **Tools** — individual functions an agent invokes.
- **Skills** — define the workflow (what to do, in what order, with what guardrails) once connections and tools are available.

Skills load progressively: at session start the agent sees only the skill name and description (~100 tokens). The full `SKILL.md` body (typically < 5,000 tokens) loads only when the skill is deemed relevant. Auxiliary files in `scripts/` and `references/` load on demand. This architecture lets a single agent host hundreds of skills without bloating the context window.

Anthropics introduced the format in October 2025 and released it as an open standard in December 2025.

## Repository Structure

```
awesome-claude-skills/
├── README.md                  # Primary index — skill catalog by category
├── CONTRIBUTING.md            # Contribution guidelines and PR process
├── .github/                   # GitHub Actions, PR templates
│
├── template-skill/            # Minimal starter template
│   └── SKILL.md
│
├── connect/                   # Docs: how to connect Claude to 500+ apps
├── connect-apps/              # Composio connect-apps skill
├── connect-apps-plugin/       # Claude Code plugin for connect-apps
├── composio-skills/           # Composio-backed SaaS automation skills
│
├── skill-creator/             # Meta-skill: guides building new skills
│   ├── SKILL.md
│   ├── LICENSE.txt
│   └── scripts/
│
└── <skill-name>/              # Individual skill directories (100+ total)
    ├── SKILL.md               # Required
    ├── scripts/               # Optional helper scripts
    ├── templates/             # Optional document templates
    └── resources/             # Optional reference files
```

### Key Skill Directories

| Directory | Purpose |
|---|---|
| `artifacts-builder/` | Create multi-component HTML artifacts (React, Tailwind, shadcn/ui) |
| `brand-guidelines/` | Apply Anthropic brand colors/typography to artifacts |
| `canvas-design/` | Generate PNG/PDF visual art |
| `changelog-generator/` | Turn git commits into user-facing release notes |
| `competitive-ads-extractor/` | Analyze competitors' ad library |
| `content-research-writer/` | Research-backed content with citations |
| `document-skills/` | Word, PDF, Excel, PowerPoint manipulation |
| `domain-name-brainstormer/` | Generate and check domain availability |
| `file-organizer/` | Intelligent file/folder organization |
| `image-enhancer/` | Improve screenshot/image quality |
| `internal-comms/` | Write 3P updates, newsletters, FAQs |
| `invoice-organizer/` | Parse and rename invoices for tax prep |
| `langsmith-fetch/` | Fetch and analyze LangSmith execution traces |
| `lead-research-assistant/` | Identify and qualify sales leads |
| `mcp-builder/` | Guide creation of MCP servers |
| `meeting-insights-analyzer/` | Analyze meeting transcripts for patterns |
| `raffle-winner-picker/` | Cryptographically secure winner selection |
| `skill-creator/` | Meta-skill for authoring new skills |
| `skill-share/` | Share skills across sessions |
| `slack-gif-creator/` | Create Slack-optimized animated GIFs |
| `tailored-resume-generator/` | Resume tailoring from job descriptions |
| `template-skill/` | Minimal starter template |
| `theme-factory/` | Apply font/color themes to artifacts |
| `twitter-algorithm-optimizer/` | Optimize tweets for reach |
| `video-downloader/` | Download videos for offline use |
| `webapp-testing/` | Playwright-based frontend testing |

## Skill File Format

Every skill **must** have a `SKILL.md` at the root of its directory. The format is:

```markdown
---
name: skill-name
description: One-sentence description of what this skill does and when to use it.
---

# Skill Name

Detailed description of the skill's purpose and capabilities.

## When to Use This Skill

- Use case 1
- Use case 2
- Use case 3

## What This Skill Does

1. **Capability 1**: Description
2. **Capability 2**: Description

## How to Use

### Basic Usage

```
Simple example prompt
```

## Example

**User**: "Example prompt"

**Output**:
```
Show what the skill produces
```

## Tips

- Tip 1
- Tip 2
```

### YAML Frontmatter Fields

| Field | Required | Description |
|---|---|---|
| `name` | Yes | Kebab-case identifier matching the folder name |
| `description` | Yes | One sentence shown during lazy-loading (keep it tight; ~100 tokens budget per skill) |

### Optional Subdirectories

- `scripts/` — helper scripts the skill can invoke (bash, Python, etc.)
- `templates/` — document templates referenced by the skill
- `resources/` — reference material loaded on demand

## How to Use Skills

### In Claude.ai

1. Click the skill icon (puzzle piece) in the chat interface.
2. Add skills from the marketplace or upload a custom skill folder.
3. Claude automatically activates relevant skills based on the task.

### In Claude Code

```bash
mkdir -p ~/.config/claude-code/skills/
cp -r skill-name ~/.config/claude-code/skills/
claude
```

The skill loads automatically and activates when relevant to the current task.

### Via the Claude API

```python
import anthropic

client = anthropic.Anthropic(api_key="your-api-key")

response = client.messages.create(
    model="claude-opus-4-5",
    skills=["skill-id-here"],
    messages=[{"role": "user", "content": "Your prompt"}]
)
```

### Using the connect-apps Plugin

```bash
# Install the plugin
claude --plugin-dir ./connect-apps-plugin

# Run setup (paste Composio API key when prompted)
/connect-apps:setup

# Restart and use
claude
```

## How to Add / Contribute a New Skill

### Requirements

All contributed skills must:

1. Solve a **real problem** — based on actual usage, not theoretical scenarios.
2. Be **well-documented** — include clear instructions, examples, and use cases.
3. Be **accessible** — written for non-technical users when possible.
4. Include **examples** — practical, real-world usage.
5. Be **tested** — verified to work on Claude.ai, Claude Code, and/or the API.
6. Be **safe** — confirm before destructive operations.
7. Be **portable** — work across Claude platforms when applicable.

### Step-by-Step

1. Fork the repository.
2. Create a branch: `git checkout -b add-skill-name`
3. Create `skill-name/SKILL.md` using the template above.
4. Add optional `scripts/`, `templates/`, `resources/` subdirectories as needed.
5. Add a one-line entry to `README.md` in the appropriate category, in alphabetical order:
   ```markdown
   - [Skill Name](./skill-name/) - One-sentence description.
   ```
6. Commit: `git commit -m "Add [Skill Name] skill"`
7. Open a Pull Request with title `Add [Skill Name] skill`.

### PR Description Should Include

- What problem the skill solves
- Who uses this workflow
- Attribution/inspiration source
- Example of how it is used

### Attribution

When a skill is based on someone else's workflow:

```markdown
**Inspired by:** [Person Name]'s workflow
```

or

```markdown
**Credit:** Based on [Company/Team]'s process
```

## Skill Categories in README

| Category | Description |
|---|---|
| Document Processing | Word, PDF, spreadsheet, slide manipulation |
| Development & Code Tools | Coding workflows, testing, MCP servers |
| Data & Analysis | CSV, databases, research |
| Business & Marketing | Leads, ads, brand, domain names |
| Communication & Writing | Content, emails, meeting analysis |
| Creative & Media | Images, video, GIFs, design |
| Productivity & Organization | Files, invoices, scheduling |
| Collaboration & Project Management | Git, Google Workspace, wikis |
| Security & Systems | Forensics, threat hunting |
| App Automation via Composio | 78 SaaS automation skills |

## Development Conventions

- **Folder names**: lowercase, hyphen-separated (e.g., `meeting-insights-analyzer`).
- **Skill names in frontmatter**: must match the folder name exactly.
- **README entries**: no emojis, consistent punctuation, alphabetical within category.
- **Description field**: one sentence, plain English, under ~100 tokens. This is what the agent sees before loading the full skill.
- **Instructions in SKILL.md**: write for Claude, not for end users. Assume the reader is an AI agent executing the skill.
- **Do not add binary files** to skill directories unless absolutely required.
- **License**: individual skills may carry their own license; always include a `LICENSE.txt` if the skill diverges from Apache 2.0.
- **Safety**: if a skill can perform destructive operations (file deletion, sending email, publishing), it must include an explicit confirmation step.

## Resources

- [Claude Skills Overview](https://www.anthropic.com/news/skills) — official announcement
- [Skills User Guide](https://support.claude.com/en/articles/12512180-using-skills-in-claude)
- [Creating Custom Skills](https://support.claude.com/en/articles/12512198-creating-custom-skills)
- [Skills API Documentation](https://docs.claude.com/en/api/skills-guide)
- [Anthropic Skills Repository](https://github.com/anthropics/skills) — official example skills
- [Composio Dashboard](https://dashboard.composio.dev) — API keys for connect-apps
- [Community Discord](https://discord.com/invite/composio)
