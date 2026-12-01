---
id: asklits_overview
title: AskLIT basics
sidebar_label: AskLIT basics
slug: overview
description: What an AskLIT is, what it is for, and how a prompt, knowledge base, and chat work together.
---

# AskLIT basics

An **AskLIT is a simple, focused AI application built to do one task well**.
You give it instructions and, if needed, a small collection of documents.
People then use it through a chat screen.

AskLit Studio lets you build an assistant for a specific question, task,
audience, or learning exercise without coding an application from scratch.

## Choose an authoring workflow

Start at [asklit.suffolklitlab.org](https://asklit.suffolklitlab.org) to build
and publish an assistant. The [builder guide](studio.md) covers account setup,
model and voice choices, testing, and sharing. Start with its [task index](studio.md#find-the-task-you-need), or go directly to [sources and prompts](studio-sources.md), [evaluation](studio-evaluation.md), [voice](studio-voice.md), [publishing](studio-publishing.md), or [troubleshooting](studio-troubleshooting.md). For a separate Court Forms Online
frontend, see the [CFO integration guide](court-forms-online.md). The
[Streamlit Scaffolder](streamlit.md) is deprecated and documented for existing
projects only.

## What an AskLIT is (and is not)

An AskLIT runs on an existing AI model (without training a new one) inside a
four-step workflow:

1. A user asks a question or gives an instruction.
2. AskLIT finds relevant passages in the documents you uploaded, if any.
3. AskLIT sends the user’s message, your instructions, and those passages to
   the model.
4. The model writes a response in the role and format you requested.

The documents are optional. A haiku writer does not need a knowledge base, while a
housing-rights helper usually does. In both cases, the **system prompt** keeps
the app focused.

### Similar tools

| Tool or approach | Main job | What an AskLIT adds |
| --- | --- | --- |
| **General-purpose chat assistant** | Talk about almost anything. | A narrower role that is easier to explain, test, and teach. |
| **Document or search chatbot** | Find answers in a collection of documents. | The option to use documents while also simulating a person, coaching a skill, or following a special format. |
| **Form or workflow app** | Ask fixed questions and apply fixed rules. | Open-ended conversation that can respond to each user turn. |
| **Simulation tool** | Let someone practice a conversation. | A fictional role, a case packet, and a separate debrief or feedback role. |
| **AI evaluation tool** | Test whether an AI response meets expectations. | Evaluation built into the same project you are building. |

AskLITs work well for:

- Interactive Q&A about one source collection
- Single-turn questions (such as "Is this lease acceptable?") followed by a checklist of things to verify
- Simulated clients, opposing parties, mediators, or supervisors
- Practice coaches that ask follow-up questions instead of giving answers directly
- Tutors that explain a specific topic in a required format
- Rubric-based feedback on fictional student work

Avoid using AskLITs for emergency response, confidential client files, unsupervised
legal advice, or tasks requiring exact calculations. Always involve a human
supervisor when an outcome affects real legal rights or safety.

## The three building blocks

### 1. A system prompt

A system prompt is the app’s standing set of instructions. It tells the model:

- What role to play
- Who it is helping
- What task to perform
- What sources to trust
- How to format the response
- What boundaries to respect

A prompt sets behavior, while a knowledge base supplies facts. Telling a model
"You know landlord-tenant law" cannot replace uploading an approved source packet.

#### What makes a system prompt good?

A good system prompt is:

- **Specific:** Gives the app one clear job.
- **Observable:** Describes behavior you can see and test.
- **Ordered:** Tells the app what to do before listing exceptions.
- **Bounded:** Explains what to do when a source does not contain the answer.
- **Concise:** Avoids conflicting or redundant rules.

Name the role, audience, task, response format, and key limits; "Be helpful" alone is too vague.
The [Studio guide](studio.md#3-write-instructions) shows how to enter and test a prompt.

### 2. A knowledge base

A knowledge base is a searchable collection of uploaded documents. AskLIT supports
PDF, DOCX, TXT, and Markdown files. When you index a file, AskLIT extracts
its text and breaks it into searchable passages.

Use a knowledge base when answers should come from a particular handbook,
policy, fictional case packet, statute excerpt, or referral guide. Keep source
collections small and approved. Never upload confidential client information.

If a prompt points to an empty knowledge base, the app answers from the model’s
general background knowledge. A fluent answer does not mean the model drew from
your documents.

### 3. A chat

Chat works well for early testing. It helps you spot vague prompts, missing
sources, or the wrong tone. The [Studio guide](studio.md#5-preview-and-evaluate)
explains how to turn those observations into repeatable tests.

## A small example: the Haiku AskLIT

This small example shows the core workflow with no source documents needed.

### Goal

Build an AskLIT called **Haiku helper** whose sole task is to turn a user’s topic
into a three-line haiku.

You can check results at a glance: any formatting error comes from your prompt or
the model, with no source documents involved.

### Try three prompt versions

In Studio, create an AskLit called `Haiku helper` and open **Instructions**. Then try each version:

**Version A: minimal**

```text
Write a haiku about the user's topic.
```

**Version B: more specific**

```text
You write short haiku in English. When the user gives you a topic, write
exactly three lines about it. Do not add a title or explanation.
```

**Version C: detailed**

```text
You write short haiku in English.

When the user gives you a topic, write exactly three lines about that topic.
Aim for a 5-7-5 syllable pattern. Do not explain the poem or add a title.
Use simple, concrete images.
```

Test each version with the same three inputs:

```text
Write a haiku about a lease.
Write a haiku about a rainy courthouse.
Write a haiku about a missed deadline.
```

Compare the responses:

- Exactly three lines
- Direct connection to the topic
- No extra intro or closing text
- Concrete imagery
- Approximate 5-7-5 syllable structure

Compare the results and choose the shortest prompt that reliably produces the format you want.

:::tip

**Turn prompt testing into an experiment.** Have students predict which prompt version will work best before testing. Keep the inputs, model, and evaluation criteria constant while changing only the prompt text.

:::

Leave the knowledge base empty. Add a conversation starter such as `Write a haiku about a rainy courthouse.`

### Example chat

Ask:

```text
Write a haiku about a lease.
```

Example response:

```text
Lease terms hold your home
Read the words before you sign
Ask what you don't know
```

The wording will vary. Look for three lines on topic with no extra commentary.

### Key takeaways

This small example shows five habits that carry over to larger assistants:

- **The prompt controls behavior:** It sets the role and response format.
- **Treat prompt edits as experiments:** Add rules only to fix problems you actually see.
- **Knowledge bases are optional:** Attach documents only when answers must come from specific sources.
- **Chat is a preview tool:** Use it to spot edge cases.
- **Keep the scope narrow:** Single-purpose tools are easier to build, test, and evaluate.

Next, you can replace the haiku prompt with a simulated client, a housing handbook, or a supervisor review checklist. The [builder guide](studio.md) walks through creating and publishing an assistant.

## Safe starting rules

For law school courses, clinical simulations, and public legal information tools, always use fictional case files, public authorities, or de-identified training materials. An AskLIT supports education and workflows and never replaces a licensed supervising attorney.

See [Ethical guidelines and data privacy](ethics.md) for details on API training policies, zero data retention (ZDR), HIPAA compliance, and data safety boundaries.
