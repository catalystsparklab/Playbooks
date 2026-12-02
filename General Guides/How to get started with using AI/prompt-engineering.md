# Prompt engineering

Prompt engineering is the practice of arranging an input so a [large language model](what-is-an-llm.md) produces the output you want. It does not change the model. It changes what the model predicts from.

Mental model: a large language model is a text completer. It continues whatever text sits in front of it into the most plausible next stretch. A [prompt](what-is-prompting.md) is that front text. Prompt engineering means shaping it so the continuation you want becomes the most plausible one.

The single principle behind every technique here is this: control what the model predicts from. You cannot make the model smarter. You can give it a better starting text.

## Techniques

Role framing. Open with a role sentence, such as "You are a ninth-grade biology tutor explaining photosynthesis." This sets vocabulary, tone, and expected level inside the context the model reads before answering.

Examples. Give one or two input and output pairs before your real request. The model then matches the demonstrated pattern instead of guessing the format.

Output format. State the exact shape of the answer. "Return JSON with keys title, summary, and score." "Three bullets, each under eight words." The model predicts structure as well as content.

Break the task into steps. Instead of one large request, write "First list your assumptions. Then derive the answer. Then give the final answer." Each earlier answer becomes part of the context the model reads next. The steps constrain the result.

These techniques do not add capability. They put better material in the prediction window, which is the same idea as [context engineering](context-engineering.md).

## Common misconceptions

Magic words. Phrases like "think step by step" or "please" are not incantations. They work only when they add useful instruction to the context. No phrase guarantees correctness. Check the output.

More detail always helps. It does not. Irrelevant detail dilutes the signal and consumes the [context window](what-is-a-context-window.md).

Prompting can replace reasoning. It cannot. The model predicts plausible text. You still verify facts, logic, and fit for your situation.

## Do this

1. Take a real task you want an AI to do. Write the shortest prompt that could work and record the result.
2. Rewrite the prompt adding a role, one example, a stated output format, and a step breakdown. Run it with the same model. Compare the two outputs. Note which change mattered most.
3. Repeat with a different model. Notice whether the same technique carried over. It usually does, because the principle is about context, not about any vendor.
4. Candidate interactive resources:
   - https://learnprompting.org/docs/introduction. Free guided introduction to prompting with hands-on exercises.
   - https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview. Anthropic's guide with worked examples you can copy into any chat.
   - https://developers.openai.com/api/docs/guides/prompt-engineering. OpenAI's guide covering the same principles from their tooling's angle.

## Where to next

- [Context engineering](context-engineering.md)
- [Chat vs. Agents](chat-vs-agents.md)
- [What is prompting?](what-is-prompting.md)
