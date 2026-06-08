# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

A curated collection of 1000+ production-ready Claude Skills and Plugins. Skills are modular instruction packages — Markdown-based "onboarding guides" — that extend Claude with specialized knowledge, workflows, and tool integrations. The repository also includes `composio-skills/`, which contains 835+ auto-generated SaaS automation skills built on the Composio/Rube MCP platform.

**There is no monolithic codebase, build system, or test runner at the repository root.** Each skill is a self-contained folder. The repository root contains only:

- `CLAUDE.md` — this file
- `README.md` — the main curated list (40KB, 1000+ entries)
- `CONTRIBUTING.md` — contributor guidelines

## Repository Layout

```
awesome-claude-skills/
├── CLAUDE.md
├── README.md
├── CONTRIBUTING.md
├── .github/
│   └── workflows/
│       └── label-ready-skill.yml   # PR validation CI
├── composio-skills/                # 835+ auto-generated Composio skills
│   ├── .claude-plugin
│   └── <app>-automation/
│       └── SKILL.md
└── <skill-name>/                   # 31 hand-crafted skills
    ├── SKILL.md                    # required
    ├── scripts/                    # optional: executable code
    ├── references/                 # optional: docs/schemas
    └── assets/                     # optional: templates, images, fonts
```

### Hand-crafted Skills (31 total)

| Skill Folder | Purpose |
|---|---|
| `artifacts-builder/` | Web artifacts (React, Tailwind, shadcn/ui) |
| `brand-guidelines/` | Anthropic brand styling |
| `canvas-design/` | Visual art creation (PDF/PNG output) |
| `changelog-generator/` | Git changelog automation |
| `competitive-ads-extractor/` | Ad analysis and competitive intelligence |
| `connect/` | Connect Claude to 500+ apps |
| `connect-apps/` | Connect-apps plugin |
| `connect-apps-plugin/` | Plugin wrapper for connect-apps |
| `content-research-writer/` | Content research assistance |
| `developer-growth-analysis/` | Developer analytics |
| `document-skills/` | Document processing (docx, pdf, pptx, xlsx) |
| `domain-name-brainstormer/` | Domain name generation |
| `file-organizer/` | File organization assistant |
| `image-enhancer/` | Image quality improvement |
| `internal-comms/` | Internal communication templates |
| `invoice-organizer/` | Invoice/receipt organization |
| `langsmith-fetch/` | LangSmith integration |
| `lead-research-assistant/` | Lead qualification |
| `mcp-builder/` | MCP server creation guidance |
| `meeting-insights-analyzer/` | Meeting transcript analysis |
| `raffle-winner-picker/` | Cryptographic raffle selection |
| `skill-creator/` | Meta-skill for creating other skills |
| `skill-share/` | Skill sharing mechanism |
| `slack-gif-creator/` | Animated GIF creation for Slack |
| `tailored-resume-generator/` | Resume tailoring |
| `template-skill/` | Canonical blank skill template |
| `theme-factory/` | Theme application (fonts & colors) |
| `twitter-algorithm-optimizer/` | Tweet optimization |
| `video-downloader/` | Video download utility |
| `webapp-testing/` | Playwright web testing |

## Skill Development Scripts

Three Python utilities live in `skill-creator/scripts/` for working with individual skills:

```bash
# Create a new skill directory with SKILL.md template and example resource dirs
python skill-creator/scripts/init_skill.py <skill-name> --path <output-directory>

# Validate a skill and package it into a distributable zip
python skill-creator/scripts/package_skill.py <path/to/skill-folder> [output-dir]

# Run validation only (no packaging)
python skill-creator/scripts/quick_validate.py <path/to/skill-folder>
```

Always run `init_skill.py` when creating a new skill from scratch — it generates the required structure.

### What each script does

**`init_skill.py`** — Creates the skill folder, a SKILL.md with TODO placeholders, `scripts/example.py`, `references/api_reference.md`, and `assets/example_asset.txt`.

**`package_skill.py`** — Validates the skill (calls the same logic as `quick_validate.py`), then zips it as `{skill_name}.zip`.

**`quick_validate.py`** — Checks: SKILL.md exists, valid YAML frontmatter (starts with `---`), required fields `name` and `description` are present, `name` is lowercase-hyphen (no leading/trailing/consecutive hyphens), `description` contains no angle brackets.

## Skill Anatomy

Every skill is a folder with a required `SKILL.md` and optional resource subdirectories:

```
skill-name/
├── SKILL.md          # required
├── scripts/          # executable code (Python/Bash) — run without loading into context
├── references/       # docs/schemas loaded into context as needed
└── assets/           # files used in outputs (templates, images, fonts) — not loaded into context
```

**SKILL.md structure:**

