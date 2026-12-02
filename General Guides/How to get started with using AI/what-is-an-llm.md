# What is an LLM?

An LLM (Large Language Model) reads text and predicts the next piece of text, repeating that prediction until it has produced a full reply. You use one by typing a [prompt](what-is-prompting.md) and reading what it writes back. Knowing how it works helps you judge when to trust the output and when to verify it.

## A mental model

Think of the autocomplete on your phone keyboard, the feature that suggests the next word as you type. An LLM is the same idea scaled up. It has read a vast amount of text, so its guesses are usually sensible, and instead of stopping at one word it keeps going, one piece at a time, until it has written a whole answer. It never looks up an answer. It only guesses the next piece of text from everything it has seen so far.

## How it works

A model reads and writes in units called [tokens](what-is-tokenization.md). A token is roughly word sized, though not exactly a word. When you send a message, the model takes your text plus its own reply so far, predicts one next token, appends it, and runs again. That loop is its only mode of operation. Everything the model knows lives in a huge set of numbers called [parameters](what-is-training-and-inference.md). [Training](what-is-training-and-inference.md) is the process that sets those numbers by exposing the model to vast amounts of text. Running a trained model to produce output is called [inference](what-is-training-and-inference.md).

For example, if you type "The capital of France is", the model predicts "Paris" as the next token, then keeps predicting tokens for whatever follows. It can do this for sentences, code, or explanations. Because each step is a prediction rather than a lookup, the same input can produce different output on different runs. That property is called non-determinism.

## Common misconceptions

- "It knows facts." It does not store facts like a database. It predicts plausible text, which often matches facts but can also be confidently wrong. Verify important claims yourself.
- "It understands like a person." It has no awareness, goals, or experience. Treat its output as a draft to inspect, not as an authority.
- "It searches the internet." By default it does not. Unless a tool gives it access, it relies only on its training and on text you provide in the conversation.
- "It remembers me." It has no memory between separate conversations. Each conversation starts fresh, carrying only what is in the current text.
- "More is always better." A larger model is not automatically the right choice for your task. Match the tool to the job, and judge by results you can check.

## Do this

- https://ehsanx.github.io/next_token/ : Play the next-token prediction game. You guess the next token the model will choose, then compare your guess with the model's choice.
- https://context-lab.com/llm-course/demos/tokenization/ : Paste in a sentence and watch how the tokenizer splits it into tokens. Try unusual spellings, code, or non-English text.

Concrete task: Take a question you already plan to ask an LLM. Ask it, then check the answer against a source you trust, such as a textbook or official documentation. Write down one place where the model's answer differs from the source, and decide whether the difference is a mistake or a gap in your source.

## Where to next

- [What is tokenization?](what-is-tokenization.md)
- [What is a context window?](what-is-a-context-window.md)
- [What is training and inference?](what-is-training-and-inference.md)
