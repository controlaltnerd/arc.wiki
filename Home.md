# Welcome to ARC - Agentic Runtime Conventions

ARC is an open-source framework for deploying a team of persistent agents in IDEs with a focus on restraint and quality.

- You'll need Visual Studio Code v1.108.0 or greater, or some features may not be available or work properly.
- You'll also need the [GitHub Copilot Chat extension](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat) for VS Code (most recent version available, connected to an LLM provider)
- LLM capable of tool calling

## Maximum Compatibility

ARC runs on Markdown files, and while LLMs with file-reading abilities in an environment can simply ingest those files and do its best to follow the instructions within, ARC is designed to work with agentic features found in IDEs and will perform much more efficiently in the proper environment.

In an environment without support for features that ARC relies on, such as commands, an agent may still be able to figure out what you are attempting when you prompt it with `/end-session`, but it will likely spend many more tokens searching files to look for an explanation of your intent. It also might miss some relevant details by expanding its context so broadly.

An agent may also be limited in what it can do simply due to the lack of tooling or permissions available in its environment, or the model that is used. If you want to learn more about compatibility, take a look at [[Environments]] and [[Models]].

## Getting Started

Once you have the ARC repository cloned to a dirctory named `ARC` at your project root, you can install it into your project with the following prompt:

```plain
Review SEED.md and carefully follow the instructions within it. Please refer any questions you have to me.
```

In existing projects, the seed agent will review all files and customize ARC according to the seed instructions. In new projects, the agent will work with you to customize ARC.

After ARC is installed:

- Read through common questions in the [[FAQ]].
- Take a look at [[how ARC works]] under the hood.
- Learn [[why ARC]] was created.
