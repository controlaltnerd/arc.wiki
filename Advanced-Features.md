# Advanced Features

Once you're comfortable with the basics of ARC, you can leverage other features for an even better agentic experience.

## Persistent Memory

Each initialized project includes a persistent memory file at `.github/instructions/memory.instructions.md` that agents reference across sessions.

### Organization

Memory is divided into seven areas:

- Project Brief
- Product Context
- System Patterns
- Tech Context
- Active Context
- Progress
- User Preferences

### Using Memory

Agents automatically retrieve their memory at the start of each session and update it after major work is completed.

You can also use the `/remember` prompt (detailed below) to have an agent update the memory with specific information. This creates an knowledge base directly in the repository that grows with your project.

## Skills System

ARC includes a skills system for portable, task-specific capabilities that agents load on-demand, following the [Agent Skills open standard](https://agentskills.io/specification).

See [[Skills]] for comprehensive documentation on how skills work, how to create them, and how they integrate with ARC.

## Commands

The `.github/prompts/` directory contains prompt files that enable users to issue commands to an agent. Commands function similarly to macros, automatically expanding into a prompt containing the full contents of the file. This makes it easy to build reusable prompts to support common workflows with consistent results.

### Running Commands

Commands from prompt files can be run by typing `/` followed by the name defined in the frontmatter of the file.

### Built-In Commands

These commands are included with ARC by default:

| Command | File | Result | Example |
| ------- | ---- | ------ | ------- |
| `end-session` | `end-session.prompt.md` | Finalizes the current work session, prompting the agent to generate relevant documentation and create a commit for work completed during the session. | `/end-session` |
| `remember` | `memory.prompt.md` | Updates persistent memory. Allows you to leverage agentic memory to store project knowledge, user preferences, and more. | `/remember The API has a rate limit of 5 requests per minute for all POST requests.` |

Commands can be accompanied by additional information, which can be processed by the agent in various ways depending on the prompt file's instructions.

For example, `/remember I prefer naming files with camel case` will tell the agent to remember that fact, and if no text is provided, it is instructed to ask the user what it should remember.

Note that if a prompt file does not specify what should be done with additional text, the agent may make a best guess for what to do with it, and your results may vary depending on the context.

[VS Code provides support](https://code.visualstudio.com/docs/copilot/customization/prompt-files) for argument hints and other features to enhance the usefulness of prompt files.

### Creating Custom Prompts

You can create your own prompt files in the same directory. You can even define a function within the file and include in the instructions that the text be treated as an argument for the function.

**Example of a simple custom prompt:**

```yaml
---
name: code-review
---

Please review the following code for:
1. Adherence to project patterns
2. Performance implications
3. Security concerns
4. Documentation completeness
```

**Example of a custom prompt with parameters:**

```yaml
---
name: generate-test
argument-hint: "Enter the function name to test (optionally specify test framework)"
---

Generate comprehensive unit tests for the function `${input:function_name}` using the test framework `${input:test_framework:pytest}`.

Context:
- Current file: ${file}
- Selected code: ${selection}
- Project root: ${workspaceFolder}

Requirements:
1. Include happy path and edge cases
2. Test error handling and exceptions
3. Follow project testing patterns from memory
4. Use ${input:test_framework:pytest} syntax and conventions
5. Place test file in tests/ directory with test_ prefix
6. Include appropriate fixtures and parametrize decorators where applicable
```

This example makes use of VS Code's variable syntax:
- `${input:variableName}` - Captures values from the chat input field
- `${input:variableName:defaultValue}` - Uses a default value if the user does not provide one
- `${selection}` - References the currently selected code
- `${file}` - References the current file path
- `${workspaceFolder}` - References the workspace root

Learn more about how prompt files work and how to structure them by reading [VS Code's documentation](https://code.visualstudio.com/docs/copilot/customization/prompt-files).

## Rules

Rules are the primary way to establish project-specific guidelines for agents. They provide context-specific guidance that shapes agent behavior and decision-making.

### How Rules Work

Rules are defined by instruction files stored in `.github/instructions/`. (Technically, `AGENTS.md` and `copilot-instructions.md` can be considered instruction files as well, but those are largely static after ARC is initiated.)

Instruction files are conditionally applied based on file type or location using glob patterns described in the instruction file's frontmatter. For example, if editing a Python file should follow certain rules that don't apply to other file types, you might have an instruction file `python.instructions.md` with the following frontmatter:

```yaml
---
name: Python
description: Python-specific editing rules
applyTo: "**/*.py"
---
```

Note that instruction files are generally only used when creating or modifying files.

### Built-In Rules

ARC includes built-in instruction files by default:

| File | Purpose |
| ---- | ------- |
| `memory.instructions.md` | Persistent project memory organized by topic |

### Creating Custom Instruction Files

You can create additional instruction files to guide agents on project-specific topics. The key is clarity and specificity.

**Structure for an instruction file:**

```markdown
---
name: "Name"
description: "These are example rules."
applyTo: "**"
---

## Overview
Brief description of what this instruction file covers.

## Guidelines
- Key principle 1
- Key principle 2
- Key principle 3

## Examples
Where it may be helpful, provide concrete examples of correct and incorrect approaches.
```

**Example: Creating a database instructions file**

``````markdown
---
name: "Database Patterns"
description: "Rules to follow for working with SQL"
applyTo: "**/*.sql, **/*.py"
---

## Guidelines
- All queries must use parameterized statements to prevent SQL injection
- Queries should be optimized for the expected data volume
- Always include proper error handling for connection failures

## Example of a Correct Query Pattern
```python
def get_user_by_email(email: str) -> Optional[User]:
    """Fetch user by email with proper error handling."""
    try:
        query = "SELECT * FROM users WHERE email = ?"
        result = db.execute(query, (email,))
        return User.from_row(result)
    except DatabaseConnectionError as e:
        logger.error(f"Database connection failed: {e}")
        raise
```
``````
