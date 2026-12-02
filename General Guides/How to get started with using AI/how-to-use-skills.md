# How to use skills

Some tasks keep coming back. You retype the same instructions, fix the same mistakes, and repeat the same rules every time the work shows up. A skill ends that cycle: it is a saved instruction set that an [agent](chat-vs-agents.md) loads when a task calls for it, so you explain the task once and reuse the explanation.

## Prerequisites

- [What is prompting?](what-is-prompting.md) for how instructions shape what a [model](what-is-an-llm.md) produces.
- [Chat vs. Agents](chat-vs-agents.md) for what an agent is and what it can do.

## What a skill is

A skill is a packaged, reusable set of instructions, examples, and standards for one kind of task. You or the agent load it when that task appears, and the agent works from the skill instead of from a prompt you rewrite each time.

One mental model: a skill is a recipe card. When you cook a dish you make often, you pull the card from the drawer instead of calling a friend for instructions. The card holds the parts that stay the same, the order of steps, and the checks that tell you the dish came out right. A skill holds the same things for a task you hand to an agent.

A [prompt](what-is-prompting.md) is a one-off set of conditions for one request. A skill outlives the request. The difference shows up in three places.

**Consistency.** Retyped instructions drift. Today you mention the formatting rule, tomorrow you forget it. A stored skill holds every rule every time, including the ones you always forget.

**Context.** A detailed prompt takes space in the [context window](what-is-a-context-window.md). A skill stays on disk and the agent reads only the part it needs for the current task.

**Improvement.** When you find a better way to do the task, you fix the skill once and every future run benefits. Retyped instructions improve only if you remember the fix next time.

## When a task deserves a skill

Ask four things about a task before writing one.

1. Does the task repeat? A one-off request needs a prompt, not a skill.
2. Does it have a fixed procedure, a set of steps that stay the same each time?
3. Does it have standards, rules about what the result must look like?
4. Do you currently retype those steps and standards for every run?

Two or more yes answers mean the task deserves a skill. Good candidates from school life: turning class notes into a study guide, formatting a lab report, checking an essay against a rubric, summarizing a source in a fixed structure.

## How to use a skill

Most agent tools treat a skill as a file or folder the agent can read. The exact loading mechanism differs by tool; the workflow stays the same.

1. State the task to the agent in your normal words. Note what the agent gets wrong or omits.
2. Ask the agent what it needs to do the task well. Expected result: a short list of missing instructions or context.
3. Find or write a skill that covers that list. For common tasks, someone may have published one. Search before writing from scratch, then read what you found before you trust it.
4. Load the skill and run the task again. Expected result: the output matches the skill's rules without you retyping them.
5. Compare the two runs. The gap that closed is the value of the skill. The gap that remains is a flaw in the skill.

Step 5 matters more than it looks. A skill is a claim about the task, and the claim needs the same checking as any other claim.

## Write your first skill

A skill can be a plain text file. Nothing fancier is needed. Here is a minimal one for a recurring school task, with comments marked by the `#` character.

```text
# Skill: study guide from class notes

# What this does
Turn raw class notes into a study guide with three sections.

# Input
The user provides notes from one class session, pasted as text.

# Steps
1. List every term the notes define, each with the definition in one sentence.
2. List every process or sequence in the notes as numbered steps.
3. Write five questions the notes can answer, with the answer under each.

# Standards
- Use only what the notes say. Mark anything unclear with [unclear].
- Keep the guide under one page.
- No invented examples.
```

Store it somewhere the agent can read, such as a folder in your project. When the task comes up, tell the agent to follow the skill file. Expected result: a study guide in that exact shape, and a shorter prompt from you than last time.

Keep the file short. A skill that tries to cover every case becomes hard to follow, for you and for the agent. Split a skill when two unrelated tasks share a file.

## Troubleshooting

- The agent ignores the skill. Confirm the agent can actually read the file. Name the file in your request instead of assuming it gets loaded.
- The output follows some rules but not others. The skill probably buries the missed rule. Move standards to a short list at the top.
- The skill fills the context window and the agent starts forgetting. Split it, or cut sections the task never uses.
- Two skills give conflicting rules. Delete or merge one. Conflicting instructions make the output random.
- The skill worked once and fails now. Your task drifted, or the skill drifted. Read both and rewrite the steps that no longer match.

## Do this

- Browse the public collection of example skills at https://github.com/anthropics/skills. Read two skills written by others and note what each one includes that a plain prompt would not.
- Take the free course on agent skills at https://learn.deeplearning.ai/courses/agent-skills-with-anthropic/. It walks through how skills are built and why they work.
- Read how Anthropic thinks about skills for real work at https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills. Focus on when they recommend a skill over a plain prompt.
- Tool-agnostic task: pick a task you repeat at least weekly, such as turning notes into a study guide. Write a skill file for it using the shape above. Run the task twice, once by typing instructions from memory and once by loading the skill. Compare the outputs against the standards in your skill and write down every rule the first run broke.

## Where to next

- [Prompt engineering](prompt-engineering.md) for the craft underneath a good skill.
- [How to build your first agent](how-to-build-your-first-agent.md) for running an agent on a real task.
- [Context engineering](context-engineering.md) for deciding what material an agent sees.
