# Using AI to solve problems: a zero to hero guide

This page is the overview of the module. It is written for high school students and their teachers who want to use AI to get real work done. No technical background is assumed, and all you need is a device and a browser.

The promise is one way of working that you can apply in any subject, with any tool, in any year. The tools will change. Models are replaced, products are renamed, and workflows appear and disappear. The way you approach a problem with an [LLM](what-is-an-llm.md) in the loop does not change, because it rests on how you think rather than on which product you opened. Nothing on this page ties you to one vendor, one model, or one workflow. When a tool offers a proprietary way of working, treat it as one arrangement of the ideas here, never as the way.

## The problem-solving loop with AI

Solving a problem with AI is a loop you run, not a button you press. The loop has five steps.

1. **State the problem.** Write it as one sentence with the constraints attached. "I need to explain photosynthesis to a ninth-grade class in ten minutes, using only the equipment in the lab." If you cannot write that sentence, the AI will fill the missing parts with guesses, and every later step inherits them. Deciding what you want is your job, and it is the step people skip most often.

2. **Check what you actually know.** Before you ask anything, split your knowledge into two lists: facts you could point to a source for, and assumptions you hold. The first list is material you can hand the AI with confidence. The second list is where errors will come from, so name it now rather than discover it later.

3. **Use the AI as an instrument.** Treat the model the way you treat a power tool: it multiplies the work you put in, but it does not choose the project, and it cannot tell a good result from a bad one. An LLM predicts plausible text. It does not look up facts, and it does not check your work. You bring the judgment. The quality of what comes out is set mostly by the quality of what goes in: a clear statement of the problem, the facts from step 2, and a description of the answer you need. That input is your [prompt](what-is-prompting.md), and shaping it well is the core skill of this module.

4. **Verify the result.** Read the answer as a draft written by someone who has never met you and cannot see your situation. Check every claim that matters against a source you trust: your textbook, official documentation, the original data. The model can be confidently wrong, and the confident parts are the ones to check first. A claim your answer depends on stays unverified until you have seen the source yourself.

5. **Iterate.** When the answer misses, name what went wrong before you ask again. Was background missing? Was the output the wrong shape? Was a fact false? Start a fresh request that includes what you learned, and compare the new answer with the old one.

After two passes the loop stops feeling like a procedure and starts feeling like how you work. The loop is the transferable part. Every tool-specific workflow you will ever meet is some arrangement of these five steps, which is why the series teaches the steps and treats each product as an example.

## Your learning path

The module has eleven pages. Read them in this order, because each page defines the terms the later pages use. This section tells you why each step exists; the pages themselves teach the details.

### The basics

1. [What is an LLM?](what-is-an-llm.md) defines the [model](what-is-an-llm.md) you are talking to, a system that predicts text one piece at a time. Start here, because knowing that it guesses rather than looks up changes how you treat every answer it gives.

2. [What is tokenization?](what-is-tokenization.md) explains how the model reads your text as [tokens](what-is-tokenization.md) rather than whole words. That detail explains odd failures, such as miscounting the letters in a word.

3. [What is a context window?](what-is-a-context-window.md) covers the model's working memory. Everything the model can use must fit inside it, and a long conversation can push early material out.

4. [What is training and inference?](what-is-training-and-inference.md) shows where a model's knowledge comes from, why it has a cutoff date, and why talking to it never updates what it knows.

### Starting to use AI

5. [What is prompting?](what-is-prompting.md) is the core skill: writing instructions that give the model the conditions it needs to produce what you want.

6. [Context engineering](context-engineering.md) extends prompting to everything else the model reads: which documents, which history, and how much of each.

7. [Prompt engineering](prompt-engineering.md) adds deliberate techniques for shaping output, such as role framing, examples, and stated output formats.

8. [Chat vs. Agents](chat-vs-agents.md) draws the line between asking for text and delegating action to an [agent](chat-vs-agents.md) that works through a [harness](chat-vs-agents.md). It also tells you which of the two a task actually needs.

### Productive use of AI

9. [How to use skills](how-to-use-skills.md) shows how to save the instructions for a task you repeat, so you explain it once and reuse the explanation.

10. [How to build your first agent](how-to-build-your-first-agent.md) walks you through assembling an agent that does a small, clearly bounded job.

11. [How and why to use a harness](how-and-why-to-use-a-harness.md) explains the software layer that runs the agent loop and when you need one.

