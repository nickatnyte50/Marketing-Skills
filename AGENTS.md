# CLAUDE.md

Guidelines for AI agents working in this repository.

## Repository Overview

This repository contains **Agent Skills** for AI agents following the [Agent Skills specification](https://agentskills.io/specification.md). Skills install to `.agents/skills/` (the cross-agent standard). This repo also serves as a **Claude Code plugin marketplace** via `.claude-plugin/marketplace.json`.

- **Name**: Marketing Skills
- **GitHub**: [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)
- **Creator**: Corey Haines
- **License**: MIT
- **Current skill count**: 41
- **Plugin version**: 1.10.0

## Repository Structure

```
marketingskills/
├── .claude-plugin/
│   ├── marketplace.json   # Claude Code plugin marketplace manifest
│   └── plugin.json        # Plugin manifest (skills path declaration)
├── .github/
│   ├── ISSUE_TEMPLATE/    # Skill request template
│   ├── PULL_REQUEST_TEMPLATE/  # PR templates (new-skill, skill-update, documentation)
│   ├── scripts/
│   │   └── sync-skills.js # Auto-syncs marketplace.json + README on push to main
│   └── workflows/
│       ├── sync-skills.yml    # Runs sync-skills.js when skills/** changes
│       └── validate-skill.yml # Validates changed SKILL.md files on PR/push
├── skills/                # Agent Skills (41 total)
│   └── skill-name/
│       ├── SKILL.md       # Required skill file (<500 lines)
│       ├── evals/
│       │   └── evals.json # Automated quality evals (most skills)
│       ├── references/    # Optional — detailed docs loaded on demand
│       ├── scripts/       # Optional — executable code
│       └── assets/        # Optional — templates, data files
├── tools/
│   ├── clis/              # Zero-dependency Node.js CLI tools (62 tools)
│   ├── composio/          # Composio integration layer (quick start + toolkit mapping)
│   ├── integrations/      # API integration guides (80 guides)
│   └── REGISTRY.md        # Tool index with capabilities
├── AGENTS.md              # This file — also symlinked as CLAUDE.md
├── CONTRIBUTING.md
├── LICENSE
├── README.md
├── VERSIONS.md            # Version tracking for all skills
├── validate-skills.sh     # Local validation script (spec-compliant)
└── validate-skills-official.sh  # Official spec validator wrapper
```

## Build / Lint / Test Commands

**Skills** are content-only (no build step). Validate with the included scripts:

```bash
# Run the full local skill audit (recommended before PRs)
bash validate-skills.sh

# Syntax-check a CLI tool
node --check tools/clis/<name>.js

# Show CLI tool usage (no args = help)
node tools/clis/<name>.js

# Preview a CLI request without sending it
node tools/clis/<name>.js <cmd> --dry-run
```

`validate-skills.sh` checks every skill under `skills/` and reports:
- Missing `SKILL.md`
- Missing/invalid YAML frontmatter
- `name` field mismatches or format violations
- Description length (1–1024 chars) and trigger phrase presence
- `SKILL.md` line count exceeding 500
- Non-standard license values

**CI** runs automatically on PR/push targeting `main` when `SKILL.md` files change (`.github/workflows/validate-skill.yml`). The `sync-skills` workflow auto-updates `marketplace.json` and `README.md` when skills are merged.

## Agent Skills Specification

Skills follow the [Agent Skills spec](https://agentskills.io/specification.md).

### Required Frontmatter

```yaml
---
name: skill-name
description: What this skill does and when to use it. Include trigger phrases.
---
```

### Frontmatter Field Constraints

| Field         | Required | Constraints                                                      |
|---------------|----------|------------------------------------------------------------------|
| `name`        | Yes      | 1-64 chars, lowercase `a-z`, numbers, hyphens. Must match dir.   |
| `description` | Yes      | 1-1024 chars. Describe what it does and when to use it.          |
| `license`     | No       | License name (default: MIT)                                      |
| `metadata`    | No       | Key-value pairs — place `version` here, not top-level           |

### Name Field Rules

- Lowercase letters, numbers, and hyphens only
- Cannot start or end with hyphen
- No consecutive hyphens (`--`)
- Must match parent directory name exactly

**Valid**: `page-cro`, `email-sequence`, `ab-test-setup`
**Invalid**: `Page-CRO`, `-page`, `page--cro`

### Optional Skill Directories

```
skills/skill-name/
├── SKILL.md        # Required — main instructions (<500 lines)
├── evals/
│   └── evals.json  # Automated quality evals
├── references/     # Optional — detailed docs loaded on demand
├── scripts/        # Optional — executable code
└── assets/         # Optional — templates, data files
```

## Writing Style Guidelines

### Structure

- Keep `SKILL.md` under 500 lines (move details to `references/`)
- Use H2 (`##`) for main sections, H3 (`###`) for subsections
- Use bullet points and numbered lists liberally
- Short paragraphs (2-4 sentences max)

### Tone

- Direct and instructional
- Second person ("You are a conversion rate optimization expert")
- Professional but approachable

### Formatting

- Bold (`**text**`) for key terms
- Code blocks for examples and templates
- Tables for reference data
- No excessive emojis

### Clarity Principles

- Clarity over cleverness
- Specific over vague
- Active voice over passive
- One idea per section

### Description Field Best Practices

The `description` is critical for skill discovery. Include:
1. What the skill does
2. When to use it (trigger phrases)
3. Related skills for scope boundaries

```yaml
description: When the user wants to optimize conversions on any marketing page. Use when the user says "CRO," "conversion rate optimization," "this page isn't converting." For signup flows, see signup-flow-cro.
```

## Claude Code Plugin

This repo also serves as a plugin marketplace. The manifest at `.claude-plugin/marketplace.json` lists all skills for installation via:

```bash
/plugin marketplace add coreyhaines31/marketingskills
/plugin install marketing-skills
```

`plugin.json` declares `"skills": "./skills"` so Claude Code can discover all skills automatically. See [Claude Code plugins documentation](https://code.claude.com/docs/en/plugins.md) for details.

## Git Workflow

### Branch Naming

- New skills: `feature/skill-name`
- Improvements: `fix/skill-name-description`
- Documentation: `docs/description`

### Commit Messages

Follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

- `feat: add skill-name skill`
- `fix: improve clarity in page-cro`
- `docs: update README`
- `chore: sync skills with marketplace.json and README`

### Pull Request Checklist

- [ ] `name` matches directory name exactly
- [ ] `name` follows naming rules (lowercase, hyphens, no `--`)
- [ ] `description` is 1–1024 chars with trigger phrases and related-skill references
- [ ] `SKILL.md` is under 500 lines
- [ ] `validate-skills.sh` passes locally
- [ ] `evals/evals.json` added if the skill warrants automated evals
- [ ] No sensitive data or credentials

## Tool Integrations

This repository includes a tools registry for agent-compatible marketing tools.

- **Tool discovery**: Read `tools/REGISTRY.md` (80 integration guides, 62 CLIs)
- **Integration details**: `tools/integrations/{tool}.md` — API endpoints, auth, common operations
- **MCP-enabled tools**: ga4, stripe, mailchimp, google-ads, resend, zapier, zoominfo, clay, supermetrics, coupler, outreach, crossbeam, introw, composio
- **Composio** (integration layer): Adds MCP access to OAuth-heavy tools without native MCP servers (HubSpot, Salesforce, Meta Ads, LinkedIn Ads, Google Sheets, Slack, etc.). See `tools/integrations/composio.md`

### Registry Structure

```
tools/
├── REGISTRY.md              # Index of all tools with capabilities
├── clis/                    # 62 zero-dependency Node.js CLI tools (Node 18+)
├── composio/
│   ├── README.md            # Composio quick-start guide
│   └── marketing-tools.md  # Full toolkit mapping
└── integrations/            # 80 detailed API integration guides
    ├── ga4.md
    ├── stripe.md
    ├── composio.md
    └── ...
```

### When to Use Tools

Skills reference relevant tools for implementation. For example:
- `referral-program` skill → rewardful, tolt, dub-co, mention-me guides
- `analytics-tracking` skill → ga4, mixpanel, segment guides
- `email-sequence` skill → customer-io, mailchimp, resend guides
- `paid-ads` skill → google-ads, meta-ads, linkedin-ads guides

For tools without native MCP servers (HubSpot, Salesforce, Meta Ads, LinkedIn Ads, Google Sheets, Slack, Notion), Composio provides MCP access via a single server. See `tools/integrations/composio.md` for setup and `tools/composio/marketing-tools.md` for the full toolkit mapping.

## Checking for Updates

When using any skill from this repository:

1. **Once per session**, on first skill use, check for updates:
   - Fetch `VERSIONS.md` from GitHub: https://raw.githubusercontent.com/coreyhaines31/marketingskills/main/VERSIONS.md
   - Compare versions against local skill files

2. **Only prompt if meaningful**:
   - 2 or more skills have updates, OR
   - Any skill has a major version bump (e.g., 1.x to 2.x)

3. **Non-blocking notification** at end of response:
   ```
   ---
   Skills update available: X marketing skills have updates.
   Say "update skills" to update automatically, or run `git pull` in your marketingskills folder.
   ```

4. **If user says "update skills"**:
   - Run `git pull` in the marketingskills directory
   - Confirm what was updated

## Skill Categories

See `README.md` for the full table. Current skills (41 total) organized by category:

### Conversion Optimization
`page-cro`, `signup-flow-cro`, `onboarding-cro`, `form-cro`, `popup-cro`, `paywall-upgrade-cro`

### Content & Copy
`copywriting`, `copy-editing`, `cold-email`, `email-sequence`, `social-content`, `image`, `video`

### SEO & Discovery
`seo-audit`, `ai-seo`, `programmatic-seo`, `site-architecture`, `competitor-alternatives`, `schema-markup`, `aso-audit`

### Paid & Distribution
`paid-ads`, `ad-creative`

### Measurement & Testing
`analytics-tracking`, `ab-test-setup`

### Strategy & Monetization
`content-strategy`, `marketing-ideas`, `marketing-psychology`, `launch-strategy`, `pricing-strategy`

### Growth & Retention
`referral-program`, `free-tool-strategy`, `churn-prevention`, `community-marketing`, `co-marketing`, `lead-magnets`, `directory-submissions`

### Research & Intelligence
`customer-research`, `competitor-profiling`, `product-marketing-context`

### Sales & RevOps
`revops`, `sales-enablement`

When adding a new skill, follow the naming patterns of existing skills in the closest category.

## Claude Code-Specific Enhancements

These patterns are **Claude Code only** and must not be added to `SKILL.md` files directly, as skills are designed to be cross-agent compatible (Codex, Cursor, Windsurf, etc.). Apply them locally in your own project's `.claude/skills/` overrides instead.

### Dynamic content injection with `!`command``

Claude Code supports embedding shell commands in SKILL.md using `` !`command` `` syntax. When the skill is invoked, Claude Code runs the command and injects the output inline — the model sees the result, not the instruction.

**Most useful application: auto-inject the product marketing context file**

Instead of every skill telling the agent "go check if `.agents/product-marketing-context.md` exists and read it," you can inject it automatically:

```markdown
Product context: !`cat .agents/product-marketing-context.md 2>/dev/null || echo "No product context file found — ask the user about their product before proceeding."`
```

Place this at the top of a skill's body (after frontmatter) to make context available immediately without any file-reading step.

**Other useful injections:**

```markdown
# Inject today's date for recency-sensitive skills
Today's date: !`date +%Y-%m-%d`

# Inject current git branch (useful for workflow skills)
Current branch: !`git branch --show-current 2>/dev/null`

# Inject recent commits for context
Recent commits: !`git log --oneline -5 2>/dev/null`
```

**Why this is Claude Code-only**: Other agents that load skills will see the literal `` !`command` `` string rather than executing it, which would appear as garbled instructions. Keep cross-agent skill files free of this syntax.

## Auto-Sync Behavior

The `sync-skills` CI workflow runs `node .github/scripts/sync-skills.js` whenever `skills/**` changes on `main`. This script automatically keeps the following in sync — do not manually edit them unless you also update the source skills:

- `.claude-plugin/marketplace.json` — skill list in the `plugins[].skills` array
- `README.md` — the `<!-- SKILLS:START -->…<!-- SKILLS:END -->` table

Commit message for auto-sync commits is: `chore: sync skills with marketplace.json and README` (authored by Coreybot).
