# Work Modes

ARC provides three work modes that control how much autonomy agents have and how often they check in with you.

## Autonomous

Autonomous agents work independently with maximum automation. The Coordinator invisibly consults specialized agents to plan and implement work, only pausing to request approval before pushing commits.

**Best for:**
- Experienced users who understand ARC well
- When you want to move quickly
- Well-established projects with clear patterns
- When you trust the agent context

**Typical workflow:**
1. The user makes a request
2. The Coordinator consults specialized agents internally
3. Agents plan and implement
4. Approval is requested only for commits

## Supervised (Default)

Supervised agents provide a balanced approach with explicit handoff points. The Coordinator presents "Write Code," "Commit Changes," and other action buttons between agent transitions, giving you visibility and control over major decisions while still allowing agents to handle planning and documentation automatically.

**Best for:**
- Most users and use cases
- Good balance of speed and oversight
- Building confidence in agent behavior
- Complex tasks requiring review

**Typical workflow:**
1. The user makes a request
2. The Coordinator presents planning, asks for approval
3. Agent implements, presents code for review
4. Agent documents and creates commits
5. The user approves commits

## Orchestrated

Orchestrated agents give you maximum control, where every agent transition requires manual approval. Use this mode when you want to review and approve work at every step, or when onboarding new workflows where careful oversight is needed.

**Best for:**
- New agents or unfamiliar workflows
- High-risk changes requiring careful oversight
- Learning how ARC works
- Critical systems or sensitive code

**Typical workflow:**
1. The user makes a request
2. The Coordinator presents analysis, waits for approval
3. Each agent transition requires explicit approval
4. You approve every step and output

## Switching Modes

At the start of each work session, the Coordinator informs you of the current work mode and asks if you'd like to continue, switch modes, or learn more about the available options.

You can also explicitly request a mode change at any time during an active session.

## Work Mode Storage and Team Coordination

Your work mode preference is stored in `.github/instructions/user-settings.instructions.md`, which is **local to your machine and should never be committed** to version control.

If work mode were stored in version control, team members with different settings would constantly override each other's preferences, creating merge conflicts and wasting tokens on configuration corrections.

**Only allow this file to enter version control if you are the only one who uses ARC in your repository.**

## Choosing Your Mode

| Factor | Autonomous | Supervised | Orchestrated |
|--------|------------|------------|--------------|
| Speed | Fast | Medium | Slow |
| Control | Low | Medium | High |
| Oversight | Minimal | Good | Continuous |
| Trust Required | High | Medium | Low |
| Best for Learning | No | Yes | Yes |
| Production Ready | Yes | Yes | No |

Start with **Supervised** mode if you're new to ARC. As you become more familiar with how agents behave, try moving to a less supervised setting. You can always switch back if you want more control.
