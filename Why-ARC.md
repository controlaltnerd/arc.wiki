# Why ARC?

This project was born out of my frustration with setting up Copilot to help with tasks in VS Code. Having to type out all my requirements and needs to provide Copilot with sufficient context was time-consuming, and I often forgot about some detail that resulted in unnecessary iterations to get code to the state I wanted.

I started saving common instructions for a project to a Markdown file that I'd have Copilot read, which I moved to `AGENTS.md` when VS Code added support for it. But I still had issues with things like agents getting off track, doing too much at once, and overwhelming me with information.

I expanded into other Markdown files to store things like specifications, roadmaps, and work logs. Soon, ARC began to take shape as a tool to provide guardrails to LLMs and standardize their behavior as much as possible.

## The Problem

Working with LLMs "out of the box" on code projects presents several challenges:

- **Setup overhead** - Having to repeatedly provide context wastes time and tokens
- **Unpredictability** - Agents tend to drift from the intended task, work on multiple things at once, or over-explain
- **Information overload** - Verbose outputs make it hard to track what actually happened, and they're exhausting to read
- **Inconsistency** - Without clear guidelines, agent behavior varys from one session to the next
- **Memory loss** - Each session requires re-explaining project context and decisions

## The Solution

ARC provides a structured framework that:

- **Defines standards** - It sets clear expectations for all agents
- **Preserves context** - Persistent memory and project specifications carry knowledge across sessions
- **Enables focus** - Token-conscious behavior and .agentignore help to avoid distractions
- **Enforces documentation** - ARC requires systematic recording of decisions and work
- **Scales collaboration** - Agents are organized into specific roles with clear handoff points
- **Maintains control** - Multiple work modes enable a range of autonomy

The result is that agents behave more like professional team members and less like chaotic autocomplete systems.
