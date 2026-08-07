# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working in this repository.

## What This Repository Is

This repository serves two distinct purposes simultaneously:

1. **Embedded skill collection** — ~25 ready-to-use skill folders (plus 835+ auto-generated Composio automation skills) that users can install directly from this repo.
2. **Awesome-list** — `README.md` links to hundreds of externally-hosted community skills organized into categories. This is the primary public artifact and is CI-validated on every PR.

There is no monolithic codebase, build system, test runner, or package manager at the repository root. Each skill is a self-contained folder. Python scripts in `skill-creator/scripts/` are stdlib-only.

## Repository Structure

```
awesome-claude-skills/
├── CLAUDE.md                         # This file
├── CONTRIBUTING.md                   # Contribution guide (skill structure, PR format)
├── README.md                         # Primary artifact: awesome-list of 1000+ skills (CI-validated)
│
├── .github/
│   └── workflows/
│       └── label-ready-skill.yml     # CI: validates README-only PRs, applies ready-to-merge label
│
├── skill-creator/                    # Meta-skill: teaches Claude to create new skills
│   ├── SKILL.md                      # 6-step skill creation process
│   └── scripts/
│       ├── init_skill.py             # Scaffold a new skill directory (creates SKILL.md + resource dirs)
│       ├── package_skill.py          # Validate + zip a skill for distribution
│       └── quick_validate.py         # Validate SKILL.md frontmatter only
│
├── template-skill/                   # Minimal blank starter skill
│   └── SKILL.md
│
├── document-skills/                  # Official Anthropic document-format skills (upstream — do not modify)
│   ├── docx/                         # Word document creation, editing, tracked changes
│   ├── pdf/                          # PDF extraction, annotation, merging
│   ├── pptx/                         # PowerPoint reading and generation
│   └── xlsx/                         # Spreadsheet manipulation
│
├── artifacts-builder/                # Claude.ai HTML artifact builder (React+Tailwind+shadcn/ui)
│   ├── SKILL.md
│   └── scripts/
│       ├── init-artifact.sh          # Scaffold React/Vite project
│       └── bundle-artifact.sh        # Bundle into single-file HTML
│
├── mcp-builder/                      # MCP server development guide
│   ├── SKILL.md
│   ├── reference/
│   └── scripts/
│
├── webapp-testing/                   # Playwright-based web app testing
│   ├── SKILL.md
│   └── scripts/
│       └── with_server.py            # Manages server lifecycle for tests
│
├── canvas-design/                    # PNG/PDF visual art creation
│   ├── SKILL.md
│   └── canvas-fonts/                 # Bundled TTF font files (40+ fonts)
│
├── connect/                          # Documentation: Claude-to-app connection overview
│   └── SKILL.md
├── connect-apps/                     # Skill: connect Claude to 1000+ apps via Composio
│   └── SKILL.md
├── connect-apps-plugin/              # Claude Code plugin (not a plain skill — see below)
│   ├── README.md
│   └── commands/
│       └── setup.md
│
├── composio-skills/                  # 835+ auto-generated SaaS automation skills — NEVER HAND-EDIT
│   └── <app>-automation/
│       └── SKILL.md                  # Minimal: name, description, requires: mcp: [rube]
│
│   (root-level bundled skills — all follow skill-name/SKILL.md pattern)
├── brand-guidelines/
├── changelog-generator/
├── competitive-ads-extractor/
├── content-research-writer/
├── developer-growth-analysis/
├── domain-name-brainstormer/
├── file-organizer/
├── image-enhancer/
├── internal-comms/
├── invoice-organizer/
├── langsmith-fetch/
├── lead-research-assistant/
├── meeting-insights-analyzer/
├── raffle-winner-picker/
├── skill-share/
├── slack-gif-creator/
├── tailored-resume-generator/
├── theme-factory/
├── twitter-algorithm-optimizer/
└── video-downloader/
```

## Key Files

