---
id: studio-evaluation
title: Test and evaluate an AskLit
sidebar_label: Testing and evaluation
description: Preview conversations, build test questions, import CSVs, generate scenarios, compare models, and review evaluation results.
---

# Test and evaluate an AskLit

Use **Preview** to explore a conversation. Use **Evaluate** to repeat a set of
questions and compare changes. Test again after changing instructions, sources,
models, or retrieval settings.

[Return to the builder guide](studio.md).

## Preview a conversation

Select the prompt you want to test under **Instructions (prompts) → Prompt
name**, save, and open **Preview**. Preview shows the participant instructions,
opening message, and conversation starters as participants will see them. Ask a
question, follow up, and expand the citations under each answer to inspect the
sources. Use **New conversation**
to test without earlier messages influencing the answer. Changing profiles
also resets the preview conversation.

Use **Models** at the bottom of Preview to try a different **Text model** or
**Voice** mode. These menus change the AskLit's saved settings, the same as
**Settings → Models**, so save only the choice you want participants to use.

Test how participants will use the assistant. Try:

- Short and long questions
- Follow-up questions
- Requests outside the assistant's scope
- File uploads, if enabled
- Voice, if enabled

Preview tests your draft. Test the published link in a fresh session before sharing.

## Write test questions

Open **Evaluate → Add question**. Enter the question and an expected answer or
rule. A description helps you remember what the test checks. Leave the expected
answer blank when you want to collect responses for manual review.

Start with a small set:

| Case | What to check |
| --- | --- |
| Direct source question | Finds and states a fact in the packet |
| Paraphrase | Finds the same fact when the wording changes |
| Missing information | Says when the packet does not answer the question |
| Outside scope | Responds according to your scope instructions |
| Conflicting facts | Explains which facts conflict and what remains uncertain |
| Role or format challenge | Keeps the intended role and response format |

Studio supports up to 120 questions. Each test case runs as a single turn, so use
**Preview** to test multi-turn interviews, interruptions, or voice timing.

## Choose an expected-answer check

| Expected field | What passes |
| --- | --- |
| `violet` | The answer equals `violet`, ignoring extra spaces and line breaks |
| `contains:Friday` | Includes `Friday`, with matching capitalization |
| `icontains:friday` | Includes `friday`, ignoring capitalization |
| `contains-any:Friday,Thursday` | Includes at least one listed phrase |
| `contains-all:Friday,Room 2` | Includes every listed phrase |
| `llm-rubric:States that the packet does not specify a date.` | A judge model decides whether the answer meets the rule |
| Empty | No expected-answer grade; review the response yourself |

The `contains-any` and `contains-all` lists use commas. A contains check can pass
an incorrect sentence such as “Friday is not the date,” so inspect the answer's
meaning. Exact-text matching is often too strict for open-ended replies.

Under **Grading & retrieval**, add **Shared rubric rules**, one per line, for
requirements that apply to all questions. Choose a **Judge model** when using
rubrics. Rubric grading adds model calls and can misgrade answers, so check the
grade explanation and source passages yourself.

## Import and export questions

Under **Import & export questions**, use **Download questions CSV** to get a file
you can edit in a spreadsheet. The standard columns are `input`, `__expected`,
and `__description`. Optional metadata columns start with `__metadata:`.

```csv
input,__expected,__description
What color is the practice form?,icontains:violet,Direct lookup
Which room hosts the exercise?,icontains:Room 2,Location lookup
Does the packet name a start time?,llm-rubric:Says the packet gives no start time.,Missing information
```

These example rows assume a fictional packet with matching facts. Save your
spreadsheet as a UTF-8 CSV (up to 1 MB) and choose it under **Scenario CSV**.
Importing replaces your current test questions after you confirm; review the
imported rows and choose **Save**.

**Download results CSV** exports answers and grades from a completed run (a
separate file from the questions CSV).

## Generate questions from sources

1. Upload and prepare source documents for a prompt.
2. Open **Generate questions from knowledge bases**.
3. Select the prompt, generation model, and 1 to 12 questions.
4. Choose **Generate questions**.
5. Review every question and expected answer, edit or remove unsuitable rows,
   then save.

Studio samples part of the prompt's connected sources and adds new rows to your
list, up to the 120-question limit. The sample may omit pages,
and generated answers can be wrong. Add questions about unusual situations and
information the sources do not provide.

## Run one configuration

1. Under **Run settings → Evaluation**, choose **Single run**.
2. Select one prompt, one knowledge-base choice, and one model.
3. Set the evaluation passage limit and judge model as needed.
4. Read the call count, then select **Run evaluation**. Studio saves the draft and queues the job.
5. Watch the status line under **Run evaluation**. It shows progress such as
   `Evaluating… 3 / 10`, or the error if the run fails.

Each knowledge-base option comes from a prompt profile's source collection and
file filter, letting you test one prompt against another profile's sources.

## Compare prompts, sources, and models

Choose **Model matrix** and select the combinations to compare. Each question
runs against every selected prompt, source selection, and model.

For example, 5 questions × 2 prompts × 1 source selection × 2 models produces
20 answer calls. If every case has a rubric, it adds 20 judge calls. The UI shows
the planned total and the installation's per-run limit; reduce the selection if
**Run evaluation** is disabled.

Change one factor at a time so you can see what caused the difference: compare
prompts with the same questions and sources first, then compare models with your
preferred prompt. Selecting a model in **Evaluate** leaves **Settings → Models →
Text model** unchanged for participant chat.

## Review and keep results

1. Read the summary, then filter for failed, passed, or ungraded answers.
2. Expand a result to inspect the question, expected answer, actual response,
   grade explanation, model, and source passages.
3. Separate wrong answers from provider or setup errors, and fix missing access
   or configuration before judging answer quality.
4. Download the results CSV if you need a record outside Studio.
5. When you return to **Evaluate**, Studio shows the latest completed
   evaluation's results. Download the CSV before running another evaluation if
   you want to keep earlier results.

Fix unclear expected answers as well as weak prompts. High scores reflect only
the questions in your test set, so manually test a few fresh questions and the
published chat before sharing it.
