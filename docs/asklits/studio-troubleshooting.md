---
id: studio-troubleshooting
title: Troubleshoot an AskLit
sidebar_label: Troubleshooting
description: Resolve common account, source, evaluation, voice, publication, and background-task problems in AskLit Studio.
---

# Troubleshoot an AskLit

Start with the error message in Studio. For background jobs, expand **Activity**
and note the task type and status. Fix the underlying cause before retrying;
repeating a request will not fix missing permissions or a usage limit you have reached.

[Return to the builder guide](studio.md).

## Accounts and workspaces

| Problem | What to try |
| --- | --- |
| I cannot find my AskLit | Check the workspace selector and the sign-in method. Using the same email with different sign-in methods does not merge accounts automatically. Ask an administrator whether the organization was archived. |
| I can sign in but cannot build or publish | Check the hosting-approval message and your workspace role. Ask the organization administrator or service operator to check your permissions. |
| My invitation fails | Confirm that you are using the intended account and that the invitation is unused and under seven days old. Ask for a new invitation if it expired. |
| I need to change my password | Use **Change password** when signed in with a local account. For a forgotten password, contact the administrator who manages that local account. |
| I do not see Admin | Admin is a platform-operator role. Use **Workspace → Members & settings** for organization administration. |

## Sources and answers

| Problem | What to try |
| --- | --- |
| A document stays at Preparing | Inspect Activity. On a self-hosted installation, confirm the worker is running. Ask the operator about storage or embedding failures. |
| A document shows Failed | Read the task error. Check that the file contains extractable text, repair it, remove the failed row, and upload again. |
| Studio says the document already exists | Identical content is a duplicate; an active filename must also be unique within its collection. Remove the old file before replacing it, or use a different filename to compare versions. |
| The answer seems to ignore my packet | Check the selected prompt, knowledge-base name, and connected filenames. Make sure the files show Ready. Ask a question with a clear answer in the packet, then inspect retrieved passages. |
| Sources contain irrelevant material | Narrow the collection or connected files. Test a lower passage limit and clearer document headings. |
| A source-based answer is still wrong | Compare each claim with the original source. Improve the prompt's missing-information rules and add the case to evaluation. Retrieval alone does not ensure correctness. |
| Sources are missing from participant chat | Check **Show citations and reference excerpts to participants**, then confirm that a new conversation uses the intended publication. |
| An uploaded participant file is rejected | Check its format, size, PDF page count, and the conversation's file/text limits. A scan may need text recognition (OCR). The upload error may also tell you the server lacks conversion support for that format. |

Knowledge-base uploads and participant attachments have different limits. See
[sources](studio-sources.md#add-source-documents) and
[visitor uploads](studio.md#visitor-uploads-and-voice).

## Evaluation and background tasks

| Problem | What to try |
| --- | --- |
| Run evaluation is disabled | Add at least one question, select the required prompt/source/model choices, and reduce the matrix if it exceeds the displayed call limit. Wait for an active evaluation or export to finish. |
| Generated questions fail | Confirm that the selected prompt has Ready, connected source documents. Check provider access and usage limits. |
| A result is Ungraded | Add an expected-answer check or rubric if you need automated grading. Check for unsupported assertion syntax. |
| A correct answer fails a text check | Review capitalization and exact wording. Use a suitable contains check or a clear rubric, then inspect the grade manually. |
| A job stays Waiting | The worker may be stopped or busy. On local installations, run `./run_all.sh`; on hosted installations, ask the operator to inspect the queue. |
| A run reports a model or billing error | Keep the error text and ask the administrator to check model availability, credentials, pricing, and budget. |

## Voice

| Problem | What to try |
| --- | --- |
| Start voice is missing | Check **Enable voice**, save and publish, then start a fresh participant conversation. Organization policy can also affect availability. |
| Microphone access is denied | Allow access in browser/site settings and check the operating system's microphone permissions. Use HTTPS or localhost. |
| Browser recognition is unsupported | Try a compatible browser or use text. Browser support can differ across devices. |
| Speech is misheard | Check the selected language where available, reduce background noise, and correct the conversation by speaking again or switching to typing. |
| I see Thinking but hear nothing yet | Wait for the model response. If the text arrives without sound, check volume, output device, and browser playback restrictions. Read any error, then end and restart voice if needed. |
| Voice stops after a pause or tab change | Read the timeout or session message. Return to the tab and choose Start voice again, or start a new conversation if you reach the turn limit. |
| A voice model is disabled or unavailable | Ask an administrator to check the billing message, organization settings, provider, and saved keys. |
| Voice switched to the browser | The paid provider may have failed or reached an allowance. Check the message and provider status. |
| The opening sounds outdated | Save the intended opening, publish, clear its voice cache if needed, and test a fresh session. |
| I want to type or attach a file | Choose **Switch to typing**. It ends voice and restores the composer and paperclip when uploads are enabled. |

See [voice setup](studio-voice.md) for mode selection and funding. Test a full
listen–reply–listen exchange in addition to checking the microphone.

## Publishing and access

| Problem | What to try |
| --- | --- |
| Participants still see the old content | Save and publish the draft, then start a new conversation. Existing conversations stay on their starting publication. |
| My AskLit is missing from the gallery | Confirm that it is published, Public, in an active organization, and that the organization's gallery is enabled. |
| The URL is rejected | Use a unique name of 2–80 lowercase letters, numbers, and hyphens. Check the organization prefix with an administrator. |
| A participant cannot open a restricted link | Check the access mode, enabled password, membership, or verified organization sign-in rules. Test in a private browser window. |
| Save reports a conflict | Copy unsaved text, reload the latest draft, and reapply changes. Avoid editing at the same time as a collaborator. |
| Activating an old version did not change the editor | Activating an old version updates only what participants see; your editable draft stays unchanged. |
| An imported workspace is missing settings or documents | Reupload source files and review the hosted settings listed in the [import procedure](studio-publishing.md#export-copy-and-reuse-an-asklit). |

## Ask for help

Send the administrator or operator the AskLit link or ID, the affected workspace,
the action you tried, the time of the error, the visible message, and whether it
happens in Preview or published chat. For voice, include the browser, device,
voice mode, and stage where it stopped. Share a small nonconfidential example
that reproduces the problem. Leave out passwords, API keys, and private transcripts.

For the Suffolk service, contact [litlab@suffolk.edu](mailto:litlab@suffolk.edu).
For self-hosted installations, see the [deployment guide](studio-deployment.md).
