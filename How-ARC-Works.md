# How ARC Works

1. When ARC is initialized in a project, the agent reads `SEED.md`, customizes and deploys ARC into the project files, and cleans up its install directory
2. Agents use `AGENTS.md`, `SPEC.md`, and `copilot-instructions.md` as their operational guides, along with various rules and commands when relevant
3. All work is documented, tracked, and organized by agents
4. Additional knowledge acquired over the life of a project is stored long-term in a persistent memory file

## Loading ARC

In VS Code, ARC is integrated into the IDE's agentic features, so ARC is loaded as soon as the first prompt in a new Copilot chat is sent:

1. `copilot-instructions.md` in the `.github` directory is automatically read and prepended to the first prompt.
2. That file informs the model about its core abilities within the repository, such as memory, skills, summoning and orchestrating agents, and how to generally behave.
3. The model is first instructed to read `AGENTS.md` and to take note of its memory file.
4. `AGENTS.md` provides the model with information about the repository such as conventions to follow, key content to be aware of, what users expect of agents, which agents are currently active, and project-specific terminal commands available to use.
5. The model is then directed to review `SPEC.md`, which details the project specifications, such as file organization, project goals, various technical details, and documentation requirements.
6. At this point, the model is left to its own discretion for further review, and will generally explore the remaining ARC files and the repository at large. The Coordinator will be activated and ARC is now loaded into its context, effectively enabling it for the duration of the work session.

In other environments, ARC may be loaded in a less efficient way, and some features may not be available or may not work exactly as intended.

## Example Workflow

A work session involving ARC might look like:

1. The user asks for a feature, bug fix, or other work
2. The Coordinator agent receives the request
3. The Architect analyzes the ROADMAP to find related items:
   - If found in `Committed Backlog` or `In Review`, the Architect creates or refines a test specification
   - Test specification is presented to the user for approval
4. Upon user approval, the Coordinator engages the Coder to implement based on the approved test specification
5. The Coder reads the test spec, writes tests, then implements code to pass those tests
6. All changes and future plans are documented for both agent and human reference
7. The user always knows what was done, why it was done, what was tested, and what's planned next
