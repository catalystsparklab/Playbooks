# How to build your first agent

An [agent](chat-vs-agents.md) can read files, run commands, and carry a task through several steps on its own. That reach is useful and also where mistakes get expensive. This page covers the principles of a first agent run: picking a task, supplying the right material, reviewing the work, and iterating. For the mechanics of one concrete setup, installing a local model and connecting the Cline agent in VS Code, follow [Agent Setup: Beginner](../Local AI Setup/Agent Setup/Beginner.md).

## Prerequisites

- [Chat vs. Agents](chat-vs-agents.md) for what an agent and a [harness](chat-vs-agents.md) are.
- [What is prompting?](what-is-prompting.md) for writing clear task statements.

One mental model for the whole page: an agent is a fast, tireless lab partner who knows a lot and knows nothing about your situation. You would not hand that partner a semester project on day one. You would hand over one bounded job with clear instructions, watch the work, and check the result before it counts. Every step below is that sentence applied.

## Step 1: pick a small real task

Small and real, both words required. Small means you can describe the finished state in two sentences. Real means the task matters to you, so you will actually check the result.

Good first tasks: rename a set of files to a pattern, build a small webpage for a club, sort a folder of photos by date, write a first-draft schedule from a list of commitments. Bad first tasks: anything where a mistake destroys work you care about, anything whose correctness you cannot check yourself.

Write the task down before you touch the agent. Expected result: two sentences, one saying what to do, one saying how you will know it is done.

## Step 2: gather the material

The agent sees only what you give it. A wrong answer usually traces back to missing [context](what-is-a-context-window.md), not to a faulty model. Shaping that material deliberately is the subject of [context engineering](context-engineering.md). Before starting, collect the files, links, examples, and constraints the task depends on.

Put the material in one place, such as a project folder. Strip out anything the task does not need, and remove passwords, keys, and private information entirely. Expected result: a folder or a short list where every item is something the agent will use.

## Step 3: set the guardrails

Decide before the run what the agent may do without asking you. Most harnesses let you require approval for file edits and terminal commands. Turn those approvals on for a first run. The agent will pause at each action and wait for you.

Expected result: a setup where nothing changes on your machine until you press approve. This one setting is the difference between supervising an agent and hoping it behaves.

## Step 4: state the task and read the plan

Give the agent the task statement from step 1 plus the material from step 2. Many harnesses show a plan before acting. Read it. A wrong plan caught now costs one message; the same plan executed costs an hour of review and cleanup.

Expected result: the agent produces a plan that matches your two sentences. If it does not, correct the task statement before any action happens.

## Step 5: review each action before accepting

For every proposed edit or command, read what it actually does. An edit shows a diff, the before and after of a file. A command shows the command line. Approve only what you understand. When you do not understand a command, ask the agent to explain it in plain language.

Expected result: an audit trail where you can name the purpose of every change the agent made. Reviewing slows the agent down and speeds you up.

## Step 6: test against the done condition

When the agent says it finished, do not take its word. Run the check you wrote in step 1. Open the file it edited. Load the page it built. Count the renamed files. The done condition is the definition of finished, and the agent meeting your description is the only thing that satisfies it.

Expected result: a list of what passes and what fails. Failures are normal and are the input for step 7.

## Step 7: iterate by narrowing

When the result falls short, do not argue with the output in the same chat. Write a narrower task statement that names the specific gap and start fresh. "Add a caption under each photo that states its date" beats "the captions are wrong, try again." Narrow statements give the agent new conditions instead of a complaint to please.

Expected result: each new run closer to the done condition than the last. Two to four cycles is typical for a first task.

## Step 8: record what worked

Write down the task statement, the material you supplied, and the guardrail settings. That note is the beginning of a [skill](how-to-use-skills.md): next time the task appears, you reuse the note instead of rediscovering it.

Expected result: a few lines in a file you own.

## Troubleshooting

- The agent wanders off the task. The task statement is too broad. Stop the run, narrow the statement, restart.
- It edits files you did not intend. Approval for edits was off. Re-enable it, undo the unintended change, and rerun.
- It gets stuck repeating the same failed step. Stop the run and do the failed step yourself, then hand the agent the next step.
- The output looks right but is wrong. Your done condition was too weak to catch it. Add a concrete check, such as a count, a comparison, or a run of the thing it built.
- The agent stops mid-task with a message about running out of room. The [context window](what-is-a-context-window.md) filled with tool results. Split the task into smaller runs.

## Do this

- Start the free AI agents course at https://huggingface.co/learn/agents-course/unit1/introduction and read the unit on what an agent is and how it decides.
- Work through the beginner lessons at https://github.com/microsoft/ai-agents-for-beginners, a course repo with short lessons and runnable examples.
- Tool-agnostic task: run steps 1 through 6 of this page on one small real task using whatever agent you have, such as the setup in Agent Setup: Beginner. Keep approvals on for every action. Afterwards, write a short report for yourself: what the agent got right on the first try, what you had to fix in step 7, and one thing you would supply differently in step 2.

## Where to next

- [Agent Setup: Beginner](../Local AI Setup/Agent Setup/Beginner.md) for the full walkthrough of one concrete setup.
- [How to use skills](how-to-use-skills.md) for packaging the instructions you keep retyping.
- [How and why to use a harness](how-and-why-to-use-a-harness.md) for thinking about the tool layer around the model.
