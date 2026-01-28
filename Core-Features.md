# Core Features

ARC's focus is on consistent behavior and strong documentation to enable agents to act as effective members of the user's team.

## Standardized Behavior

Agents follow core behavioral standards defined in `.github/copilot-instructions.md` unless otherwise instructed:

### Reading Files
- At the beginning of a chat session, agents check `.agentignore` for files they should avoid reading
- Reading only necessary files helps to keep the context window small and avoid hallucinations
- Agents make context-based decisions about what to read

### Output Style
- Chat messages are kept minimal and focused, both to reduce noise in chat and to minimize token usage
- Details are saved for session documentation
- Results are presented clearly without verbosity

### Token Conservation
- At each interaction, agents evaluate whether the user's intent is for them to act, respond, or just absorb information
- Unnecessary output is avoided to reduce token waste

### Debugging
- Lessons learned by an agent are documented in work session summaries
- Issues and their resolutions become part of ARC's memory
- Patterns are recognized and noted for future sessions

### Boundaries
- Agents always write files according to user instructions and follow style guidelines and examples
- Agents always ask before making major changes to existing files
- Agents never edit config files, commit secrets, or bypass handing off work to other agents
- Agents never skip the session finalization workflow

## Work Tracking

ARC provides users with a quick way to review work status:

- **CHANGELOG.md** - Keeps track of completed work with semantic versioning
- **ROADMAP.md** - Manages planned and suggested work organized by priority
- **TESTS.md** - Indexes test specifications and their current status

This makes it easy to see at a glance what's been done, what's coming next, and what's being tested without having to scan commit history or review individual commits.

**Note**: If you do work on your own on a roadmap item and don't update these files accordingly, an agent in a future work session will likely realize it and make the appropriate updates, but like everything else an LLM does, it costs tokens. Best practice is to make those updates yourself.

## Test-Driven Development (TDD)

ARC integrates test-driven development as a core practice using a two-layer approach: human-readable specifications paired with language-specific test implementations:

**Layer 1: Test Specifications (Human-Readable)**
- Created in `docs/tests/` using Given/When/Then format before any code is written
- Language-agnostic Markdown that users can review and approve
- Serve as acceptance criteria and clear definition of "done"

**Layer 2: Actual Test Implementation**
- The Coder implements language-specific tests (JavaScript, Python, etc.) based on the approved specifications
- Tests are written first, then code is implemented to pass them
- Test files link back to their specifications for full traceability

**Workflow Integration:**
- **ROADMAP alignment** - Test specs are only created for work in `Committed Backlog` or `In Review` status, never for speculative items
- **User approval** - Markdown test specs are reviewed and approved by the user before implementation begins
- **Test catalog** - `TESTS.md` provides a real-time quality dashboard showing which tests pass/fail and overall coverage
- **Lifecycle** - Test specs are updated when work status changes (Committed Backlog → In Review → In Progress → Done)

This approach ensures:
- Clear definitions of what "done" looks like before work starts
- Users approve behavior expectations in readable Markdown before implementation
- A traceable path across roadmap → test spec → actual tests → implementation
- Documentation that doesn't turn stale as behavior changes
- Quality visibility at a glance regardless of implementation language
- At-a-glance quality visibility

## Work Session Documentation

Every work session generates structured documentation that includes:

- **Auto-population** - Key details are automatically captured in pre-defined fields and structures
- **Technical details** - What was changed and why
- **Compliance analysis** - Whether changes meet project standards
- **Verification log** - Commands run, test results, deployment status

This creates a persistent record of all work and decisions.

### Commits and Documentation Catch-22

The work session process involves two distinct phases to avoid infinitely recursive commit tracking:

**Phase 1: Code Commits**
- All code and feature changes are prepared by the @maintainer
- The commit is created and passed to the user for approval before it is pushed to remote
- The final code commit hash is captured
- This hash is recorded in the work session summary

**Phase 2: Documentation Commits**
- The @librarian generates the work session summary using the code commit hash from Phase 1
- The work session summary, CHANGELOG updates, and memory updates are created and passed to the user for approval
- These documentation files are committed as a separate, "housekeeping" commit

The work session summary tracks *code work only*. It does not track its own commit hash. This ensures there's no circular dependency where a document would need to reference its own commit before it exists.

## Architectural Decision Records (ADRs)

ARC supports formal ADR creation for tracking major technical decisions:

- **Automatic numbering** - ADRs are numbered sequentially
- **Status tracking** - Proposed, Accepted, Rejected, or Deprecated
- **Rich structure** - Includes context, decision, rationale, benefits, drawbacks, consequences, and alternatives
- **Linking** - ADRs reference ROADMAP items for traceability

## Session Completion Workflow

ARC has a structured workflow for ending work sessions to ensure that nothing is left unfinished:

### Termination Signals
You can signal the end of a work session with phrases like:
- "I'm done working"
- "Let's wrap up"
- "End session"
- "I'll take it from here"

You can also use the command `/end-session`.

In some cases where your intent seems unclear, the agent may ask if you would like to commit your work and generate session documentation. **Only users can signal the end of a session.** Agents cannot end sessions autonomously, to ensure a human is always in the loop.

### Final Workflow
Upon session end, agents follow this sequence:

1. **Verify completion** - all requested work is complete
2. **Commit code changes** - @maintainer commits any uncommitted code work
3. **Capture commit hash** - the final code commit hash is recorded
4. **Generate summary** - @librarian creates work session summary using the code commit hash
5. **Create ADRs** - any major decisions are formally documented as needed
6. **User review** - user approves the work session summary
7. **Document commits** - work session summary and CHANGELOG are committed as housekeeping
8. **Update memory** - persistent memory is updated with progress and learning

**Important**: Steps 2-3 happen before the documentation is created (step 4), ensuring the work session summary can reference the code commit without circular dependency.

## Agent Roles

ARC defines a basic set of specialized agents, each with specific expertise and handoff relationships:

### Coordinator
The central orchestrator who receives user requests, consults specialized agents, and manages workflow transitions.

### Architect
The Architect designs systems and plans implementations through active collaboration with users. It analyzes ROADMAP items to identify related work, creates test specifications for items in `Committed Backlog` or `In Review` status, and handles high-level planning and decision-making. The Architect ensures test specs are reviewed and approved by users before implementation begins.

### Coder
The Coder implements features and handles general programming tasks.

### Maintainer
The Maintainer manages all version control operations.

### Librarian
The Librarian maintains all documentation.

### Agent Communication
Agents use the `runSubagent` tool for invisible consultation (used in Autonomous/Supervised modes) or handoff buttons for explicit user-prompted transitions (used in Orchestrated mode). This makes sure that work flows smoothly between specialized agents without unnecessary steps.