The order matters less than the habit it builds. After these pages you should be able to look at any new AI product and map what it does onto terms you already know, without waiting for a tutorial to tell you what it is.

## Using AI safely

A plain chatbot can only write text at you. An agent can act: search the web, read and write files, send messages, run code. That difference is where safety lives. The risk is not that the model has intentions. It is that a tool with permissions can do damage efficiently while trying to be helpful. Three habits cover most of the risk.

**Scope the task before you grant anything.** Decide what the task actually requires before you look at what the tool offers. A task that only needs reading does not need write access. A task about today's homework does not need access to your whole file system. If you cannot say what a task needs, that is a sign to stay in plain chat until you can.

**Grant the minimum.** When a tool asks for permissions, give the narrowest set that completes the task, and prefer read access over write access. If a browsing agent offers to act on every site when your task concerns one page, narrow it to that page. Revoking access costs minutes. Undone damage can cost days.

**Review what happened.** After an agent runs, look at what it did, not at what it produced. Most agent tools keep a log of tool calls. Read the log: which files changed, which sites were visited, what was sent where. A result that looks right can still contain actions you would not have approved.

One more habit takes no setup. Text you paste into a tool can leave your control, so do not paste private information about yourself or anyone else into a tool whose data handling you have not checked.

## For teachers

The module works as a short unit or as reference material spread across a term. A workable split is two class periods for the basics pages, two more for the starting-to-use pages, and the productive-use pages as guided projects where each student builds one small thing.

Two priorities, in this order. First, verification habits over tool skills. The tools your students learn this year will be replaced by the time they graduate, but checking a claim against a source survives every tool change. Require the source for every AI-assisted claim in graded work, and grade the checking, not the fluency of the prose. Second, teach the loop rather than a list of product features. Features differ per product; the loop is the same everywhere.

For assessment, ask each student to pick a problem from their own life or coursework, run the full loop from the first section, and hand in the record: the stated problem, the split between known facts and assumptions, the requests they made, the verification notes, and what changed between attempts. That record shows the skill worth grading, and it works with whatever AI tool the student has access to.

## Where to learn more

For students:

- [UNESCO AI Competency Framework for Students](https://www.unesco.org/en/articles/ai-competency-framework-students?hub=66973) describes the knowledge, skills, and values students should build around AI.
- [AI Prompting for Everyone](https://www.deeplearning.ai/courses/ai-prompting-for-everyone) is a short DeepLearning.AI course on using AI well, with no technical background required.
- [Anthropic's Prompt Engineering Interactive Tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial) is a hands-on notebook course that teaches prompt writing by doing.

For teachers:

- [UNESCO AI Competency Framework for Teachers](https://www.unesco.org/en/articles/ai-competency-framework-teachers?hub=70224) covers what teachers need to know and teach about AI, including ethics and pedagogy.

For students and teachers:

- [OpenAI Building Agents](https://developers.openai.com/tracks/building-agents) is a course track on building agents that act, from simple tool use to full workflows.
- [Microsoft AI Agents for Beginners](https://github.com/microsoft/ai-agents-for-beginners) is a free lesson series on how agents work and how to design them.

## Do this

- Open the [Cloudflare AI playground](https://playground.ai.cloudflare.com/), write one prompt that matters to you, and run it against three different models. Compare the answers on substance, not on style. Notice that the model is not the method: your prompt and your verification did the real work.
- Follow the [agent loop lesson](https://tinyagents.dev/learn/agent-loop) to watch a model request become a tool call and a result. It makes the difference between chat and an agent concrete in a few minutes.
- Explore [MLU Explain](https://mlu-explain.github.io/), a set of interactive visual essays on how models learn and decide. Work through one essay on a topic you have met on this path.

Tool-agnostic task: pick one real problem from your own week, schoolwork or otherwise. Run the full loop on it. Write the problem as one sentence with constraints. List what you know and what you assume. Work with whatever AI you already have until you have a usable answer. Verify the claims your answer depends on against real sources. Write down what you changed between attempts and why. Keep that record; it is the concrete proof that you can solve problems with AI, and it transfers to the next tool unchanged.

## Where to next

Start the learning path with [What is an LLM?](what-is-an-llm.md). If you have used AI tools before and want the practical skills first, begin with [What is prompting?](what-is-prompting.md) and read the basics pages as terms come up. The [module README](README.md) holds the full contents list.
