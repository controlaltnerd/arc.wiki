# Environments

ARC is a essentially a collection of Markdown files organized in a way that enables an LLM to use them as a sort of natural-language program. And while an LLM should be able to simply parse them and implement ARC's functionality on the fly, there are two problems with that approach:

1. It bypasses the token conservation inherent to ARC's design, and depending on the model may cause context overflow.
2. Some features work best with support from the agent's environment (and others require it).

Also, depending on the setup of the environment in which an LLM operates, you may find that some features do not work exactly as intended. ARC is designed to be as setup-agnostic as possible, but due to rapidly evolving feature sets and competing attempts to develop a standard for agentic control, ARC is forced to be somewhat opinionated.

The current version of ARC operates best in Visual Studio Code with the GitHub Copilot Chat extension serving as the LLM interface. For other setups, the section below is an ongoing effort to document ARC features and how they differ in operation under various conditions.

**Check back soon for updates.**