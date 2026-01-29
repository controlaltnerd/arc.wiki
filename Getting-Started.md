# Getting Started with ARC

## Compatibility

ARC is a structured set of Markdown files, and theoretically should be compatible with any IDE that supports LLM agents and Markdown. However, ARC currently makes use of some features in **Visual Studio Code** that may not be available in other environments.

The standards around agentic control are constantly evolving, and ARC will be frequently updated to follow the standards that appear to be gaining widespread adoption. Future updates may also include support for features specific to other environments where agents may be deployed.

## Prerequisites

- Visual Studio Code (v1.108.0 or greater is needed or some features may not be available or work properly)
- [GitHub Copilot Chat extension](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat) for VS Code (most recent version available, connected to an LLM provider)
- LLM capable of tool calling
  - If you have a GitHub Copilot subscription, it will provide access to a number of compatible models
  - If you have an OpenAI (ChatGPT), Anthropic (Claude), or Gemini subscription, they [can all be directly used](https://code.visualstudio.com/docs/copilot/customization/language-models#_add-a-model-from-a-built-in-provider) with the Copilot Chat extension, and many of their models are tool-capable
  - Local LLMs can be used, too!
  - Any model that you connect to the Copilot Chat extension that is not capable of tool calling will not be shown in the model picker when in agent mode

## Basic Installation

ARC is installed into a project by copying the `src` directory into the root of your project and renaming it `ARC`, then prompting Copilot to initialize it. In existing projects, the seed agent will review all files and customize ARC according to the seed instructions. In new projects, the agent will work with you to customize ARC.

### Installation Steps

1. Copy the `src` directory into the root of your project and rename it to `ARC`.
2. Update line 20 of `SEED.md` with the project/repository purpose.
3. Review lines 22-28 of `SEED.md` and do ONE of the following to provide Copilot with instructions on project knowledge:
   - **Keep lines 22-24** - Good for a new project that already has written documentation specifying its scope and constraints
   - **Keep line 26** - Good for a new project that does not yet have a defined specification
   - **Keep line 28** - Best for an established project, or when you don't want to write out your own `SPEC.md` file

4. Run the following prompt with Copilot:
   ```plain
   Review SEED.md and carefully follow the instructions within it. Please refer any questions you have to me.
   ```

5. When ARC has finished installation, review `.agentignore` and add any files there that you want agents to avoid reading. The purpose of this is primarily to focus an agent's attention, but in very large repositories or repositories in which an agent has generated a large amount of documentation, the purpose of `.agentignore` can also be to avoid overflowing an LLM's context window, which causes hallucination.

The agent will wait for you to confirm that you're satisfied with the installation and ask you for permission to clean up, deleting the install files.

### Manual Review

Just as with any other output from an LLM, you should review the installation when it is complete. In VS Code, all files modified by Copilot are marked with a dot surrounded by a rounded square, and when you open one it will show diffs with red and green highlights, along with "Keep" and "Undo" buttons to the right of each diff. Review all customizations to make sure you're satisfied with the installation.

Currently, ARC contains about 65 files that will get copied into your repository, mostly under the `.github` directory. Most of those files will be copied without modification, and you don't need to review them. The following files will be customized at installation and should be reviewed:

- `AGENTS.md`
- `SPEC.md`
- `/docs/work-sessions/001-SEED-SUMMARY.md`

## Next Steps

Once installation is complete, familiarize yourself with:
- [[Work Modes]] - Choose how autonomous you want agents to be
- [[Key Components]] - Understand the file structure ARC creates
- [[Core Features]] - Learn about ARC's main capabilities
