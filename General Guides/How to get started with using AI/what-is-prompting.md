# What is prompting?

A prompt is the text you hand to a [language model](what-is-an-llm.md). It is everything the model sees before it starts writing. Prompting is the practice of shaping that text so the model's answer moves your work forward.

An [LLM](what-is-an-llm.md) does not read your mind. It predicts the next piece of text from the text you gave it. So the prompt is not a wish. It is a set of conditions that steer the prediction.

## One mental model

Treat the model like a smart, fast intern who has read a lot but knows nothing about your situation. The intern will do exactly what the words say, using only the words plus general knowledge. If a detail matters and you leave it out, the intern guesses. If your instruction is vague, the intern's guess and your need rarely match.

## What makes a prompt clear

Three things decide whether the input is clear enough for the prediction to land where you want.

**Specificity.** Say exactly what you want, not the category. "Write an email" leaves every choice to the model. "Write a three-paragraph email declining a meeting, polite, offering two alternative times" leaves almost none. Vague requests get generic answers because the model averages over many possible completions.

**Needed background.** State the facts the model must use but cannot know. Your audience, your constraints, what has already happened, what has already been tried. Without that background the model fills gaps with plausible guesses, and plausible is not the same as correct.

**Desired output form.** Say what shape the answer should take. A list, a short paragraph, a table, a code block, five options, one recommendation. The form is part of the answer. If you do not ask for a form, you get whatever the model's default is, which may waste your time.

These three are independent. A prompt can be specific but lack background. It can have background but no stated form. Each gap is a place where the model has to guess.

## The core loop

Prompting is iterative, not a single shot. The loop has four steps.

1. Write a prompt with the three pieces above as best you can.
2. Read the output against what you actually needed.
3. Find the gap. Was it specificity, background, or form? Name the gap in words.
4. Rewrite the prompt to close that gap, not to complain about the output.

Then repeat until the answer is usable. Most useful prompts are version three or four. The first version teaches you what you forgot to say.

Do not fix a bad answer by arguing with it in the same chat. Start a fresh prompt that includes what you learned. Arguing keeps the original misunderstanding in context and the model tries to satisfy both sides.

## Common misconceptions

- "There is a magic phrase that unlocks better answers." There is not. Clarity and context produce most of the gain.
- "Longer prompts are always better." Length without new information adds noise. Add a constraint only when it changes the output you want.
- "The model understands what I meant." It uses what you wrote. Test your prompt by reading it as a stranger would.
- "One good prompt works for every model." Inputs that work in one product may need small changes in another. Keep the principle, adjust the wording.

## Do this

- Try the Anthropic interactive prompt tutorial at https://github.com/anthropics/prompt-eng-interactive-tutorial. Work through the early chapters that cover clear and direct instructions.
- Practice basic prompting interactively at https://apxml.com/courses/getting-started-local-llms/chapter-5-basic-interaction-prompting/practice-simple-prompting. Compare how the same words land with and without added context.
- Experiment in the Vercel AI SDK playground at https://vercel.com/academy/ai-sdk/prompting-fundamentals. Change one variable at a time and watch the output move.
- Tool-agnostic task: pick one real email or message you need to send this week. Write a one-line prompt and note the result. Rewrite it three times, each time adding only one of the three pieces: specificity, background, desired form. Compare the four outputs side by side and write down which addition changed the result most, and why. Then refine the best version two more times until you would actually send it.

## Where to next

- [Prompt engineering](prompt-engineering.md)
- [Context engineering](context-engineering.md)
- [Chat vs. Agents](chat-vs-agents.md)