# CLAUDE.md — Awesome Claude Skills

## Repository Overview

**Awesome Claude Skills** is a curated, community-driven collection of 1000+ production-ready Claude Skills and plugins. It spans two levels:

1. **Hosted skills** — skill folders living directly in this repo (e.g., `artifacts-builder/`, `brand-guidelines/`, `webapp-testing/`)
2. **Listed skills** — links to third-party skills tracked in `README.md` only

Maintained by [Composio](https://composio.dev). Licensed Apache-2.0.

---

## What Is a Claude Skill?

A skill is a folder containing a `SKILL.md` file with:
- **YAML frontmatter** (`name`, `description`, optional `license` / `requires`)
- **Markdown instructions** written for Claude (not the end user)

Skills use progressive disclosure: the agent sees only `name` + `description` (~100 tokens) at session start, loads the full `SKILL.md` body when relevant, then loads bundled resources on demand.

Skills are **not** MCP servers and **not** tools. MCP = access/auth layer. Tools = individual functions. Skills = workflow behavior layer.

---

## Directory Structure

```
awesome-claude-skills/
├── README.md                  # Canonical curated list; source of truth for all skills
├── CONTRIBUTING.md            # Contribution guidelines and PR checklist
├── CLAUDE.md                  # This file
├── .github/
│   └── workflows/
│       └── label-ready-skill.yml  # CI: validates external skill PRs, adds "ready-to-merge" label
│
├── template-skill/            # Minimal blank skill template (copy to start a new skill)
│   └── SKILL.md
│
├── skill-creator/             # Meta-skill: guides Claude through creating new skills
│   ├── SKILL.md
│   └── scripts/
│       ├── init_skill.py      # Scaffolds a new skill directory
│       ├── package_skill.py   # Validates + zips a skill for distribution
│       └── quick_validate.py  # Fast sanity check on SKILL.md structure
│
│── artifacts-builder/         # React + Tailwind + shadcn/ui HTML artifact builder
│   ├── SKILL.md
│   └── scripts/
│       ├── init-artifact.sh       # Scaffolds a Vite+React project
│       ├── bundle-artifact.sh     # Bundles project into single HTML file
│       └── shadcn-components.tar.gz
│
├── brand-guidelines/          # Anthropic brand colors/typography for artifacts
├── canvas-design/             # Generative visual art (PNG/PDF via canvas)
├── changelog-generator/       # Git → user-facing release notes
├── competitive-ads-extractor/ # Scrape & analyze ad libraries
├── connect/                   # Root skill: "Connect Claude to any app" overview
├── connect-apps/              # Skill with /plugin-based setup for Composio ToolRouter
├── connect-apps-plugin/       # Claude Code plugin for Composio (500+ app actions)
│   ├── README.md
│   └── commands/
│       └── setup.md           # `/connect-apps:setup` command implementation
├── content-research-writer/   # Research + citation + hook improvement for articles
├── developer-growth-analysis/ # Developer-growth metrics analysis
├── document-skills/           # Office document manipulation
│   ├── docx/                  # Word documents (docx-js, OOXML references, scripts)
│   ├── pdf/                   # PDF extraction/annotation (scripts + reference docs)
│   ├── pptx/                  # PowerPoint (SKILL.md + scripts)
│   └── xlsx/                  # Excel/spreadsheets
├── domain-name-brainstormer/  # Domain availability + creative name suggestions
├── file-organizer/            # Context-aware file/folder organization
├── image-enhancer/            # Resolution/sharpness improvement for screenshots
├── internal-comms/            # Internal company communications (newsletters, FAQs)
├── invoice-organizer/         # Receipt/invoice extraction + renaming for taxes
├── langsmith-fetch/           # LangSmith trace fetching for LangChain debug
├── lead-research-assistant/   # Lead qualification + outreach strategy
├── mcp-builder/               # Guide for creating high-quality MCP servers
│   ├── SKILL.md
│   ├── reference/             # Reference docs for MCP design principles
│   └── scripts/
├── meeting-insights-analyzer/ # Meeting transcript behavioral analysis
├── raffle-winner-picker/      # Cryptographically secure random winner selection
├── skill-share/               # Create skills + auto-share on Slack via Rube MCP
├── slack-gif-creator/         # Animated GIF generation optimized for Slack
├── tailored-resume-generator/ # JD-matched resume tailoring
├── theme-factory/             # Font + color themes for artifacts (10 presets)
├── twitter-algorithm-optimizer/ # Tweet optimization for the X algorithm
├── video-downloader/          # yt-dlp wrapper for YouTube/multi-platform downloads
├── webapp-testing/            # Playwright-based local webapp testing
│   ├── SKILL.md
│   └── scripts/
│       └── with_server.py     # Server lifecycle management for testing
│
└── composio-skills/           # Auto-generated: ~835 app-specific Composio skills
    ├── github-automation/     # (example) GitHub issues/PRs/actions via Rube MCP
    ├── slack-automation/
    ├── notion-automation/
    └── ... (835 total app skills, all follow the same pattern)
```

---

## Key Files and Their Roles

| File / Path | Purpose |
|---|---|
| `README.md` | The canonical curated list. All contributions are a PR against this file (for external skills) or a new skill folder + README entry. |
| `CONTRIBUTING.md` | PR rules: real use cases only, alphabetical order within categories, no emojis in README bullets, test across platforms. |
| `template-skill/SKILL.md` | Minimum viable skill — copy this when creating a new skill from scratch. |
| `skill-creator/scripts/init_skill.py` | Run to scaffold a full skill directory with example files. |
| `skill-creator/scripts/package_skill.py` | Validates then zips a skill for distribution. Run before submitting. |
| `.github/workflows/label-ready-skill.yml` | CI workflow for external-link PRs. Enforces: only README.md changes, external URLs only, no crypto keywords, alphabetical ordering within category. Adds `ready-to-merge` label on pass. |
| `connect-apps-plugin/commands/setup.md` | Defines the `/connect-apps:setup` slash command (plugin pattern). |
| `composio-skills/` | 835 auto-generated app-automation skills via Rube MCP (Composio). Each requires the `rube` MCP server. |

---

## Skill File Format

Every `SKILL.md` must begin with YAML frontmatter:

```markdown
---
name: my-skill-name
description: One sentence. Third-person imperative (e.g. "This skill should be used when…"). Specific about when to activate.
license: Complete terms in LICENSE.txt   # optional
requires:
  mcp: [rube]                            # optional — declare MCP dependencies
---

# Skill Title

Instructions written for Claude (imperative/infinitive form, not second person).
```

### Frontmatter Rules
- `name`: lowercase, hyphenated, matches folder name
- `description`: the agent's activation signal — be specific; loaded at every session
- `requires.mcp`: list MCP server names the skill depends on (e.g., `rube` for Composio skills)

### Writing Style for Instructions
- Use **imperative/infinitive form**: "To accomplish X, do Y" — not "You should do X"
- Write for another Claude instance, not a human user
- Keep `SKILL.md` under ~5,000 tokens; move bulky reference material to `references/`

---

## Skill Directory Conventions

```
skill-name/
├── SKILL.md          # Required
├── LICENSE.txt       # Required for skills hosted in this repo
├── scripts/          # Executable helpers (Python/Bash); called as black-boxes, not read into context
├── references/       # Docs loaded on demand (schemas, API specs, domain knowledge)
├── assets/           # Output resources (templates, fonts, images) — not read into context
└── examples/         # (optional) Example prompts/outputs
```

**Progressive Disclosure tiers:**
1. Frontmatter (`name` + `description`) — always in context (~100 tokens)
2. `SKILL.md` body — loaded when skill activates (<5k tokens target)
3. `scripts/`, `references/`, `assets/` — loaded on demand or executed directly

**Scripts best practice**: always run scripts with `--help` first; avoid reading large script source into context unless patching is genuinely needed.

---

## Development Workflows

### Create a new hosted skill

```bash
cd /path/to/awesome-claude-skills

# 1. Scaffold
python skill-creator/scripts/init_skill.py <skill-name> --path .

# 2. Edit SKILL.md, add scripts/references/assets as needed

# 3. Validate + package
python skill-creator/scripts/package_skill.py ./<skill-name>

# 4. Add entry to README.md in the correct category, alphabetically
```

### Install a skill in Claude Code

```bash
mkdir -p ~/.config/claude-code/skills/
cp -r <skill-name> ~/.config/claude-code/skills/
# Restart Claude Code — skill activates automatically when relevant
```

### Use the connect-apps plugin (local dev)

```bash
claude --plugin-dir ./connect-apps-plugin
# Inside Claude: /connect-apps:setup
```

### Run webapp-testing skill scripts

```bash
python webapp-testing/scripts/with_server.py --help
```

---

## Contributing

### External skill listing (most PRs)
- Only `README.md` changes — no new folders
- Link must point to an external URL (not `composio.dev` or `anthropic.com`)
- Entry must be alphabetical within its category
- No crypto/web3/blockchain/NFT keywords
- CI auto-labels `ready-to-merge` when all checks pass

### Hosted skill (new folder in repo)
- Create `<skill-name>/SKILL.md` and `<skill-name>/LICENSE.txt`
- Add README.md entry in appropriate category, alphabetically
- PR title: `"Add [Skill Name] skill"`

### README category order (from CONTRIBUTING.md)
- Business & Marketing
- Communication & Writing
- Creative & Media
- Development
- Productivity & Organization

---

## Composio Skills (`composio-skills/`)

This subdirectory contains ~835 auto-generated skills, one per SaaS app supported by Composio's Rube MCP. They all follow a uniform pattern:

- `requires.mcp: [rube]`
- Always call `RUBE_SEARCH_TOOLS` first to get current tool schemas
- Use `RUBE_MANAGE_CONNECTIONS` with the app's toolkit slug to authenticate
- Get the Rube MCP endpoint: `https://rube.app/mcp` (no API key needed, just add as MCP server)

These skills should **not** be edited by hand; they are regenerated from Composio's API. If an automation skill needs fixing, update the generator, not individual files.

---

## Notes for AI Assistants

- **README.md is the source of truth** for the curated list. Skill folders are secondary; many listed skills live in external repos.
- **Write skill instructions for another Claude, not a human.** Use imperative/infinitive language. Avoid "you should".
- **Keep SKILL.md lean.** Large reference material belongs in `references/`; it is loaded on demand. This matters for context window efficiency.
- **`composio-skills/` is auto-generated** — do not manually edit individual files there.
- **Scripts are black-boxes.** Run with `--help` before reading source; reading large scripts bloats context unnecessarily.
- **The CI workflow** (`label-ready-skill.yml`) only validates PRs that add external skill links to `README.md`. It does not run tests on hosted skill folders.
- **`skill-creator/`** is the meta-skill to invoke when a user wants to build a new skill. Use `init_skill.py` to scaffold, `package_skill.py` to validate and zip.
- **`connect` / `connect-apps` / `connect-apps-plugin`** are three related but distinct things: `connect/` is a standalone skill explaining app integrations; `connect-apps/` is a skill with plugin setup instructions; `connect-apps-plugin/` is the actual Claude Code plugin directory (pass via `--plugin-dir`).
- **No emojis in README skill bullets** — the CONTRIBUTING guide explicitly forbids them. Keep bullet format: `- [Name](url) - Description.`
