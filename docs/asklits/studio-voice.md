---
id: studio-voice
title: Set up voice conversations
sidebar_label: Voice conversations
description: Choose browser, speech-pipeline, or voice-to-voice mode and test the shared participant voice interface.
---

# Set up voice conversations

Voice lets participants speak, hear a reply, and continue speaking. All three
voice modes use the same conversation controls. Participants can switch to typing
at any time.

[Return to the builder guide](studio.md).

## Choose a voice mode

Open **Settings → Voice for participants** and check **Enable voice**.

| Mode | How a turn works | Setup |
| --- | --- | --- |
| Browser | Browser recognizes speech → selected text model answers → browser reads the reply | Participant needs a compatible browser and microphone permission |
| STT–LLM–TTS | Speech service transcribes audio → selected text model answers → speech service reads the reply | Organization must allow paid speech and have configured providers |
| Voice-to-voice | A voice model receives microphone audio and returns a spoken response | Select an available voice model and choose who pays for its calls |

STT means speech-to-text, and TTS means text-to-speech. Browser mode avoids paid
speech calls through AskLit, though the text model still uses resources and the
browser may also send speech to its vendor’s servers.

Available models and providers depend on deployment settings, organization policy,
saved credentials, and budget. Ask your administrator if an option you need is
disabled.

## Configure browser voice

1. Select **Browser**.
2. Choose a **Voice** preference: Neutral / default, Feminine, or Masculine.
   Available voices depend on the participant's device.
3. Choose the text-answer model under **Settings → Model**.
4. Write a short **Opening message**, save, and test with **Start voice** in Preview.
5. Publish and test on the participant devices you expect to support.

Where available, participants can choose a language under **Voice options** before
starting. Because microphone permissions and speech recognition vary by browser,
always plan for participants to use text when needed.

## Configure STT–LLM–TTS

1. Ask an organization administrator to enable paid transcription and read-aloud
   services and confirm that the providers are set up.
2. Select **STT–LLM–TTS** in the AskLit's voice settings.
3. Choose a **Transcription provider** and **Speech synthesis provider**, or use
   **Organization default**.
4. Choose the text model and voice preference, save, and test a complete exchange.
5. Publish the updated settings.

Each spoken exchange usually uses three calls: transcription, a text-model reply,
and speech synthesis. Organizations can set a daily paid-speech request allowance,
and voice can stop working when allowances or provider limits run out.

## Configure voice-to-voice

1. Select **Voice-to-voice**.
2. Under **Bill voice calls to**, choose Workspace default, Organization
   credentials, or Creator's personal credentials, as permitted.
3. Choose an available **Voice model**. Read the billing or availability message
   beneath the controls.
4. Set the voice preference. If the model offers an extended-thinking
   option, test its effect on response quality and delay before enabling it.
5. Save, preview, and publish.

Manage personal keys under **Your AskLits → My voice provider keys**; organization
administrators manage shared keys under **Organization voice provider keys** in
workspace settings. These keys apply only to supported voice models and do not add
models to the text-model selector.

Choose a provider, enter the required fields, and save. Studio lists the providers
you have saved keys for, but hides the keys themselves. Keep your own secure copy. Removing or replacing a key can interrupt assistants that
rely on it. If you choose Creator's personal credentials, participant voice calls use that
creator's provider account. Check who will pay before sharing the AskLit or
transferring ownership.

If local development rejects saving provider keys because it uses the default
secret, follow the [deployment guide](studio-deployment.md) to configure a private
server secret. Do not put provider keys in prompts, source documents, or shared
workspace files.

## Use a voice conversation

1. Choose **Start voice** and allow microphone access.
2. Wait for the opening, if one is configured, then for **Listening…**.
3. Speak your turn. AskLit sends it automatically after you finish speaking.
4. Wait for the reply, then speak again when the interface returns to Listening.

During a voice session, a panel replaces the text box, attachment button, and
send arrow. The transcript remains visible above it.

| Status or control | What it means |
| --- | --- |
| Starting… / Preparing opening… | Voice or the opening audio is getting ready |
| Listening… | The microphone is listening for your turn |
| Transcribing… | Converting your speech to text |
| Thinking… | The assistant is preparing the answer |
| Speaking… | The reply is playing aloud |
| Done speaking | Finishes the current recording when this control is available |
| End voice | Stops the voice session and restores the text composer |
| Switch to typing | Stops voice and moves focus to the text box |
| Read reply | Plays a reply aloud when voice chat is off |

Any unfinished text stays in the text box during voice chat and returns when you
switch back. In every voice mode, spoken turns send automatically; you cannot edit
them before they send.

Wait for Listening before starting your next turn. Interruption and overlap
handling vary by voice model, so test them before designing an exercise that
requires talking over the assistant. Changing tabs can stop voice. Sessions also
have time and turn limits; follow the displayed message to restart or begin a
new conversation.

## Test the opening and voice cache

The **Opening message** supplies the first spoken greeting. Keep it short so the
participant can start talking soon. Changing it requires saving and publishing
for participants.

Use **Clear voice cache** (below the opening field) to delete saved opening audio
when a greeting sounds outdated. Clearing the cache leaves
conversations and unpublished drafts alone; start a fresh voice session to hear
the regenerated greeting.

## Check voice before sharing

Test with the browser, microphone, language, and speakers or headphones your
participants will use:

1. Start voice and allow microphone access.
2. Listen to the opening.
3. Ask a question and listen to the complete reply.
4. Check that the interface returns to Listening.
5. Try a quiet pause, then a short follow-up.
6. Check that End voice stops the session.
7. Start voice again and check that Switch to typing returns you to the text box.

Speech recognition can mishear names and numbers. Let participants correct the
conversation by speaking again or switching to text.

If a paid provider becomes unavailable, Studio may offer browser voice or switch
to it automatically where supported. Check the status or error message. For permission failures,
missing voices, billing errors, or a stalled session, use the
[voice troubleshooting table](studio-troubleshooting.md#voice).
