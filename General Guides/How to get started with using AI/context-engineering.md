# Context engineering

Context engineering is the practice of deciding what reaches a [model](what-is-an-llm.md) besides your own [prompt](what-is-prompting.md), and in what shape. Giving the model more material does not improve its answer. The principle is to give it the right material, not more material.

Picture a colleague who knows only what is in a briefing packet you hand them. A short packet with the facts that matter beats a dump of everything you found.

## What ends up in the model's input

When you use a chat interface or an agent, the model receives several kinds of content:

- System or developer instructions set by the product or by the developer.
- Your message.
- Earlier turns of the conversation.
- Files, documents, or snippets attached or retrieved.
- Results returned by tools or by the [harness](chat-vs-agents.md) in an agent setup.

Each item costs space in the [context window](what-is-a-context-window.md) and space in the model's attention. Each item also shapes the answer.

## Why curating that input changes quality

A model weighs what surrounds your question. Irrelevant text raises noise. A long pasted document can bury the actual question. Instructions from different sources can contradict each other. Selecting, trimming, and ordering the material usually beats pasting everything and hoping.

## Common misconceptions

- More context is always better. It is not. Unrelated material can lower accuracy.
- Context engineering is the same as [prompt engineering](prompt-engineering.md). They overlap but differ. Prompt engineering concerns the wording of your instruction. Context engineering concerns what travels alongside it.

## Do this

- Work through the interactive mini-course at https://contextpatterns.com/course/ and complete the "Select, Don't Dump" exercise.
- Follow the walkthrough at https://denimpatel.github.io/interactive-courses/ai/building-with-llms/context-engineering/ to see a model call embedded in a loop.
- Read the introduction at https://huggingface.co/learn/context-course/unit0/introduction for structuring knowledge for code agents.
- Take a task where an LLM gave you a poor answer. Run it twice: once pasting every document you think might help, once pasting only the facts the answer needs. Compare the two answers against what you know to be true and decide which was more accurate.

## Where to next

- [What is a context window?](what-is-a-context-window.md) covers how much material fits.
- [Chat vs. Agents](chat-vs-agents.md) covers where tool results come from.
- [Prompt engineering](prompt-engineering.md) covers how to phrase the instruction itself.
