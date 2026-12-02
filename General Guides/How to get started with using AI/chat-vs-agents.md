# Chat vs. Agents

When you use AI through plain chat, you type a question and get a text answer back; the [model](what-is-an-llm.md) never touches the world outside the conversation. In an agent, a harness wraps the model and gives it tools, so it can take actions, look at the results, and keep going until a task is done. The question is not which tool is fancier; it is what kind of work you are handing off.

Chat is like asking a knowledgeable person a question and receiving an explanation. An agent is like handing that same person a set of keys and a checklist and letting them work through it while you watch. Chat covers most thinking help. Agents cover tasks that need action in the world.

Chat. You send a [prompt](what-is-prompting.md). The model responds with text. That is the whole exchange. It can summarize, explain, translate, or draft within the conversation, but it cannot read a file on your machine, browse a page it has not been given, or edit a document. If you want the result in a file, you copy and paste it. The model reaches only as far as the message it sends back.

Agent. A harness gives the model access to tools such as search, file read and write, or code execution, and runs a loop. The model decides which tool to call, the harness runs it, and the result goes back to the model, which decides the next step. This continues until the model judges the task finished or hits a limit. Because each call is grounded in a real result, an agent can be wrong about a plan yet recover by looking again.

Harness. A harness is the software layer between the model and the tools. It defines which tools exist, turns the model's requests into real actions, collects the output, and feeds it back. The model does not talk to your files or your browser directly; it talks to the harness through a fixed set of calls. Plain chat has no harness beyond the chat app itself.

Why the difference matters for what you delegate. Chat is best for thinking help: get an explanation, draft a paragraph, check your understanding. You keep the doing. An agent fits when the task is clearly scoped, verifiable, and has many steps. For example, "research this topic and write a summary file" suits an agent because each step (find sources, read them, write, check) can be compared against reality. "Tell me if this essay is good" suits chat because the answer is judgment, not action. Match the shape of the task to the shape of the system.

Common misconceptions:

- "An agent is just a smarter prompt." No. The difference is mechanical. A prompt still produces text; a harness produces action. Prompting well matters for both, but it does not create a harness.
- "Agents always succeed." No. An agent can loop, use a tool wrongly, or stop early. You still review the result.
- "Chat cannot be useful." Wrong. Much schoolwork needs explanation and drafting, which chat handles without any tools.

Agents use more [context window](what-is-a-context-window.md) because every tool result fills it. Chat keeps the context small. Start with chat for thinking; move to an agent when the task clearly needs action.

## Do this

- Try the agent loop lesson at tinyagents.dev and watch how a model request becomes a tool call: https://tinyagents.dev/learn/agent-loop
- See a visual, step-by-step agent demo in the GitHub repo lutzfinger/how-does-AI-think: https://github.com/lutzfinger/how-does-AI-think
- Read the Wikipedia overview of AI agents for broader context: https://en.wikipedia.org/wiki/AI_agent
- Take a task you would normally type into chat, such as "summarize three sources on topic X." First do it in plain chat by pasting text. Then, if your tool supports it, run it as an agent with search and file tools. Compare what changed: who did the work, where errors entered, how much you had to verify.

## Where to next

- [Prompt engineering](prompt-engineering.md)
- [Context engineering](context-engineering.md)
