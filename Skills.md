# Skills

Agent Skills are portable, task-specific capabilities that agents load on-demand. Unlike instructions (always applied), agents (persona-based), or prompts (single-use), skills provide specialized workflows with supporting resources. Skills are designed to work across any IDE or LLM platform that supports the Agent Skills standard.

## What Are Skills?

A skill is made of a self-contained directory with focused instructions and supporting resources. Think of skills as "how-to guides" for agents; they explain *how* to do something specific, but they're loaded only when needed.

Each skill contains:
- **SKILL.md** (required) - Instructions and guidelines for the skill
- **scripts/** (optional) - Automation helpers or utility scripts
- **references/** (optional) - Additional documentation, guides, or examples
- **assets/** (optional) - Templates, data files, images, or other resources

### Built-In Skills in ARC

ARC includes several skills out of the box in `.github/skills/`:

- `arc-init` - Session initialization skill that gathers context at startup
- `adr` - Process for creating architectural decision records
- `git-commit` - Workflow for creating semantic version commits
- `git-branch` - Strategy for branching and branch naming
- `git-push` - Process for pushing changes to remote
- `memory` - Guidelines for managing persistent memory between sessions
- `test-spec` - Guidelines for creating test specifications
- `work-session` - Workflow for generating session documentation

#### The arc-init Skill

The `arc-init` skill runs automatically at the start of each work session to establish consistent context. It performs several key initialization tasks:

**Git Configuration**
- Retrieves and verifies your git username and email
- Identifies the current branch name
- Locates the repository root directory
- Validates git configuration completeness

**Dependency Management**
- Scans all skills in the project for Python dependencies
- Automatically checks if required packages are installed
- Installs missing dependencies from skill requirements
- Ensures agents have necessary tools available from the start

**Branch Status Reporting**
- Reports whether the current branch is synced with remote
- Identifies four possible states:
  - **Synced** - Branch is up-to-date with remote
  - **Ahead** - Local commits not yet pushed
  - **Behind** - Remote commits not yet pulled
  - **Diverged** - Both local and remote have unique commits

**Session Context Persistence**
- Gathers and caches initialization data
- Makes context available throughout the entire work session
- Reduces redundant configuration checks during the session

This skill ensures that every work session begins with consistent, verified context about the project environment and git status.

## Skills vs. Other ARC Components

| Component | Scope | Content | When Loaded | How Invoked |
|-----------|-------|---------|-------------|------------|
| **Instructions** | Always applied | Guidelines only | At session start | Automatic |
| **Agents** | Persona-based | Role + behaviors | On-demand | `@agent-name` |
| **Prompts** | Single workflows | Reusable instructions | On-demand | `/command-name` |
| **Skills** | Task-specific | Instructions + resources | On-demand | Auto-detected or manual |

Skills are the only ARC component designed to be shared across projects and LLM platforms while maintaining full compatibility through the open standard.

## How ARC Leverages Skills

ARC uses skills to encapsulate specialized workflows that were previously embedded in agent instructions. This approach provides several benefits:

### 1. Progressive Disclosure
Skills use progressive disclosure to minimize token usage:

```
Discovery Phase (metadata only)
    ↓
Agent ingests frontmatter from all SKILL.md files at startup
Contains: name, description, when to use
    ↓
Loading Phase (when relevant)
    ↓
Agent loads full SKILL.md instructions when needed
    ↓
Resources Phase (on-demand)
    ↓
Scripts, references, assets load only when referenced
```

This means agents know what skills are available without loading every skill's full instructions into context. Only relevant skills are fully loaded, saving tokens and improving efficiency.

### 2. Modularity
Specialized capabilities are extracted from agent instructions into discrete, manageable units. This makes it easier to:
- Update a skill without modifying agent files
- Reuse the same skill across multiple agents
- Test and document workflows independently
- Keep agent files focused on orchestration

### 3. Portability
Skills follow the [Agent Skills open standard](https://agentskills.io/specification), meaning they work across:
- **IDEs**: VS Code, JetBrains IDEs, Cursor, and others
- **LLMs**: Claude, GPT, Gemini, local models, and more
- **Platforms**: Any environment that supports the standard

This makes skills more valuable than project-specific instructions—they can be shared, reused, and maintained once but deployed everywhere.

## Skill Structure

All skills follow a consistent directory structure:

```
.github/skills/
└── skill-name/
    ├── SKILL.md                # Required: skill definition with frontmatter
    ├── scripts/                # Optional: automation helpers
    │   ├── setup.sh
    │   └── helper.py
    ├── references/             # Optional: additional documentation
    │   ├── guide.md
    │   └── examples.md
    └── assets/                 # Optional: templates, data files, images
        ├── template.md
        └── data.json
```

### SKILL.md Format

Each skill starts with YAML frontmatter containing metadata:

```yaml
---
name: git-commit
description: Create semantic version commits with proper formatting and message structure
---
```

Followed by the main skill content in Markdown format.

### Naming Conventions

- **Skill directory**: lowercase with hyphens (e.g., `webapp-testing`, `db-migration`)
- **Skill name in frontmatter**: must match directory name exactly
- **Maximum length**: 64 characters for skill name
- **Descriptive names**: Clearly indicate what the skill does

## Creating New Skills

### Step 1: Define the Structure

Plan what your skill will contain:

- **Instructions only**: Simple skills with just SKILL.md
- **With scripts**: Add `scripts/` for automation helpers
- **With examples**: Add `references/` for extended documentation
- **With templates**: Add `assets/` for templates or data files

### Step 2: Write the Skill

Create your skill directory and SKILL.md file. You can leverage the `create-skill` skill to have an agent help you, or you can review that skill and the associated template in its `assets` directory to create your new skill manually.

### Step 3: Add Resources (Optional)

If your skill is complex, organize supporting materials in subdirectories:

**scripts/**
- Automation helpers, utilities, and other executable scripts that agents can run.

**references/**
- Extended documentation, guides, examples, or detailed information that may not need to be loaded every time a skill is used.

**assets/**
- Templates, data files, configuration examples, and other static resources agents may need.

## Using Skills

### Built-In Skills

ARC agents automatically recognize and load built-in skills from `.github/skills/`. Agents will:

1. Ingest frontmatter from all SKILL.md files at startup
2. Load relevant skills based on the current task
3. Follow skill instructions as a framework for the work

### Creating Custom Skills for Your Project

Add project-specific skills to `.github/skills/`:

```
.github/skills/
├── [built-in ARC skills]
└── your-custom-skill/
    └── SKILL.md
```

Your custom skills will be treated the same as built-in skills and available to all agents.

### Referencing Skills in Instructions

When writing agent or instruction files, you can reference skills:

```markdown
When deploying the application, follow the deployment-checklist skill.
```

Agents will load and reference the skill as needed.

## Finding and Sharing Skills

### Community Skills

ARC users can share and discover skills through:

- **[github/awesome-copilot](https://github.com/github/awesome-copilot)** - Community collection of skills and resources
- **[anthropics/skills](https://github.com/anthropics/skills)** - Reference implementations and examples

### Security Considerations

When adopting shared skills:

✓ **Do**:
- Review skill instructions before use
- Check skill source and maintainer reputation
- Test in a non-production environment first
- Keep shared skills in version control for auditing

✗ **Don't**:
- Use skills from untrusted sources
- Run unfamiliar scripts without review
- Commit secrets or credentials in skills
- Store sensitive data in skill assets

## Best Practices

### Keep SKILL.md Focused

- **Aim for under 500 lines** - If longer, move detailed material to `references/`
- **Clear sections** - Use consistent headings and organization
- **Examples**: Include concrete examples of when and how to use the skill
- **Progressive detail**: Start with overview, move to specifics

### Descriptive Frontmatter

```yaml
---
name: api-testing
description: Test REST APIs with validation, error handling, and performance checks
---
```

### Version Skills Over Time

As your skills evolve:

- Update the skill instructions
- Add improvements to scripts
- Expand reference documentation
- Maintain backward compatibility where possible

### Link Between Components

Skills work best when integrated with other ARC components:

- **From agents**: Agents reference skills when their expertise is needed
- **From prompts**: Prompt files can reference skills as procedures
- **From memory**: Document which skills are important to your project
- **From ROADMAP**: Note which skills enable roadmap items

## Official Specification

ARC skills are built on the **Agent Skills open standard** maintained by the open-source community. This standard ensures compatibility across platforms.

**Read the full specification**: https://agentskills.io/specification

---

For more on how skills integrate with ARC, see [[Advanced Features]] and [[Key Components]].
