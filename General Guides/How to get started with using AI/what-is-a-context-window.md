# What is a context window?

A context window is the amount of information a [large language model](what-is-an-llm.md) can take in and use at once when it produces a reply. "Context" is everything the model can see on a given exchange: your messages, its earlier replies in the same conversation, any documents or tool results you provide, and the instructions that govern it. The context window is the size limit of that space, measured in [tokens](what-is-tokenization.md). Once the space is full, older material must be removed to make room for new input.

Think of the context window as a desk. The desk has a fixed size. Everything the model works with must be on the desk while it writes. Anything that does not fit stays in storage outside the model and is invisible to it until you bring it back onto the desk. The model cannot reach into the filing cabinet on its own.

A concrete example. You paste a long report and ask a question about an early section. On the first reply the model can see the whole report, because it fits on the desk. Twenty messages later the conversation itself has grown, and the oldest parts of the report may have been pushed off the desk to make room. The model then answers as if those pages were never there. This is why a long chat can lose track of something said at the start.

Context is finite, and every message you add spends part of it. A larger window helps, but it does not remove the limit. Deciding what stays on the desk, through summarizing, trimming, or splitting work into separate conversations, is the practice called [context engineering](context-engineering.md).

## Common misconceptions

- The model does not remember across separate conversations. The chat tool must resend the history for anything to carry over.
- A larger context window does not mean the model weighs every part equally. Material near the edges can be missed or underused.
- Context is working space, not storage. Keeping a fact in a note and pasting it back later is often more reliable than hoping it stayed on the desk.

## Do this

- Explore how a desk fills up using a context window visualizer. Paste a long text and watch the used space grow: https://context-windows.damien-henry.com/ and https://puredevtools.tools/context-window-visualizer/
- Take a conversation where an early detail stopped being honored. Write a three-sentence summary of that detail and start a fresh chat with the summary at the top. Compare the new answer to the old one.

## Where to next

- [Context engineering](context-engineering.md) for how to manage what stays on the desk.
- [What is prompting?](what-is-prompting.md) for how instructions shape what the model does with the context.
- [Chat vs. Agents](chat-vs-agents.md) for how agents handle context differently from chat.
