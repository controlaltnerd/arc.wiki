# Models

ARC does not require any particular model to operate; any LLM capable of tool-calling should work. In VS Code, the easiest way to get started with ARC is to use a GitHub Copilot subscription, which will provide access to a number of compatible models.

If you have an OpenAI (ChatGPT), Anthropic (Claude), or Gemini subscription, they [can all be directly used](https://code.visualstudio.com/docs/copilot/customization/language-models#_add-a-model-from-a-built-in-provider) with the Copilot Chat extension, and many of their models are tool-capable.

Local LLMs can be used, too! Just note that any model that you connect to the Copilot Chat extension, whether local or cloud-based, that is not capable of tool calling will not be shown in the model picker when in agent mode.

## Usage Strategies

If you have access to multiple models, which is typical with cloud subscriptions, you can optimize ARC for cost savings by splitting types of tasks among different models. It can take some experimenting to figure out what works best for you, but I suggest starting with this split:

| Task Type | Model Size | Examples |
| --------- | ---------- | ------- |
| Documentation | Small | Claude Haiku<br>GPT-5 mini |
| Version Control | Small or Mid-Range | Claude Haiku, Sonnet<br>GPT-5 mini, GPT-5.1 |
| Planning | Mid-Range | Claude Sonnet<br>GPT-5.1 |
| Review/Debugging | Flagship/Large Thinking Model | Claude Opus<br>GPT-5.2 |

Depending on support for YAML frontmatter in an `*.agents.md` file, you can specify which model should control an agent:

```yaml
name: Maintainer
description: Handles version control tasks
model: gpt-5 mini
```

The `model` key provides control of model usage without having to specify the model each time you invoke an agent. Note that if you do not define the model in an agent's file, the currently selected model in the chat window will be used.
