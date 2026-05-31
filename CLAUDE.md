# CLAUDE.md — awesome-claude-skills

This file provides guidance to AI assistants working in this repository.

## Repository Purpose

A curated list of **1000+ production-ready Claude Skills and Plugins** for Claude Code, Claude.ai, OpenAI Codex, Cursor, Gemini CLI, Antigravity, and Windsurf. Maintained by [Composio](https://composio.dev). Includes first-party Anthropic skills, community skills, and 78 SaaS app automation skills via Composio's Rube MCP.

## Repository Structure

```
awesome-claude-skills/
├── README.md                   # THE primary deliverable — the curated skills list
├── CONTRIBUTING.md             # Submission guidelines
│
├── connect/                    # connect-apps skill (Claude → 500+ SaaS apps via Composio)
├── connect-apps/               # App automation example skills
├── connect-apps-plugin/        # Claude plugin metadata for connect-apps
│
└── <skill-name>/               # Individual skill directories (each self-contained)
    ├── SKILL.md                # Required: skill instructions + YAML frontmatter
    ├── scripts/                # Optional: helper scripts
    ├── templates/              # Optional: user-fillable templates
    └── resources/              # Optional: reference docs (load on demand)
```

## README.md Organization

The README is organized into 10 categories:

1. **Document Processing** — Word, PDF, EPUB, spreadsheets, legal
2. **Development & Code Tools** — browser automation, CI/CD, AWS, architecture
3. **Data & Analysis** — CSV, SQL, research, root cause analysis
4. **Business & Marketing** — brand, SEO, competitive analysis, lead research
5. **Communication & Writing** — content writing, meeting analysis, social media
6. **Creative & Media** — image processing, GIFs, design systems, video
7. **Productivity & Organization** — file/invoice organization, scheduling
8. **Collaboration & Project Management** — git, Google Workspace, wikis, issues
9. **Security & Systems** — forensics, threat hunting, metadata extraction
10. **App Automation via Composio** — 78 SaaS apps: CRM, PM, email, DevOps, storage, etc.

## Skill Format Standard

### SKILL.md Frontmatter

```yaml
---
name: skill-name-kebab-case
description: Clear description of what it does and when to activate it.
---
```

Only `name` and `description` are required. The description drives skill selection — write it with trigger keywords.

### Progressive Disclosure

Skills load progressively:
- **Session start:** Claude sees only `name` + `description` (~100 tokens per skill)
- **On relevance:** Full `SKILL.md` body loads (~5,000 tokens max)
- **On demand:** `scripts/`, `references/` files load only when needed

This is why skills can number in the hundreds without bloating context.

### Skill Directory Structure

```
skill-name/
├── SKILL.md          # Required — ≤5,000 tokens
├── scripts/          # Optional Python/shell helpers
├── templates/        # Optional user-fillable templates
└── resources/        # Optional deep reference docs
```

## Skill Installation Paths by Tool

| Tool | Project Path | Global Path |
|------|-------------|-------------|
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Gemini CLI | `.gemini/skills/` | `~/.gemini/skills/` |
| Cursor | `.cursor/skills/` | `~/.cursor/skills/` |
| GitHub Copilot | `.github/skills/` | `~/.copilot/skills/` |
| Codex | `.agents/skills/` | `~/.agents/skills/` |
| Windsurf | `.windsurf/skills/` | `~/.codeium/windsurf/skills/` |
| OpenCode | `.opencode/skills/` | `~/.config/opencode/skills/` |
| Antigravity | `.agent/skills/` | `~/.gemini/antigravity/skills/` |

## Development Conventions

### Adding a Skill Entry to README.md

Exact format (enforced during review):
```markdown
- **[author/skill-name](https://github.com/author/repo/path)** - Short description of what it does
```

Rules:
- Description **≤ 10 words** — strictly enforced
- Link must point to a **public repository** with docs (README or SKILL.md)
- Name must include an **author/org prefix**
- Place at the end of the matching category section; use "Other" if no match
- Skills must have **real community usage** — brand-new skills are not accepted
- PR title format: `Add skill: author/skill-name`

### Adding a Skill Directory

1. Create `<skill-name>/SKILL.md` with `name` + `description` frontmatter
2. Add a README.md entry in the correct category
3. Follow progressive disclosure: SKILL.md ≤5,000 tokens, reference docs load on demand
4. **No absolute paths** — use relative paths, `$HOME`, or `$PROJECT_ROOT`
5. Declare only tools the skill actually needs — avoid `"tools": ["*"]`

### connect-apps Plugin (Composio)

The `connect-apps` plugin connects Claude to 500+ SaaS apps via Composio's Rube MCP:
```bash
claude --plugin-dir ./connect-apps-plugin
/connect-apps:setup
```
The 78 pre-built Composio automation skills in README.md (CRM, PM, email, etc.) use real Composio tool slugs — treat them as stable references.

## Skills Are Not MCP Servers or Tools

- **MCP** defines how agents connect to external systems (auth, transport, discovery)
- **Tools** are individual functions agents invoke
- **Skills** define workflows — what to do, in what order, with what guardrails

In production, all three work together: MCP for access, tools for actions, skills for behavior.

## Important Notes for AI Assistants

- `README.md` is the primary deliverable — all skill entries live there
- Do NOT add skills that require paid API keys without noting this clearly
- Skill descriptions in README must be ≤10 words — enforce strictly
- The connect-apps/Composio integration skills are maintained externally — do not modify their internals
- When adding Composio automation skills (CRM, PM, etc.), they belong in the "App Automation via Composio" section
- Progressive disclosure is critical for large skill libraries — SKILL.md bodies must not exceed 5,000 tokens inline; heavy content goes in `references/`
- Skills must work across Claude.ai, Claude Code, and the API — test on all three platforms when possible
