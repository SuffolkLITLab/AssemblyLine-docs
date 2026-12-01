---
id: studio
title: AskLit builder guide
sidebar_label: Builder guide
description: Build, test, publish, and maintain an AskLit with source documents, prompts, voice conversations, evaluations, and access controls.
---

# AskLit builder guide

Use [AskLit Studio](https://asklit.suffolklitlab.org) to build and publish a focused
AI assistant without writing code. This guide walks you from a first draft to a
maintained assistant in hosted Studio. The [older Streamlit workflow](streamlit.md)
runs separately.

## Find the task you need

| I want to… | Start here |
| --- | --- |
| Build my first assistant | [First-AskLit walkthrough](#build-and-publish-your-first-asklit) |
| Upload or replace reference documents | [Sources and knowledge bases](studio-sources.md#add-source-documents) |
| Write instructions or offer multiple topics | [Prompts and profiles](studio-sources.md#write-instructions) |
| Test answers and compare models | [Evaluation guide](studio-evaluation.md) |
| Enable a natural spoken conversation | [Voice guide](studio-voice.md) |
| Let participants attach their own files | [Visitor uploads](#visitor-uploads-and-voice) |
| Build a client simulation or teaching exercise | [Simulation settings](#run-a-simulation) |
| Share a link, restrict access, or list an assistant | [Publishing and access](studio-publishing.md) |
| Update or roll back a published assistant | [Versions and rollback](studio-publishing.md#update-or-roll-back-a-publication) |
| Copy an assistant or move work to another workspace | [Export and reuse](studio-publishing.md#export-copy-and-reuse-an-asklit) |
| Collaborate or hand off ownership | [Collaboration](studio-publishing.md#collaborate-and-transfer-ownership) |
| Fix an error or unexpected behavior | [Troubleshooting](studio-troubleshooting.md) |
| Manage accounts, organization settings, or budgets | [Administration](studio-administration.md) |
| Run Studio on my own computer or server | [Deployment](studio-deployment.md) |

## Sign in and obtain hosting approval

Open Studio and use the email/password form or an available Google or Microsoft
button. The sign-in page shows whether registration is open or requires hosting
approval. Follow that page's current instructions; registration, provider
availability, and usage allowances vary by installation. For Suffolk hosting
questions, contact [litlab@suffolk.edu](mailto:litlab@suffolk.edu).

If you received an invitation, open the link and sign in with the matching account.
Invitations are single-use and expire after seven days. Invitations from a service
administrator can include hosting approval; workspace invitations do not. Using the
same email with different sign-in methods does not merge accounts automatically. See
[account help](studio-troubleshooting.md#accounts-and-workspaces) if your work seems
missing.

On **Your AskLits**, use **Workspace** to choose the organization that should own
new work. Your role determines which assistants and settings you can manage.
Members normally edit their own AskLits; organization administrators can manage
all AskLits in their organization. **Admin** is a separate service-operator role.

## Build and publish your first AskLit

This example creates a **Haiku helper**. It does not need documents, so you can learn
the workflow before managing sources. For a document-based assistant, use an
approved source packet and questions that packet answers.

### 1. Sign in and create the app

1. Sign in and select the intended workspace.
2. Choose **New AskLit**, enter `Haiku helper`, and choose **Create AskLit**.
3. Studio opens the editor. The five tabs are **Knowledge bases**, **Instructions**,
   **Preview**, **Evaluate**, and **Settings**.

![Creating a Haiku helper in Studio.](../assets/asklit/studio/02-create.png)

The screenshots are examples; labels and available models can vary by release.
Watch the on-screen save status. **Save** updates your draft without publishing it.

### 2. Add reference materials if needed

Leave **Knowledge bases** empty for the haiku example. For source-based work:

1. Choose a PDF, DOCX, text, Markdown, or HTML file, then **Upload**.
2. Wait for **Ready**. Expand **Activity** to inspect preparation failures.
3. In **Instructions → Prompt settings**, select the matching knowledge-base
   name. Leave **Connected filenames** empty to use that collection's documents.

![Uploading documents and naming a knowledge base.](../assets/asklit/studio/03-knowledge.png)

Files can be up to 10 MB each. Uploading lets Studio search your documents during
chat. It never retrains the model, and answers can still stray outside your sources.
Follow the [source preparation and replacement procedures](studio-sources.md).

### 3. Write instructions

Open **Instructions** and enter:

```text
You write short haiku in English.
When the user gives you a topic, write exactly three lines about it.
Aim for a 5-7-5 syllable pattern. Do not add a title or explanation.
Use simple, concrete images. If no topic is given, ask for one.
```

Under **Conversation starters**, add `Write a haiku about a rainy courthouse.`
Choose **Save**. Starters give participants a clickable first message; they do not
instruct the model.

For other tasks, describe the role, audience, source rules, response format, and
what the assistant should do when information is missing. See
[prompt examples and multiple topics](studio-sources.md#write-instructions).

### 4. Choose a model and voice settings

In **Settings**, set the **Title**, **Gallery description**, and **Opening message**.
For this example, an opening might be `Give me a topic and I will write a haiku.`
Choose a **Model** from the supplied list. Your Studio installation controls which
models appear, and preview, evaluation, and public chat all use model resources.

To offer speech, leave **Voice for participants → Enable voice** checked and
choose **Browser** for an initial test. All voice modes use the same automatic
voice controls. Browser voice still uses the selected text model to compose the
answer. See [voice modes and setup](studio-voice.md) before selecting a paid speech
pipeline or voice-to-voice model.

Choose **Save**. Skip **Student instructions** for this example; use that field in
exercises to brief participants above the chat screen rather than to instruct the
model.

### 5. Preview and evaluate

1. Open **Preview** and ask for a haiku about a rainy courthouse.
2. Check its format, topic, and tone. Try another topic and an unrelated request.
3. Edit the instructions, save, and use **New conversation** to test from a clean
   slate. Earlier messages in a conversation can influence later answers.
4. Open **Evaluate** and add representative questions. For the haiku example,
   use an expected rule such as `llm-rubric:Responds with exactly three lines of
   poetry about the requested topic, without a title or explanation.`
5. Select one prompt, knowledge-base choice, and model, then **Run evaluation**.
   Read individual answers alongside the pass rate.

Rubric grading uses another model call and can make mistakes, so review answers
yourself—especially syllable counts. The [evaluation guide](studio-evaluation.md)
covers text checks, CSV imports, generated questions, comparisons, and results.

### 6. Set access and publish

1. Open **Settings → Sharing**. Choose an access mode and a URL name, then
   **Save access & link**. Use **Unlisted** for a first test you want to keep out
   of the gallery; anyone with the link can still open it.
2. Select **Publish** at the top of the editor and confirm.
3. Select **Open AskLit** beside Publish or in Sharing. Test in a private browser
   window so you see what a visitor sees instead of your signed-in author view.
4. Start a fresh conversation, check the opening, try a question, and test voice
   if enabled. Use **Copy link** when ready to share.

Read the [publishing checklist](studio-publishing.md#publish-and-check-the-participant-experience)
before using an assistant with a class or the public.

## Where each kind of content belongs

| Field | Purpose | Who sees or uses it |
| --- | --- | --- |
| Instructions | Direct the assistant's behavior | Sent to the model; keep secrets out |
| Knowledge base | Supply reference passages | Searched for the model; participants may see excerpts |
| Conversation starters | Suggest first questions | Participants can choose them |
| Opening message | Welcome participants and invite the first turn | Appears in chat; read aloud when starting voice where supported |
| Student instructions | Explain the exercise and participant's role | Appears above participant chat |
| Instructor notes | Keep a teaching key or debrief notes | Authorized authors, or instructors with a separate sharing password |
| Instructions for uploaded files | Explain how to use participant attachments | Guides how the assistant handles participant attachments |
| Expected answers and rubrics | Grade test responses | Grades evaluation runs only; ignored in participant chat |

## Drafts, publication, and updates

**Save** updates the draft. **Publish** snapshots the current configuration and
ready source documents for participants. New conversations use the active
publication, while existing conversations stay on the version they started with.
Start a new conversation to test a new publication.

Access mode and URL changes use **Save access & link** without republishing.
Instructor notes and their sharing password update with **Save**, also without
republishing. Organization policies and provider availability can change separately
from an AskLit's draft.

Use **Settings → Sharing → Version history → Activate this version** to restore
an earlier publication. Activating an earlier version updates what participants see
while leaving your editable draft unchanged. **Unpublish** pauses participant access
and keeps your draft. See [version and access details](studio-publishing.md).

## Access, links, and galleries

Choose **Public** to make an assistant eligible for your organization's gallery
(when the gallery is enabled), **Unlisted** for anyone with the link, **Shared
password** for visitors with an enabled code, or **Organization sign-in** for
authorized members or verified provider rules.

An AskLit link combines an organization prefix and an assistant URL name. You
edit the assistant part in Sharing; an administrator manages the organization
prefix. You can change the display title without changing the URL. Use
[the access comparison](studio-publishing.md#choose-who-can-use-the-asklit) to
pick the right mode and test it before sharing.

For another website, use **Sharing → Integration → Copy bot ID** and follow
[Connect Court Forms Online](court-forms-online.md). Publishing updates the
connected backend service; you still edit the assistant in Studio.

## Run a simulation

Put the participant's role, preparation, and task in **Student instructions**.
Put the simulated person's behavior and disclosure rules in **Instructions**.
Put the fictional facts the model needs in a knowledge base. Keep the **Opening
message** short and in character, and define the full role in **Instructions**.

For example, you can instruct a simulated client to answer only the question
asked and disclose a fictional fact only after a relevant follow-up. Test both
direct questions and attempts to push the client out of character. Keep answer
keys that the model must never see in **Instructor notes**.

Uncheck **Show citations and reference excerpts to participants** if excerpts
would spoil the exercise. Unchecking it hides excerpts from participants, though
the model can still paraphrase material from its retrieved passages. Authors and
evaluation reviewers still see sources.

### Instructor notes

1. Open **Settings → Instructor notes** and enter the teaching key or debrief.
2. For author-only access, leave instructor sharing off.
3. To share with other instructors without Studio access, enable **Let instructors
   view these notes with a separate password** and set a password of at least
   12 characters. Choose **Save**.
4. Instructors open **Instructor notes** on the published chat page and enter
   that password. This is separate from the participant access password.

Leave the password field blank to keep the existing password. Enter a new one to
rotate access, or turn sharing off to block future password access. Changing the
password or unpublishing cannot remove copies a reader already saved. Studio never
sends instructor notes to the model or includes them in workspace or Streamlit
exports. See also [teaching clinical skills](teaching-clinical-skills.md).

## Visitor uploads and voice

To let participants ask about their own documents, enable **Settings → File
uploads → Allow files in chat**. Add **Instructions for uploaded files**, such as
`Summarize the uploaded notice and identify dates stated in it. Do not invent a
deadline when none is stated.` Save and publish, then test with a sample file.

Participants use the paperclip while typing. Attachments stay inside that single
conversation and never enter the knowledge base. Limits are three files, 5 MB per
file, 40 PDF pages, and 30,000 extracted characters per conversation. Formats
include PDF, DOCX, PPTX, XLSX, ODT, text, Markdown, CSV, and HTML. Studio rejects
unreadable or unsupported files. Keep example files nonconfidential and check the
service's privacy information before collecting data.

During voice chat, the voice panel replaces the text box and paperclip. Use
**Switch to typing** to attach a file or send typed messages. Voice sends spoken
turns automatically and keeps a visible conversation transcript; participants cannot
edit a spoken turn before it sends. See
[participant voice controls](studio-voice.md#use-a-voice-conversation).

## Export and recovery

Use **Settings → Export → Download workspace** to save reusable prompt and test
settings. This export omits uploaded source files, user accounts, conversation
history, and instructor notes, so keep separate backups of your source files.
Import into an empty AskLit, reupload the sources, and review all hosted settings
before publishing. [Export and reuse](studio-publishing.md#export-copy-and-reuse-an-asklit)
explains what carries over and what to configure again.

Keep original copies of your source files in case you remove one by mistake, and
use publication history to recover from an unwanted update. Archiving an AskLit
has no restore button in the editor. Use **Unpublish** for a temporary pause and
consult [troubleshooting](studio-troubleshooting.md) for recovery options.
