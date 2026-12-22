---
id: studio-publishing
title: Publish, share, and maintain an AskLit
sidebar_label: Publishing and maintenance
description: Control access, publish and roll back versions, export work, transfer ownership, and pause an AskLit.
---

# Publish, share, and maintain an AskLit

Use **Save** while building. Publish when the assistant is ready for participants.

[Return to the builder guide](studio.md).

## Choose who can use the AskLit

Open **Settings → Sharing**, choose **Access**, and select **Save access & link**.

| Access | Who can use it | Gallery listing |
| --- | --- | --- |
| Public | Anyone | Eligible when the organization's gallery is enabled |
| Unlisted | Anyone with the link or bot ID | Hidden from the gallery |
| Shared password | Visitors with an enabled password/code | Hidden from the gallery |
| Organization sign-in | Authorized organization members or accounts allowed by verified provider rules | Hidden from the gallery |

Use **Unlisted** to share a link on your own website or course page without
listing it in the gallery. Because anyone with the link can forward it, choose
**Shared password** or **Organization sign-in** when you need to restrict access.

To [embed chat in a Docassemble interview](docassemble.md), choose **Public**
or **Unlisted**. The embedded chat cannot unlock a password or sign someone in.

### Shared passwords

1. Select **Shared password** and save access settings.
2. Enter a **Label**, such as `Evening class`, and a **Password or code**.
3. Select **Add password**. Codes need at least four characters. Longer
   codes are harder to guess.
4. Share the link and code with the intended audience.
5. Disable the relevant entry to revoke that code's access.

You can maintain separate codes for different groups. Shared passwords cannot
identify individual participants and can be forwarded. The instructor notes
password is a separate setting.

### Organization sign-in

Ask an administrator to review membership and any permitted Google Workspace
domains or Microsoft tenant IDs under **Workspace → Members & settings → Gallery,
links & sign-in**. These settings grant participant access only, without giving
visitors authoring privileges. Test with an intended participant's account as well
as an unrelated account.

## Choose a stable link and gallery description

The link has an organization prefix and an AskLit URL name, for example
`https://asklit.suffolklitlab.org/example-school/interview-practice`.
Edit the last part in **AskLit link**, using lowercase letters, numbers, and
hyphens. An administrator controls the organization prefix.

Choose a URL name you expect to keep before sharing the link. Use **Copy link** after
saving changes and update course materials or websites that use a changed URL.
You can edit **Title** later without changing the URL.

Write a **Gallery description** that tells visitors who the assistant is for and
what it helps them do. A gallery listing requires all of the following:

- The AskLit is published and Public.
- The organization is active.
- An administrator has enabled its gallery.

See
[gallery troubleshooting](studio-troubleshooting.md#publishing-and-access) if the
assistant does not appear.

## Publish and check the participant experience

1. Check that the source documents you want to use show **Ready**.
2. Preview the selected prompt, model, opening, sources, and response behavior.
3. Run your evaluation questions and inspect failures.
4. Check the participant information and opening message in **Appearance**, citation visibility, uploads, voice, and any
   instructor-note sharing settings.
5. Save the intended access mode and URL.
6. Choose **Publish** at the top of the editor and confirm. Studio saves the
   draft and creates a published version.
7. Choose **Open AskLit** and test in a private browser window. Start a fresh
   conversation and check access, topic selection, a representative question,
   and enabled voice or upload features.
8. Share the link after those checks.

Participants can use **Save transcript as PDF** to download the conversation
from their browser. Tell participants if they need to keep or submit a transcript
for the exercise.

## Update or roll back a publication

Edit the draft, save, test, and publish again. New conversations use the new
publication. Existing conversations stay on their starting version, so open a
new conversation when checking an update.

| Action | Effect |
| --- | --- |
| Save | Updates the editable draft |
| Publish | Makes a snapshot of the draft and ready sources available to new conversations |
| Save access & link | Updates access and URL settings separately |
| Save instructor notes | Updates notes and their password sharing without a new publication |
| Activate this version | Makes an earlier publication active |
| Unpublish | Stops participant access and keeps the draft |

To roll back, expand **Settings → Sharing → Version history** and choose
**Activate this version** beside the intended timestamp. Test the published link
in a new conversation. Activating an earlier version changes only what participants
see and leaves your editable draft untouched. Publishing that draft again later
creates a new version from the draft's current content.

If you publish sensitive material by mistake, unpublish right away and contact the
operator. Rolling back cannot erase past conversations, saved copies, or backups.

## Export, copy, and reuse an AskLit

### Download a reusable workspace

Choose **Settings → Export → Download workspace**. The YAML file includes:

- Prompt profiles
- Source filenames
- Evaluation questions and rubrics
- Supported display and retrieval settings

Keep your original source files alongside it. The export omits:

- Uploaded file contents
- Accounts
- Participant conversations
- Instructor notes
- Provider credentials

It also does not fully preserve:

- Hosted access controls
- Publication history
- Voice setup
- Upload settings

### Create a copy in another workspace

1. Download the original AskLit's workspace and keep copies of its source documents.
2. Select the destination workspace and create a new, empty AskLit.
3. Open **Settings → Export → Import workspace** and select the YAML file.
4. Review the import notice and reupload the named source files.
5. Check model selection, source connections, opening, description, voice,
   uploads, participant information, and access settings. Set instructor notes
   separately if needed.
6. Preview, evaluate, and publish the new AskLit under its own link.

Importing replaces the destination's draft settings and requires an AskLit with no
existing source documents. Your installation controls available hosted models, and
Studio skips custom endpoints and image branding during import. Copies are
independent, so later edits to the original do not sync.

### Export a standalone app

Choose **Export Streamlit app**, wait for the background task to complete, and
select **Download ZIP** in Export. The downloaded bundle runs as a
separate app with its own deployment and credentials. It does not stay in sync
with Studio, so test it on its own and check the [legacy Streamlit guide](streamlit.md)
for feature differences.

## Collaborate and transfer ownership

Choose the right workspace before creating an assistant. Members normally manage
their own AskLits; organization administrators can manage all of the workspace's
AskLits. Owners can also manage administrator and owner roles. Use
[Members & settings](studio-administration.md#manage-your-workspace) to invite a
colleague or request the role needed for shared work.

Avoid editing an AskLit while a colleague is also editing it. If Studio warns that the draft
changed elsewhere, copy any unsaved text, reload the latest draft, and reapply
your changes.

An organization administrator can transfer an AskLit under **Settings → Ownership
& archive**. Enter the recipient's member ID and select **Transfer ownership**.
The recipient must be a member of the same organization and eligible to author.
Ask an administrator for the ID if you cannot find it. The AskLit stays in the
same organization after the transfer.

After a transfer, the AskLit loses permission to use the previous owner's
personal voice credentials. Check its voice settings, test, and republish if needed. To create a separate copy in another organization,
export and import the workspace instead.

## Pause or retire an assistant

Use **Unpublish** for a temporary pause. It keeps the draft and publication
history so you can publish or activate a version later.

**Settings → Ownership & archive → Archive AskLit** hides the assistant from
active author lists and disables public conversations. Because the editor has no
restore button, download a workspace copy first and contact the operator if you need to
recover an archived AskLit.

Archiving an organization affects all its AskLits. Organization restore and
permanent deletion are service-administrator operations described in
[administration](studio-administration.md#archive-or-restore-an-organization).
