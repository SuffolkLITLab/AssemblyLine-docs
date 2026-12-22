---
id: studio
title: AskLit builder guide
sidebar_label: Builder guide
description: Build, test, publish, and maintain an AskLit with source documents, prompts, voice conversations, evaluations, and access controls.
---

# AskLit builder guide

Use [AskLit Studio](https://asklit.suffolklitlab.org) to build and publish a focused
AI assistant without writing code. The [older Streamlit workflow](streamlit.md)
runs separately.

## Find the task you need

| I want to… | Start here |
| --- | --- |
| Build my first assistant | [First-AskLit walkthrough](#build-and-publish-your-first-asklit) |
| Upload or replace reference documents | [Sources and knowledge bases](studio-sources.md#add-source-documents) |
| Write instructions or offer multiple topics | [Prompts and profiles](studio-sources.md#write-instructions) |
| Change the title, opening, or what participants see | [Set what participants see](#4-set-what-participants-see) |
| Test answers and compare models | [Evaluation guide](studio-evaluation.md) |
| Enable a natural spoken conversation | [Voice guide](studio-voice.md) |
| Let participants attach their own files | [Visitor uploads](#visitor-uploads-and-voice) |
| Build a client simulation or teaching exercise | [Simulation settings](#run-a-simulation) |
| Share a link, restrict access, or list an assistant | [Publishing and access](studio-publishing.md) |
| Add chat to a Docassemble interview | [Embed an AskLit](docassemble.md) |
| Update or roll back a published assistant | [Versions and rollback](studio-publishing.md#update-or-roll-back-a-publication) |
| Copy an assistant or move work to another workspace | [Export and reuse](studio-publishing.md#export-copy-and-reuse-an-asklit) |
| Collaborate or hand off ownership | [Collaboration](studio-publishing.md#collaborate-and-transfer-ownership) |
| Fix an error or unexpected behavior | [Troubleshooting](studio-troubleshooting.md) |
| Manage accounts, organization settings, or budgets | [Administration](studio-administration.md) |
| Run Studio on my own computer or server | [Deployment](studio-deployment.md) |

## Sign in and obtain hosting approval

Open Studio and use the email/password form or an available Google or Microsoft
button. The sign-in page shows whether registration is open or requires hosting
approval. Follow the instructions on your sign-in page. For Suffolk hosting
questions, contact [litlab@suffolk.edu](mailto:litlab@suffolk.edu).

If you received an invitation, open the link and sign in with the invited email address.
Invitations are single-use and expire after seven days. Invitations from a service
administrator can include hosting approval; workspace invitations do not. Using the
same email with different sign-in methods does not merge accounts automatically. See
[account help](studio-troubleshooting.md#accounts-and-workspaces) if your work seems
missing.

On **Your AskLits**, use **Workspace** to choose the organization that should own
new work. Members normally edit their own AskLits; organization administrators can manage
all AskLits in their organization. **Admin** is a separate service-operator role.

## Build and publish your first AskLit

This example creates a **Haiku helper**. It does not need documents, so you can learn
the workflow before managing sources. For a document-based assistant, use documents you have reviewed and questions
those documents answer.

### 1. Sign in and create the app

1. Sign in and select the intended workspace.
2. Choose **New AskLit**, enter `Haiku helper`, and choose **Create AskLit**.
3. Studio opens the editor. The six tabs are **Knowledge bases**,
   **Instructions (prompts)**, **Appearance**, **Preview**, **Evaluate**, and
   **Settings**.

![Creating a Haiku helper in Studio.](../assets/asklit/studio/02-create.png)

The screenshots are examples; labels and available models can vary by release.
Watch the save status under the title. **Save** updates your draft without
publishing it.

### 2. Add reference materials if needed

Leave **Knowledge bases** empty for the haiku example. For source-based work:

1. Choose a PDF, DOCX, text, Markdown, or HTML file, then **Upload**.
2. Wait for **Ready**. A file that cannot be read shows **Failed — remove and
   upload again**.
3. Optionally, expand **Edit source title and link** to give the source a
   friendlier name and a link to the original. Participants see these in
   citations after you publish.
4. In **Instructions (prompts) → Prompt settings**, enter the knowledge base
   name and check the files this prompt should use under **Connected files**.

![Uploading a document to a knowledge base.](../assets/asklit/studio/03-knowledge.png)

Files can be up to 10 MB each. Uploading lets Studio search your documents during
chat. The model can also answer from its general knowledge, so check its answers against
your documents.
Follow the [source preparation and replacement procedures](studio-sources.md).

### 3. Write instructions

Open **Instructions (prompts)** and enter this in **Instructions the AskLit AI
should follow (prompt)**:

```text
You write short haiku in English.
When the user gives you a topic, write exactly three lines about it.
Aim for a 5-7-5 syllable pattern. Do not add a title or explanation.
Use simple, concrete images. If no topic is given, ask for one.
```

Expand **Conversation starters for users** and add `Write a haiku about a rainy
courthouse.` under **Suggested user messages**. Choose **Save**. When a
participant clicks a starter, Studio puts it in their message box so they can
edit it before sending.

![Writing instructions and conversation starters.](../assets/asklit/studio/04-instructions.png)

For other tasks, describe:

- The assistant's role
- Its audience
- Which sources it should use
- The response format
- What it should do when information is missing

To begin from a template instead, choose **Start with an example**. It fills in
the prompt's instructions, suggested user messages, and the opening message.
Examples include a client intake simulation, a clinic reflection bot, legal memo
feedback, and a guided FAQ for a legal form. The memo feedback example also turns
on file uploads. Edit the result to fit your course or program.

![Choosing a starter template.](../assets/asklit/studio/04b-prompt-examples.png)

See
[prompt examples and multiple topics](studio-sources.md#write-instructions).

### 4. Set what participants see

Open **Appearance**. Set the **Title** and **Gallery description**. Under
**What users see**, set the **Opening message to the user**. For this example, use
`Give me a topic and I will write a haiku.` Choose **Save**.

![The Appearance tab.](../assets/asklit/studio/05-appearance.png)

Leave **Information to share with the user** blank for this example. Use it to
explain an exercise to participants; Studio shows it in an **Instructions**
section above the chat. **Appearance** also has the default prompt, the option to
let participants choose between prompts, citation display, the footer, and
[instructor notes](#instructor-notes).

### 5. Preview, choose models, and evaluate

1. Open **Preview**. It shows the opening message and starters as participants
   will see them. Click the starter, send it, and check the haiku's format,
   topic, and tone. Try another topic and an unrelated request.

   ![Previewing a conversation.](../assets/asklit/studio/06-preview.png)

2. Under **Models** at the bottom of Preview, pick a **Text model** from the
   list your administrator has made available. **Voice** chooses Off, Browser,
   STT–LLM–TTS, or a voice-to-voice model; choose **Browser** for a first test,
   then try **Start voice**. Changes here update the AskLit's saved settings, the
   same as **Settings → Models**. See [voice modes and setup](studio-voice.md)
   before choosing paid speech or a voice-to-voice model.

   ![Choosing a text model and voice mode in Preview.](../assets/asklit/studio/06b-preview-models.png)

3. Edit the instructions, save, and use **New conversation** to test without
   earlier messages. Earlier messages in a conversation can influence later
   answers.
4. Open **Evaluate** and add representative questions. For the haiku example,
   use an expected rule such as `llm-rubric:Responds with exactly three lines of
   poetry about the requested topic, without a title or explanation.`
5. Keep **Single run**, select one prompt, knowledge-base choice, and model, then
   **Run evaluation**. Read individual answers alongside the pass rate.

![Adding a test question in Evaluate.](../assets/asklit/studio/07-evaluate.png)

Preview, evaluation, and participant conversations all count toward model usage.
Rubric grading uses another model call and can make mistakes, so review answers
yourself, especially syllable counts. The [evaluation guide](studio-evaluation.md)
covers text checks, CSV imports, generated questions, comparisons, and results.

### 6. Set access and publish

1. Open **Settings**. **Models** at the top repeats the text model and voice
   choices from Preview, with more voice options.

   ![Models and voice in Settings.](../assets/asklit/studio/08-settings-models.png)

2. Scroll to **Sharing**. Choose an access mode and a URL name, then
   **Save access & link**. Use **Unlisted** for a first test you want to keep out
   of the gallery; anyone with the link can still open it.

   ![Sharing settings.](../assets/asklit/studio/09-sharing.png)

3. Select **Publish** at the top of the editor and confirm.
4. Select **Open AskLit** beside Publish or in Sharing. Test in a private browser
   window so you see what a visitor sees instead of your signed-in author view.
5. Start a fresh conversation, check the opening, try a question, and test voice
   if enabled. Use **Copy link** when ready to share.

![The published Haiku helper as a participant sees it.](../assets/asklit/studio/10-published.png)

Read the [publishing checklist](studio-publishing.md#publish-and-check-the-participant-experience)
before using an assistant with a class or the public.

## Where each kind of content belongs

| Field | Purpose | Who sees or uses it |
| --- | --- | --- |
| Instructions (prompt) | Direct the assistant's behavior | Sent to the model; keep secrets out |
| Knowledge base | Supply reference passages | Searched for the model; participants may see excerpts |
| Conversation starters for users | Suggest first messages | Participants click one to fill their message box |
| Opening message to the user (Appearance) | Welcome participants and invite the first turn | Appears in chat; read aloud when starting voice where supported |
| Information to share with the user (Appearance) | Explain the exercise and participant's role | Appears in an Instructions section above participant chat |
| Instructor notes (Appearance) | Keep teaching notes or an answer key | Authorized authors, or instructors with a separate sharing password |
| Prompt that the AI should apply to uploaded files | Explain how to use participant attachments | Guides how the assistant handles participant attachments |
| Expected answers and rubrics | Grade test responses | Grades evaluation runs only; ignored in participant chat |

## Drafts, publication, and updates

**Save** updates the draft. **Publish** saves a version of your settings and
ready source documents for participants to use. New conversations use the active
publication. Existing conversations stay on the version they started with.
Start a new conversation to test a new publication.

Access mode and URL changes use **Save access & link** without republishing.
Instructor notes and their sharing password update with **Save**, also without
republishing. Organization policies and provider availability can change separately
from an AskLit's draft.

Use **Settings → Sharing → Version history → Activate this version** to restore
an earlier publication. This changes the version participants use. Your editable
draft stays unchanged. **Unpublish** pauses participant access
and keeps your draft. See [version and access details](studio-publishing.md).

## Access, links, and galleries

Choose an access mode:

- **Public** lists a published assistant in your organization's gallery when the gallery is enabled.
- **Unlisted** allows anyone with the link to use it.
- **Shared password** allows visitors with an enabled code to use it.
- **Organization sign-in** allows organization members and people permitted by its sign-in settings to use it.

An AskLit link combines an organization prefix and an assistant URL name. You
edit the assistant part in Sharing; an administrator manages the organization
prefix. You can change the display title without changing the URL. Use
[the access comparison](studio-publishing.md#choose-who-can-use-the-asklit) to
pick the right mode and test it before sharing.

Use **Sharing → Integration → Copy bot ID** to [embed chat in a Docassemble
interview](docassemble.md) or [connect Court Forms Online](court-forms-online.md). Continue editing and publishing
updates in Studio when your chat appears on another website.

## Run a simulation

Put the participant's role, preparation, and task in **Appearance →
Information to share with the user**. Use **Instructions (prompts)** to describe
how the simulated person should act and when they should share particular facts.
Put the fictional facts the model needs in a knowledge base. Keep the **Opening
message to the user** short and in character, and define the full role in the
prompt. **Start with an example → Client intake simulation** gives you a
starting point.

For example, you can instruct a simulated client to answer only the question
asked and disclose a fictional fact only after a relevant follow-up. Test both
direct questions and attempts to push the client out of character. Keep answer
keys that the model must never see in **Instructor notes**.

In **Appearance**, uncheck **Show citations and reference excerpts to participants** if excerpts
would spoil the exercise. Unchecking it hides excerpts from participants, though
the model can still paraphrase material from its retrieved passages. Authors and
evaluation reviewers still see sources.

### Instructor notes

1. Open **Appearance → Instructor notes** and enter your teaching notes or answer key under **Private notes**.
2. For author-only access, leave instructor sharing off.
3. To share with other instructors without Studio access, enable **Let instructors
   view these notes with a separate password** and set a password of at least
   12 characters. Choose **Save**.
4. Instructors open **Instructor notes** on the published chat page and enter
   that password. This is separate from the participant access password.

Leave the password field blank to keep the existing password. Enter a new password to
replace it, or turn sharing off to stop access through the password. Changing the
password or unpublishing cannot remove copies a reader already saved. Studio never
sends instructor notes to the model or includes them in workspace or Streamlit
exports. See also [teaching clinical skills](teaching-clinical-skills.md).

## Visitor uploads and voice

To let participants ask about their own documents, open **Instructions
(prompts)** and, under **File uploads**, check **Allow files in chat**. Fill in
**Prompt that the AI should apply to uploaded files**, such as
`Summarize the uploaded notice and identify dates stated in it. Do not invent a
deadline when none is stated.` Save and publish, then test with a sample file.

Participants use the paperclip while typing. Attachments stay inside that single
conversation and never enter the knowledge base. Upload limits are:

- Three files per conversation
- 5 MB per file
- 40 pages per PDF file
- 30,000 extracted characters per conversation

Supported formats include PDF, DOCX, PPTX, XLSX, ODT, text, Markdown, CSV, and HTML. Studio rejects
unreadable or unsupported files. Keep example files nonconfidential and check the
service's privacy information before collecting data.

**Start voice** sits inside the message box, next to the send arrow. During
voice chat, the voice panel replaces the text box and paperclip. Use
**Switch to typing** to attach a file or send typed messages. Voice sends spoken
turns automatically and keeps a visible conversation transcript; participants cannot
edit a spoken turn before it sends. See
[participant voice controls](studio-voice.md#use-a-voice-conversation).

## Export and recovery

Use **Settings → Export → Download workspace** to save reusable prompt and test
settings. This export omits:

- Uploaded source files
- User accounts
- Conversation history
- Instructor notes

Keep separate backups of your source files. To reuse the export:

1. Import it into an empty AskLit.
2. Reupload the sources.
3. Review the settings in Studio before publishing.

[Export and reuse](studio-publishing.md#export-copy-and-reuse-an-asklit)
explains what carries over and what to configure again.

Keep original copies of your source files in case you remove one by mistake, and
use publication history to recover from an unwanted update. Archiving an AskLit
has no restore button in the editor. Use **Unpublish** for a temporary pause and
consult [troubleshooting](studio-troubleshooting.md) for recovery options.
