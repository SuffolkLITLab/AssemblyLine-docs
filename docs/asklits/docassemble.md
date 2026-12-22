---
id: docassemble
title: Embed an AskLit in a Docassemble interview
sidebar_label: Docassemble interviews
description: Install docassemble.AskLIT, connect a published assistant with asklit_config, and let participants choose whether to share interview questions and selected answers.
---

# Embed an AskLit in a Docassemble interview

A participant reaches "Who would you like to name as trustee?" and wants
to know how that role differs from a guardian. With **AskLIT · Need help?**
they can ask without leaving the interview. The chat stays available as
they move between screens. It never fills in or submits their answers.

![Docassemble trustee question with AskLIT open beside it. The participant has typed a question and can turn off interview sharing before sending.](../assets/asklit/studio/docassemble-chat.png)

The [docassemble.AskLIT package](https://github.com/SuffolkLITLab/docassemble-AskLIT)
adds the chat panel and connects it to a published AskLit. On phones the
panel opens from the bottom. Use it for text questions. Voice, file uploads,
and interactive tool and rule forms are available in the full AskLit chat
when enabled.

## Connect the two servers

1. **In [Studio](https://asklit.suffolklitlab.org)**, choose an AskLit or
   [build one](studio.md#build-and-publish-your-first-asklit). Give it
   instructions and sources for the questions people ask during the
   interview. Keep the prompt broad enough for the whole interview.
   For example, ask it to explain unfamiliar terms in plain language and
   use a concrete example if the participant asks again.
2. Under **Settings → Sharing**, choose **Unlisted** or **Public**, then
   **Save access & link**. [Publish the AskLit](studio-publishing.md).
   Anyone with the link or ID can use it, even outside Docassemble.
   The embedded chat can't unlock a password or sign someone in.
3. Choose **Settings → Sharing → Integration → Copy bot ID**. You'll paste
   this public identifier into the interview. Keep API keys out of the YAML.
4. **On the AskLit server**, ask the administrator to allow requests from
   your Docassemble site. Give them the exact origin, such as
   `https://interviews.example.org`. Include a nonstandard port if needed.
   Leave off the interview path and trailing slash. The administrator adds
   the origin to the comma-separated `ASKLIT_CORS_ORIGINS` setting, keeping
   any existing entries. For Suffolk hosting, contact
   [litlab@suffolk.edu](mailto:litlab@suffolk.edu).
5. **On the Docassemble server**, open
   [Package Management](https://docassemble.org/docs/packages.html).
   Install `https://github.com/SuffolkLITLab/docassemble-AskLIT` from
   GitHub, branch `main`. If you don't have package access, ask the
   Docassemble administrator to install it. For [translated chat phrases](#translate-the-chat-phrases),
   check that the installed package is version 0.1.7 or later.

:::note Check the installed version

The examples below describe features through **0.1.9**, which is in
development. Version 0.1.5 on GitHub starts with sharing unchecked,
omits conditional labels and lacks the `include_help` setting. Check
Package Management before relying on a newer setting, especially to
exclude sensitive details.
:::

## Add chat to an existing interview

Add these two blocks to your interview and replace `YOUR_PUBLIC_BOT_ID`
with the ID you copied. Separate the blocks from the rest of your YAML
with `---`. If you already have an `include` list, add the package line to it.

```yaml
include:
  - docassemble.AskLIT:asklit.yml
---
variable name: asklit_config
use objects: False
data:
  bot_id: "YOUR_PUBLIC_BOT_ID"
```

That's enough for the Suffolk LIT Lab server. If you host AskLit elsewhere,
add `base_url: "https://asklit.example.org"` under `data`, aligned with
`bot_id`. Use the server origin without `/api` or a chat page path.

Run the interview and select **AskLIT · Need help?**. Uncheck the sharing
box if selected and ask a general question. The assistant receives your
message. It won't automatically know which interview question you mean.

## Let participants share a past answer

To follow along, copy the package's
[complete estate planning demo](https://github.com/SuffolkLITLab/docassemble-AskLIT/blob/main/docassemble/AskLIT/data/questions/demo.yml)
into your Playground and replace its placeholder bot ID. The demo first
asks the participant to name a guardian and stores that answer in
`guardian_name`. The next question has `id: trustee`.

For your own interview, expand the existing `asklit_config` block to share
the guardian's name only on the trustee screen.

```yaml
variable name: asklit_config
use objects: False
data:
  bot_id: "YOUR_PUBLIC_BOT_ID"
  interview: Estate planning
  screens:
    trustee:
      answers:
        Guardian: guardian_name
      guidance: >-
        If asked for suggestions, mention the guardian as one possible
        trustee and explain a tradeoff. Leave the decision to the participant.
```

- `trustee` must match the **question ID** of the screen where the
  participant needs help. Give each question a unique, stable `id`.
- `Guardian` is the label the participant will see in the preview.
  `guardian_name` is the **variable** from the earlier question. Studio
  receives the label and value only if the participant shares them.
- `guidance` gives the model a hint for this screen. Put instructions that
  should always apply in the [Studio prompt](studio-sources.md#write-instructions).

### Test the sharing preview

1. Enter `Alex` for the guardian and choose **Continue**.
2. On the trustee screen, open **AskLIT · Need help?**, uncheck the
   sharing box, and expand
   **Sharing details, terms & privacy**. Scroll within the panel to
   **Preview optional details**. Look for the trustee question and
   `Guardian — Alex`.
3. Check **Include the current question and selected past answers with each
   message**. Ask "How does this role differ from the one I just chose Alex
   for?" Check the reply against your sources.
4. Choose **Minimize**, move to another screen, and reopen the preview.
   The guardian's name should no longer appear in the selected answers.
   The earlier chat may still mention Alex.

## Control what the assistant sees

Starting with version 0.1.6, new chats start with sharing checked and a
visible reminder. Earlier versions start unchecked. To start unchecked on
either version, add `consent: opt-in` under `data` alongside `bot_id`.
When upgrading to 0.1.9, a participant who turned sharing off stays opted
out. A participant returning to an older chat under explicit opt-in may
need to confirm sharing again.

Once the participant opens chat, Docassemble
loads the selected answers into the interview page and updates the preview
as the participant navigates. Only sending a message with sharing on sends
the current details to AskLit and its AI provider.

The preview can include the question ID, language, question and explanatory
text, field labels, answer choices, and any earlier answers you selected.
It excludes unsent field values, uploads and defaults. A name or account
number already printed in a question or help panel can still appear.

### Share visible labels and collapsed help

In **0.1.9**, both features work automatically when sharing is on. You
do not need to write `guidance` for every screen.

- **Conditional labels.** Suppose choosing **Married** reveals “Have
  prenuptial or postnuptial agreements been signed?” AskLit can use that
  label to understand “What are the agreements?” If the participant
  changes the selection and the field disappears, its label drops out of
  the next message. The label alone can reveal which option the participant
  chose, even before they select **Continue**.
- **Collapsed help.** AskLit can use explanatory text even if the participant
  never expands it. This includes Assembly Line's `collapse_template`,
  Bootstrap accordion items, HTML `<details>` and Docassemble's question
  help button. The adapter skips panels containing form fields. Help and
  the subquestion share a 3,000-character limit.

To test, leave the help panel closed. Open **Sharing details, terms & privacy**
and check that the explanation appears once. Ask “Can you explain that
example in simpler words?” Then change a selection that reveals another
question and check that the preview updates before sending a message.

Set either option to `False` under `data` to turn it off for the whole
interview. You can override each setting under a question ID. This example
omits conditional labels everywhere except the marriage screen and excludes
help on the account screen.

```yaml
variable name: asklit_config
use objects: False
data:
  bot_id: "YOUR_PUBLIC_BOT_ID"
  visible_conditional_labels: False
  screens:
    marital_status_question:
      visible_conditional_labels: True
    account:
      include_help: False
```

### Replace sensitive screen text

For a sensitive screen, replace the question with neutral text and omit
previous answers. Replace the `account` entry above with the following, using
your question's ID in place of `account`.

```yaml
    account:
      safe_question: Enter the account information from your statement.
      answers: {}
```

`safe_question` replaces the rendered question and leaves out the
subquestion, help, field labels and choices. `answers: {}` clears the list of
selected answers for that screen. Neither setting removes earlier messages.

:::caution Choose only answers the participant may see

Screen settings control the preview. A participant can request the details
for another configured screen. Keep confidential staff notes and hidden
answers out of every mapping. Use fictional facts for testing.
:::

### Other settings under `data`

| Setting | What it controls |
| --- | --- |
| `visible_conditional_labels` | In 0.1.9, defaults to `True`. Shares visible conditional labels without their choices or values. |
| `include_help` | In 0.1.9, defaults to `True`. Includes [collapsed help](#share-visible-labels-and-collapsed-help) in the preview. |
| `answers` | Selects past answers for all screens. A screen's own `answers` replaces this list. By default no past answers are selected. |
| `interview`, `jurisdiction` | Short descriptions to include with shared details. |
| `profile` | The published prompt key. Defaults to the first public profile. |
| `footer` | Plain text above the message box. Omit it for the translated default or set `footer: ""` to hide it. |
| `consent` | `opt-in` starts unchecked. `notice` starts checked and displays a reminder. Participants can switch sharing off. |
| `retention_days` | For custom hosts, set this positive integer to match the server's `ASKLIT_RETENTION_DAYS`. It controls the notice and how long Docassemble keeps the chat connection. |

For an object, select a specific value such as `children[0].name.first`.
Only previously defined text, numbers, and yes/no values appear. The package
includes up to 30 answers of up to 500 characters each. Long screens can
leave less room for answers. Check the preview.

## Translate the chat phrases

With **docassemble.AskLIT 0.1.7 or later**, the chat controls follow the
interview's current language. The package defines the phrases as Docassemble
templates in `data/questions/strings.yml`. Translate them with the same
XLSX or XLIFF files you use for interview questions. Even the chat buttons,
such as **Send**, use these interview templates.

### Try the Spanish example

1. [Download the Spanish chat phrases](/assets/asklit/asklit-es.xlf)
   and save the file as `asklit-es.xlf` in your package's `data/sources`
   folder or the Playground's **Sources**. This sample covers the 51
   English phrases in version 0.1.9. For older versions, compare the source
   text with your installed templates. Have a fluent reviewer check the
   translations and privacy wording before using them with participants.
2. Put `translations` at the top of the interview, **before any questions
   or includes**. If you already have a `translations` list, add the
   filename to it. Keep your existing `asklit_config` block.

```yaml
translations:
  - asklit-es.xlf
---
include:
  - docassemble.AskLIT:asklit.yml
```

3. [Switch the interview language](../components/AssemblyLine/translation.md#methods-to-change-interview-language)
   to Spanish (`es`). Loading the file makes the translation available.
   It doesn't change the language by itself.
4. Look for **AskLIT · ¿Necesita ayuda?**. Open the chat and check that
   **Send** reads **Enviar**. Type a draft, change the interview language
   back to English, and check that the controls change while the draft,
   conversation, and sharing choice stay in place.

### Prepare phrases for another language

Use [Prepare Translation Files](../components/AssemblyLine/translation.md#making-a-translation-file)
after adding the AskLit include. Check the resulting file against
`docassemble.AskLIT`'s `strings.yml`, especially after a package update.
You can also adapt the Spanish XLIFF sample. Change `target-language="es"`
to your interview's language code and replace each `<target>` translation.

- Keep the English source text exactly as written, including punctuation
  and spaces. Translate the phrase, leaving the template name unchanged.
  For example, the source for `asklit_ui_send` is `Send`.
- Preserve `{days}` in the message about how long the service keeps chats.
  The one-day message has a separate translation.
- Include the sharing notice, screen reader labels, confirmation prompts,
  and errors. Open the privacy details to check that the translated notice
  displays the correct number of days.
- Omit `footer` from `asklit_config` to use the translated
  `asklit_chat_footer` template. A custom footer replaces it in every language.

The translation file changes the interface. It leaves earlier messages and
linked policy pages in their original language. Translate your own wording,
including `safe_question`, `guidance`, and answer labels such as `Guardian`,
separately. To guide the language of new replies, set and test the
[assistant's instructions](studio-sources.md#write-instructions) in Studio.

## Resume or clear a conversation

A conversation keeps the published version it started with. To test new
instructions, start a new chat after publishing.

The same participant can reopen a saved interview and resume the chat
while it's available. Restored history includes text only. People sharing
an anonymous interview session may also share its chat. Signing in changes
which chat the participant can access.

Turning sharing off stops future messages from including screen details.
Earlier messages and replies can still contain them. **Clear chat** deletes
the AskLit conversation. In 0.1.9, sharing stays off after clearing or
expiry if the participant turned it off. Docassemble stores a separate
opt-out flag in Redis until the participant turns sharing back on.
With `consent: opt-in`, clearing always turns sharing off.
Closing or restarting the interview doesn't delete the chat.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| No **AskLIT · Need help?** button | Confirm the package is installed and the interview includes `docassemble.AskLIT:asklit.yml`. |
| Chat opens but sending fails | Check the published bot ID and access mode. Ask the host to verify the Docassemble origin in `ASKLIT_CORS_ORIGINS`. |
| Some chat labels stay in English | Check the package version, translation file order, target language code, and exact English source phrase. For a footer, check for a custom `footer` setting. |
| A past answer is missing | Compare the screen key with the question's `id`. Make sure the participant submitted the earlier answer and the variable holds a single value. |
| The chat changed in another tab | Reload before continuing. Tabs don't update each other live. |
| History is unavailable | Ask the host to check that the AskLit server supports [embedded chat context and history](https://github.com/SuffolkLITLab/asklit/blob/main/docs/widget.md). |
