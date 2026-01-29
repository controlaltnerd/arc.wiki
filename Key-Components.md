# Key Components

ARC is divided into various components to control various aspects of agent behavior and maintain project context:

| File | Purpose | Location |
| ---- | ------- | -------- |
| `.agentignore` | Prevents agents from reading unnecessary files, reducing token usage and focusing attention. Follows the [same format as `.gitignore`](https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository#_ignoring). | `/` |
| `SEED.md` | Initial guide that ARC follows to install itself into a project. Auto-deleted after initialization. | `/` |
| `AGENTS.md` | Details repository structure, project conventions, installed agents available commands. Unique to each project. | `/` |
| `SPEC.md` | Technical specification documenting the project's purpose, architecture, and functionality. Can be provided by the user or generated during installation. | `/` |
| `CHANGELOG.md` | Tracks all changes using semantic versioning and work session documentation. | `/` |
| `ROADMAP.md` | Manages planned work items organized by priority and status. | `/` |
| `copilot-instructions.md` | Bootstrap instructions for agents entering the repository. Defines core behavioral standards. | `.github/` |
| `*.agent.md` | Contains individual agent roles with their responsibilities and expertise areas. | `.github/agents/` |
| `memory.instructions.md` | Persistent project knowledge and shared context that should be committed to version control. | `.github/instructions/` |
| `user-settings.instructions.md` | Personal preferences and work mode choices for individual developers (local-only, NOT committed). | `.github/instructions/` |
| `*.instructions.md` | Context-dependent rules for agents to follow in addition to the core instruction files. | `.github/instructions/` |
| `*.prompt.md` | Reusable prompts for common agentic workflows. Can be invoked with `/` commands. | `.github/prompts/` |
| `SKILL.md` | Portable, task-specific capabilities that agents load on-demand. Includes instructions, scripts, and supporting resources. | `.github/skills/*/` |
| `adr-NNN-XYZ.md` | Architectural decision records for documenting major decisions within a project. | `docs/adr/` |
| `YYYY.MM.DD-description.md` | Work session summaries detailing all efforts related to a single commit. | `docs/work-sessions/` |

## How Components Work Together

The components form an integrated system:

1. **Bootstrap** - `SEED.md` enables the installation process to integrate ARC into your project
2. **Guidance** - `AGENTS.md`, `SPEC.md`, and `copilot-instructions.md` drive core agent behavior, while rules within  `.github/instructions/` provide context-based guidance
3. **Execution** - Agents have access to skills, prompts, and tools
4. **Documentation** - Changes are automatically recorded in `CHANGELOG.md` and session summaries
5. **Memory** - Persistent memory carries context between sessions
6. **Focus** - `.agentignore` and `copilot-instructions.md` keep agents focused and efficient
