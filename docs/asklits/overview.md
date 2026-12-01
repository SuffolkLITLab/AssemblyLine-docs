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

## Choose an authoring workflow

Start at [asklit.suffolklitlab.org](https://asklit.suffolklitlab.org) to build
and publish an assistant. The [builder guide](studio.md) covers account setup,
model and voice choices, testing, and sharing. Start with its [task index](studio.md#find-the-task-you-need), or go directly to [sources and prompts](studio-sources.md), [evaluation](studio-evaluation.md), [voice](studio-voice.md), [publishing](studio-publishing.md), or [troubleshooting](studio-troubleshooting.md). For a separate Court Forms Online
frontend, see the [CFO integration guide](court-forms-online.md). The
[Streamlit Scaffolder](streamlit.md) is deprecated and documented for existing
projects only.

## How an AskLIT answers a message

An AskLIT uses an existing AI model. Here is what happens when someone sends
a message:

1. A user asks a question or gives an instruction.
2. AskLIT finds relevant passages in the documents you uploaded, if any.
3. AskLIT sends the user’s message, your instructions, and those passages to
   the model.
4. The model writes a response in the role and format you requested.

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

The [Studio guide](studio.md#3-write-instructions) shows how to enter and test a prompt.

### 2. A knowledge base

A knowledge base is a searchable collection of uploaded documents. AskLIT supports
PDF, DOCX, TXT, and Markdown files. When you index a file, AskLIT extracts
its text and breaks it into searchable passages.

Use a knowledge base when answers should come from a particular handbook,
policy, fictional case packet, statute excerpt, or referral guide. Keep source
collections small and approved. Never upload confidential client information.

If a prompt points to an empty knowledge base, the app answers from the model’s
general background knowledge. Check the sources even when an answer sounds convincing.

### 3. A chat

Chat works well for early testing. It helps you spot vague prompts, missing
sources, or the wrong tone. The [Studio guide](studio.md#5-preview-and-evaluate)
explains how to turn those observations into repeatable tests.

## A small example: the Haiku AskLIT

### Goal

Build an AskLIT called **Haiku helper** whose sole task is to turn a user’s topic
into a three-line haiku.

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

Check each response for:

- Exactly three lines
- Direct connection to the topic
- No extra intro or closing text
- Concrete imagery
- Approximate 5-7-5 syllable structure

Choose the shortest prompt that reliably produces the format you want.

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

The [builder guide](studio.md) walks through creating and publishing an assistant.

## Safe starting rules

For law school courses, clinical simulations, and public legal information tools, always use fictional case files, public authorities, or de-identified training materials. An AskLIT supports education and workflows and never replaces a licensed supervising attorney.

See [Ethical guidelines and data privacy](ethics.md) for details on API training policies, zero data retention (ZDR), HIPAA compliance, and data safety boundaries.