```markdown
---
name: skill-name          # required, must match folder name (lowercase-hyphen)
description: One-sentence description in third-person ("This skill should be used when...")
license: [optional]
requires:                 # optional
  mcp: [rube]            # e.g., for Composio skills
---

# Skill Title
...instructions...
```

The `description` field is critical — it determines when Claude loads the skill. Make it specific and third-person.

### Resource Directory Rules

- **`scripts/`** — For code that would be rewritten repeatedly. Token-efficient because it can be executed without loading into context. May still need to be read for patching.
- **`references/`** — For documentation, schemas, and API specs Claude should consult while working. Keeps SKILL.md lean. For large files (>10k words), include grep search patterns in SKILL.md.
- **`assets/`** — Templates, images, fonts, boilerplate. Used in outputs, never loaded into context.
- **Avoid duplication**: Information belongs in either SKILL.md or `references/`, not both. Only essential procedural instructions stay in SKILL.md.

## Progressive Disclosure

Skills use a three-level loading system:

1. **Metadata** (name + description) — always in context, ~100 tokens
2. **SKILL.md body** — loaded when Claude determines the skill is relevant, target <5k words
3. **Bundled resources** — loaded on-demand by Claude as needed

This allows a single agent to host hundreds of skills without bloating the context window.

## Writing Conventions

SKILL.md instructions are written for another Claude instance to consume:

- Use **imperative/infinitive form**: "To rotate a PDF, run `scripts/rotate_pdf.py`" — not "You should run..." or "If you need to..."
- Focus on what is non-obvious: procedural knowledge, domain specifics, schema details, tool quirks
- Do not explain what the user sees — explain what Claude should do

## Contributing to README.md

The CI workflow (`/.github/workflows/label-ready-skill.yml`) auto-validates PRs and applies the `ready-to-merge` label. It enforces:

1. **Only `README.md` may be changed** — skill folders live in their own repos and are linked, not embedded
2. All new skill bullets must link to **external https URLs** (not `composio.dev` or `anthropic.com`)
3. No crypto/web3/blockchain keywords
4. New entries must be in **alphabetical order** within their category
5. Bullet format: `- [Skill Name](url) - One-sentence description.`
6. Changes must stay within the `## Skills` … `## Getting Started` window only

**PR title convention**: `Add [Skill Name] skill`  
**Branch naming**: `add-skill-name`

### README.md Structure

The README has these top-level sections (in order):
- Header/badges/social links
- `## What Are Claude Skills?`
- `## Skills` ← **only this section may be edited in contributor PRs**
  - Document Processing
  - Development & Code Tools
  - Data & Analysis
  - Business & Marketing
  - Communication & Writing
  - Creative & Media
  - Productivity & Organization
  - Collaboration & Project Management
  - Security & Systems
  - Assistive Technology
  - App Automation via Composio
- `## Getting Started`
- `## Creating Skills`
- `## Contributing`
- `## Resources`
- `## License`

### Attribution format

When adding a skill based on someone's workflow, use:

```markdown
- [Skill Name](url) - One-sentence description. *By [@username](github-profile)*
```

or inside the skill's SKILL.md:

```markdown
**Inspired by:** [Person Name]'s workflow
```

## Composio Skills

`composio-skills/` contains 835+ auto-generated skills. Their SKILL.md files follow a minimal pattern:

```yaml
---
name: <app>-automation
description: "Automate <App> tasks via Rube MCP (Composio). Always search tools first for current schemas."
requires:
  mcp: [rube]
---
```

These require the Rube MCP server and a Composio API key. **Do not hand-edit these files; they are generated.**

The `composio-skills/.claude-plugin` file configures the plugin entry point for all Composio skills.

### Composio skill workflow pattern (all skills follow this)

1. **Discover** — Call `RUBE_SEARCH_TOOLS` with the toolkit name to get current tool schemas
2. **Connect** — Verify active connection to the target service
3. **Execute** — Run the appropriate tool with correct parameters

## CI/CD

The only CI workflow is `.github/workflows/label-ready-skill.yml`. It:

- Triggers on PR opened, synchronized, reopened, or edited
- Fetches base and head versions of README.md
- Verifies only README.md changed
- Extracts the `## Skills` … `## Getting Started` diff window
- Validates every new bullet: external https URL, no blocked keywords, alphabetical order, correct format
- Applies `ready-to-merge` label on pass

No tests, no lint, no build. CI only runs on README.md changes.

## Key Constraints

- Do not add crypto/web3/blockchain content anywhere in README.md
- Do not link to `composio.dev` or `anthropic.com` in README skill bullets
- Do not edit composio-skills files manually
- Do not add build systems or monorepo tooling at the repository root
- Skill `name` in frontmatter must exactly match the folder name