| File | Purpose |
|------|--------|
| `README.md` | The primary public deliverable. A 500-line awesome-list organized into categories. Managed by CI; **only this file changes in community contribution PRs**. |
| `.github/workflows/label-ready-skill.yml` | CI validation: ensures only `README.md` changed, new bullets link to external https URLs (not `composio.dev`/`anthropic.com`), no crypto/web3 keywords, alphabetical order within category, correct bullet format. Applies `ready-to-merge` label on success. |
| `CONTRIBUTING.md` | Contribution guide covering skill structure, SKILL.md template, category list, PR process. |
| `skill-creator/SKILL.md` | The meta-skill. Defines the 6-step skill creation process: understand, plan, init, edit, package, iterate. |
| `skill-creator/scripts/init_skill.py` | Scaffolds `<skill-name>/SKILL.md`, `scripts/example.py`, `references/api_reference.md`, `assets/example_asset.txt`. Always run before creating a new skill from scratch. |
| `skill-creator/scripts/quick_validate.py` | Checks SKILL.md for valid YAML frontmatter, required `name` and `description` fields, hyphen-case naming, no angle brackets in description. |
| `skill-creator/scripts/package_skill.py` | Internally calls `quick_validate.py`, then zips the skill folder for distribution. Named output: `<skill-name>.zip`. |
| `template-skill/SKILL.md` | Minimal blank template skill. |
| `connect-apps-plugin/` | A Claude Code plugin (not a plain skill). Installed via `claude --plugin-dir`, not by copying a SKILL.md. Wraps the Composio toolrouter. |

## Development Environment

No build system, virtual environment, or dependency installation is required for the repository root. The Python scripts in `skill-creator/scripts/` use the standard library only — no `pip install` needed.

Bash scripts (`artifacts-builder/scripts/`) require Bash. The `webapp-testing` skill uses Playwright (Python), which needs installation in the user's environment before using that skill.

## Key Commands

### Scaffold a new embedded skill

```bash
python skill-creator/scripts/init_skill.py <skill-name> --path <output-directory>
```

Example — creates `./my-skill/` with SKILL.md and example resource directories:

```bash
python skill-creator/scripts/init_skill.py my-skill --path .
```

Skill name requirements: lowercase letters, digits, hyphens only; no consecutive or leading/trailing hyphens; max 40 characters.

### Validate a skill (frontmatter only)

```bash
python skill-creator/scripts/quick_validate.py <path/to/skill-folder>
```

### Validate and package a skill into a zip

**Important**: `package_skill.py` imports `quick_validate` using a plain (non-package) relative import, so it must be run from the `skill-creator/scripts/` directory:

```bash
cd skill-creator/scripts
python package_skill.py ../../<skill-name>
python package_skill.py ../../<skill-name> /path/to/output-dir
cd -
```

### Install the connect-apps plugin

```bash
claude --plugin-dir ./connect-apps-plugin
# Then from within Claude Code:
# /connect-apps:setup
```

### Use artifacts-builder scripts

```bash
bash artifacts-builder/scripts/init-artifact.sh <project-name>
bash artifacts-builder/scripts/bundle-artifact.sh
```

### No top-level build, test, or lint commands exist.

## Architecture Overview

### Two Contribution Modes

The repo supports two separate contribution workflows that must not be confused:

**Mode A — Adding an embedded skill** (the skill lives in this repo):
1. Run `skill-creator/scripts/init_skill.py` to scaffold the directory.
2. Edit `SKILL.md` and customize or remove the example resource files.
3. Run `quick_validate.py` to check frontmatter.
4. Package and distribute via `package_skill.py`.
5. Add a `README.md` entry pointing to the local path (e.g., `./my-skill/`).

**Mode B — Adding a README.md listing** (skill lives in an external repo):
1. Only `README.md` changes — CI fails if any other file is modified.
2. New bullet must link to an external `https://` URL, not `composio.dev` or `anthropic.com`.
3. Entry must be alphabetically ordered within its category.
4. PR title: `Add [Skill Name] skill`. Branch: `add-skill-name`.

The CI workflow (`label-ready-skill.yml`) **only validates Mode B PRs**. It applies the `ready-to-merge` label automatically when all checks pass. Mode A embedded skill contributions go through normal review without this automated gate.

### Skill Loading — Progressive Disclosure

Claude tools that support skills use a three-level loading system:

1. **Metadata** (name + description in frontmatter) — always in context, ~100 tokens per skill.
2. **SKILL.md body** — loaded when the agent determines the skill is relevant; target under 5,000 tokens.
3. **Bundled resources** (`scripts/`, `references/`, `assets/`) — loaded on demand.

This is what allows a single Claude session to host hundreds of skills without bloating the context window.

### Composio Skills

`composio-skills/` contains 835+ auto-generated skills (one per SaaS app). Their pattern:

```yaml
---
name: <app>-automation
description: "Automate <App> tasks via Rube MCP (Composio). Always search tools first for current schemas."
requires:
  mcp: [rube]
---
```

These require the Rube MCP server and a Composio API key from `dashboard.composio.dev`. **Never hand-edit these files** — they are generated from Composio's API and any manual changes will be overwritten.

### document-skills

