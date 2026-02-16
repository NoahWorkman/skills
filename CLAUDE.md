# CLAUDE.md

This file provides guidance for AI assistants working with this repository.

## Project Overview

This is Anthropic's official **Agent Skills** repository — a collection of example skills that demonstrate Claude's capabilities across creative, technical, and enterprise domains. Skills are modular, self-contained packages of instructions, scripts, and resources that extend Claude's capabilities for specific tasks.

The repository serves as both a reference implementation of the [Agent Skills Specification](./agent_skills_spec.md) (v1.0) and a Claude Code plugin marketplace.

## Repository Structure

```
skills/
├── CLAUDE.md                      # This file
├── README.md                      # Public-facing documentation
├── agent_skills_spec.md           # Agent Skills Specification v1.0
├── THIRD_PARTY_NOTICES.md         # Third-party license attributions
├── .gitignore                     # Git ignore rules
├── .claude-plugin/
│   └── marketplace.json           # Claude Code plugin marketplace config
├── template-skill/                # Minimal skill template (starting point)
├── skill-creator/                 # Guide for creating new skills
│
├── # Creative & Design Skills
├── algorithmic-art/               # Generative art with p5.js
├── canvas-design/                 # Visual design (PDF/PNG output)
├── slack-gif-creator/             # Animated GIFs for Slack
├── theme-factory/                 # Pre-configured styling themes
├── brand-guidelines/              # Anthropic brand colors/typography
│
├── # Technical & Development Skills
├── mcp-builder/                   # MCP server development guide
├── artifacts-builder/             # React/Tailwind HTML artifact builder
├── webapp-testing/                # Playwright web app testing toolkit
│
├── # Enterprise & Communication Skills
├── internal-comms/                # Internal communication templates
│
└── document-skills/               # Document processing suite (source-available)
    ├── xlsx/                      # Excel spreadsheet handling
    ├── docx/                      # Word document handling
    ├── pptx/                      # PowerPoint presentation handling
    └── pdf/                       # PDF document handling
```

## Skill Architecture

Every skill follows this structure (only `SKILL.md` is required):

```
skill-name/
├── SKILL.md              # Entry point: YAML frontmatter + Markdown instructions
├── scripts/              # Executable code (Python/Bash)
├── references/           # Documentation loaded into context as needed
├── assets/               # Templates, fonts, boilerplate files
└── examples/             # Usage examples
```

### SKILL.md Format

Each `SKILL.md` begins with required YAML frontmatter:

```yaml
---
name: skill-name            # lowercase, hyphens only, must match directory name
description: What this skill does and when Claude should use it
license: (optional)         # License identifier or filename
allowed-tools: (optional)   # Pre-approved tools list (Claude Code only)
metadata: (optional)        # Key-value pairs for client-specific properties
---

# Markdown instructions follow...
```

### Progressive Disclosure (Three Levels)

1. **Metadata** (name + description) — always in context for skill discovery
2. **SKILL.md body** — loaded when the skill is triggered
3. **Bundled resources** (scripts/, references/) — loaded on demand as needed

Reference files larger than ~10KB should include grep patterns in SKILL.md so Claude can locate relevant sections without loading the entire file.

## Plugin Marketplace

The repository is structured as a Claude Code plugin marketplace (`.claude-plugin/marketplace.json`) with two plugin bundles:

- **document-skills**: PDF, Word, Excel, PowerPoint capabilities (source-available, proprietary license)
- **example-skills**: All other skills (open source, Apache 2.0)

Install via Claude Code:
```
/plugin marketplace add anthropics/skills
/plugin install document-skills@anthropic-agent-skills
/plugin install example-skills@anthropic-agent-skills
```

## Key Conventions

### Naming

- Skill directories: lowercase with hyphens (e.g., `slack-gif-creator`)
- Skill names in frontmatter must match their directory name exactly
- Python scripts: snake_case (e.g., `gif_builder.py`)
- Bash scripts: kebab-case or descriptive names (e.g., `init-artifact.sh`)

### Writing Style for SKILL.md

- Use third-person for descriptions: "This skill should be used when..." (not "Use this skill when...")
- Use imperative form for instructions: "Create the file" (not "You should create the file")
- Be specific about when Claude should trigger the skill in the `description` field

### Resource Organization

- `scripts/` — Deterministic, reusable executable code
- `references/` — Large documentation intended for selective loading
- `assets/` — Templates, fonts, icons used in skill output
- `examples/` — Demonstration files showing expected output

### Licensing

- Example skills: Apache 2.0 (see LICENSE files in individual skill directories)
- Document skills (`document-skills/`): Source-available, proprietary license
- Third-party attributions: See `THIRD_PARTY_NOTICES.md`

## Per-Skill Dependencies

There is no top-level package manager. Each skill manages its own dependencies:

| Skill | Key Dependencies |
|-------|-----------------|
| slack-gif-creator | pillow, imageio, imageio-ffmpeg, numpy |
| mcp-builder | anthropic>=0.39.0, mcp>=1.1.0 |
| artifacts-builder | Node.js 18+, pnpm, Vite, React, Tailwind CSS, shadcn/ui |
| webapp-testing | Playwright |
| document-skills/xlsx | LibreOffice (for formula recalculation) |
| document-skills/docx | pandoc (for text extraction) |
| document-skills/pdf | pypdf, pdfplumber |

## Build & Test

There is no centralized build system, test suite, or CI/CD pipeline. This is a documentation-first repository. Individual skills may contain:

- **Validation scripts**: `skill-creator/scripts/quick_validate.py` and `package_skill.py`
- **Init scripts**: `artifacts-builder/scripts/init-artifact.sh`, `skill-creator/scripts/init_skill.py`
- **Bundling**: `artifacts-builder/scripts/bundle-artifact.sh` (produces single-file HTML)

To validate a skill:
```bash
python skill-creator/scripts/quick_validate.py <skill-directory>
```

To scaffold a new skill:
```bash
python skill-creator/scripts/init_skill.py <skill-name>
```

## Working With This Repository

### Adding a New Skill

1. Create a directory with the skill name in lowercase-hyphen format
2. Add a `SKILL.md` with required YAML frontmatter (`name` and `description`)
3. Add optional `scripts/`, `references/`, `assets/`, `examples/` subdirectories as needed
4. If the skill should be part of the marketplace, add its path to `.claude-plugin/marketplace.json` under the appropriate plugin bundle
5. Validate with `quick_validate.py`

### Modifying an Existing Skill

- The `SKILL.md` is the single source of truth for skill behavior
- Keep instructions concrete with examples; avoid vague guidance
- When adding large reference files (>10KB), include grep-able patterns in SKILL.md
- Test changes by using the skill in Claude Code or Claude.ai

### Key Files to Understand

- `agent_skills_spec.md` — The formal specification that all skills must follow
- `skill-creator/SKILL.md` — Comprehensive guide on skill creation best practices
- `.claude-plugin/marketplace.json` — Plugin registry defining which skills belong to which bundle
- `template-skill/SKILL.md` — Minimal example to start from
