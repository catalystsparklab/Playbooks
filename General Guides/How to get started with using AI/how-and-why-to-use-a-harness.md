# How and why to use a harness

A [model](what-is-an-llm.md) on its own can only produce text. A [harness](chat-vs-agents.md) is the software layer that gives it tools, access to files, and permission controls, so the model can act instead of only talk. This page covers why that layer matters and how to use one well. The companion page [How to build your first agent](how-to-build-your-first-agent.md) walks the actual run; this one gives you the judgment to supervise it.

## Prerequisites

- [Chat vs. Agents](chat-vs-agents.md) for the definition of a harness and an agent.
- [How to build your first agent](how-to-build-your-first-agent.md) for a first concrete run.

## Why a harness matters

One mental model: the model is an engine and the harness is the rest of the car. An engine in a crate can produce power, but you cannot steer it, brake it, or see how fast it is going. The harness mounts the engine into something drivable and adds the parts that keep the driver in control.

Concretely, a harness adds four things a bare model lacks.

**Tools.** Search, file reading and writing, code execution, and other actions reach beyond text in a chat window. A model asked to reorganize your project folder can only describe the plan in chat. An agent with a harness performs it.

**Scoped access.** A well-built harness limits what the agent can touch, usually to one project folder. The scope is a decision you make, and knowing it is part of supervising the agent.

**Permission controls.** The harness can pause before every write, every deletion, and every command, and wait for your approval. The model has no say in this. The setting is yours.

**A record.** Every tool call, every file change, and every command lands in a transcript you can read after the fact. In chat you get an answer; in a harness you get an answer plus the actions that produced it.

A harness also introduces risk that plain chat does not have. An agent can delete a file, run a harmful command, or bury a mistake inside changes that look correct. That risk is managed, not avoided, and the rest of this page is about managing it.

## How to use one well

### 1. Know what your harness can touch

Before any task, list the tools the harness offers and the folder or scope it operates in. Most harnesses show the available tools at the start of a session. Read the list. Expected result: a written inventory of what the agent can do and where it can do it.

This step separates the harnesses you can trust with real work from the ones you cannot. A harness whose scope you cannot describe is a harness you should not use on anything you care about.

### 2. Turn approvals on for anything that writes or deletes

Set the harness to require your approval for file edits, file deletions, and terminal commands. Read-only actions, such as searching or listing files, can run freely. Expected result: every state-changing action waits for you.

Keep this setting until a task has earned trust, and re-enable it whenever the scope changes. Trust earned on one project folder does not transfer to another.

### 3. Start in a copy

Run the first task on a copy of the work, not the original. Copy the project folder, or use version control so every change is reversible. If you have followed [Agent Setup: Beginner](../Local AI Setup/Agent Setup/Beginner.md), you already have Git, and a Git commit before the run is the strongest undo button available. Expected result: a way back to the starting state that does not depend on the agent behaving.

### 4. Read the transcript, not the final answer

The final message claims the task is done. The transcript shows what actually happened: which files the agent opened, what it changed, what commands it ran. Skim the tool calls between the start and the end. Expected result: you can answer the question "what did this agent touch" without guessing.

Two things to look for in the transcript. First, actions outside the scope you agreed on. Second, a chain of steps that ends somewhere other than the task you gave.

### 5. Expand scope only after checks pass

Start narrow: one folder, one kind of action, small tasks. When a run finishes and your own check of the result passes, widen one dimension at a time, such as allowing commands without approval or adding a second folder. Never widen scope because the agent seems confident. Confidence is a property of the text, and the checks, not the text, are what earn scope. Expected result: a growing, recorded map of what you allow where.

### 6. Know how to undo

Before you need it, confirm the undo path works: the Git history, the recycle bin, the backup, or whatever your setup provides. Expected result: you can name, right now, the exact command or action that would restore any file the agent changed.

## Troubleshooting

- The agent touched files outside the project. The scope was wider than you thought. Undo the changes, then re-check the scope setting before the next run.
- Approval prompts arrive so fast that you start clicking through them. The task is too large or too repetitive. Stop, split it, and approve a smaller number of meaningful actions.
- The context window fills with tool output and the agent starts forgetting earlier instructions. Close finished threads or start a fresh run with a summary of what is done.
- The harness and the agent disagree about a tool, such as a command that does not exist. Update the harness, or pick a tool the installed version supports.
- You cannot tell whether the agent's changes are correct. Re-run your done condition from the agent run, and if no check exists, write one before trusting the result.

## Do this

- Take the interactive course A Tour of Agents at https://tinyagents.dev/learn/ and step through how a harness runs a model in a loop with tools.
- Use the agent loop simulator at https://vibeengines.com/lab/agent-loop-simulator to watch plan, act, and observe repeat, and to see the context window fill each turn.
- Read Building effective agents at https://www.anthropic.com/research/building-effective-agents for how practitioners decide when an agent needs a harness at all.
- Tool-agnostic task: open whatever agent tool you have and write its inventory from step 1: tools offered, scope, and approval settings. Then run one small task with approvals on and read the transcript afterwards. Mark each tool call as necessary, unnecessary, or surprising. The surprising ones are the ones to watch.

## Where to next

- [Chat vs. Agents](chat-vs-agents.md) for the underlying definitions.
- [How to build your first agent](how-to-build-your-first-agent.md) for the practical run.
- [How to use skills](how-to-use-skills.md) for reusable instruction sets an agent can load.