`document-skills/` contains four official Anthropic-maintained skills: `docx`, `pdf`, `pptx`, `xlsx`. Treat these as upstream sources; do not modify without upstream context.

## Skill Anatomy

Every skill is a directory containing a required `SKILL.md` and optional resource subdirectories:

```
skill-name/
├── SKILL.md          # required
├── scripts/          # executable code (Python/Bash) — run without loading into context
├── references/       # docs/schemas loaded into context as needed
└── assets/           # files used in outputs (templates, images, fonts) — never loaded into context
```

**SKILL.md frontmatter format:**

```yaml
---
name: skill-name              # required; must be kebab-case (lowercase, digits, hyphens)
description: One-sentence description in third-person ("This skill should be used when...")
license: [optional]
requires:                     # optional
  mcp: [rube]                 # e.g., for Composio skills
---
```

## Code Conventions

### Naming

- Skill directory names: kebab-case (lowercase letters, digits, hyphens; no consecutive or leading/trailing hyphens).
- The `name` field in frontmatter must match the directory name exactly.

### SKILL.md authoring

- The `description` field determines when Claude loads the skill. Write it specifically and in third-person: `"This skill should be used when..."`.
- Write skill body content in **imperative/infinitive form**: `"To rotate a PDF, run scripts/rotate_pdf.py"` — not `"You should run..."` or `"If you need to..."`.
- Keep SKILL.md under 5,000 tokens.
- Do not duplicate content between SKILL.md and `references/`. Procedural essentials go in SKILL.md; detailed documentation goes in `references/`.
- For large reference files (>10,000 words), include grep search patterns in SKILL.md so Claude can find relevant sections without loading the whole file.
- Assets in `assets/` are never loaded into context — they are files for Claude to copy or reference in outputs (templates, fonts, boilerplate code).

### README.md bullet format

```markdown
- [Skill Name](url) - One-sentence description.
```

- Entries must be in alphabetical order within their category section.
- Changes must stay within the `## Skills` ... `## Getting Started` window.
- No emojis; consistent punctuation.

### Python scripts

- Stdlib only — no external dependencies.
- `package_skill.py` uses a plain relative import (`from quick_validate import validate_skill`), so it must be invoked from the `skill-creator/scripts/` directory, not from the repo root.

## README Categories (Authoritative List)

The README (not CONTRIBUTING.md) is the authoritative source for categories. Current categories under `## Skills`:

- Document Processing
- Development & Code Tools
- Data & Analysis
- Business & Marketing
- Communication & Writing
- Creative & Media
- Productivity & Organization
- Collaboration & Project Management
- Security & Systems
- App Automation via Composio (for Composio-integrated skills)

CONTRIBUTING.md lists a shorter historical set — use the README as ground truth when placing new entries.

## How AI Assistants Should Work Here

### Creating a new embedded skill

1. Always run `init_skill.py` first — it prevents missing frontmatter errors and creates the correct directory structure.
2. Delete any example files and directories (`scripts/example.py`, `references/api_reference.md`, `assets/example_asset.txt`) that are not needed for the skill.
3. Write SKILL.md in imperative form for another Claude instance to consume.
4. Run `quick_validate.py` before packaging.
5. Run `package_skill.py` from `skill-creator/scripts/` (not from repo root, due to the relative import).

### Adding a README listing

- Touch **only** `README.md` — the CI workflow fails any PR that touches any other file.
- Add the new entry alphabetically within the correct category.
- Link must be an external `https://` URL, not a local path, and not to `composio.dev` or `anthropic.com`.
- Never add crypto, web3, blockchain, or NFT-related content.

### Working with composio-skills

- Do not hand-edit any file under `composio-skills/`. These are auto-generated.
- If a Composio skill needs customization, create a new skill outside that directory that wraps or extends it.

### Working with document-skills

- The four skills under `document-skills/` (docx, pdf, pptx, xlsx) are maintained by Anthropic upstream. Do not modify without understanding the upstream source.

### Validation rules enforced by CI

The `label-ready-skill.yml` workflow checks (in order):
1. Only `README.md` changed.
2. All changes are within the `## Skills` ... `## Getting Started` window.
3. At least one new bullet was added.
4. Every new bullet links to a valid `https://` URL, not `composio.dev` or `anthropic.com`.
5. No blocked keywords (crypto, cryptocurrency, web3, blockchain, nft, defi, token, wallet, solana, ethereum, bitcoin).
6. Each new bullet sits alphabetically between its immediate neighbors in its category (case-insensitive; existing disorder elsewhere is grandfathered).

All six checks must pass for the `ready-to-merge` label to be applied.
