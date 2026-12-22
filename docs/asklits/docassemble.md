---
id: docassemble
title: Embed an AskLit in a Docassemble interview
sidebar_label: Docassemble interviews
description: Add AskLit chat to a Docassemble interview, choose which details participants can share, and translate the chat controls.
---

# Embed an AskLit in a Docassemble interview

Suppose a participant reaches "Who would you like to name as trustee?"
and wonders how a trustee differs from a guardian. They can open
**AskLIT · Need help?** and ask right there. The conversation follows
them from screen to screen. AskLit never fills in or submits their answers.

![The AskLIT panel beside the trustee question, with the sharing checkbox above the chat and a draft message below.](../assets/asklit/studio/docassemble-chat.png)

The [docassemble.AskLIT package](https://github.com/SuffolkLITLab/docassemble-AskLIT)
connects this panel to a published AskLit. On phones, the panel slides up
from the bottom. It supports text chat. For voice, file uploads, or
interactive tool and rule forms, participants can open the full AskLit
if you've enabled those features.

## Connect the two servers

### Publish the assistant

1. In [Studio](https://asklit.suffolklitlab.org), open an AskLit or
   [build one](studio.md#build-and-publish-your-first-asklit). Choose
   sources and instructions that apply throughout the interview. For
   example, ask the assistant to explain unfamiliar terms in plain language
   and give an example if someone asks for clarification.
2. Under **Settings → Sharing**, choose **Unlisted** or **Public**, select
   **Save access & link**, and [publish the AskLit](studio-publishing.md).
   Anyone with the link or bot ID can use the assistant outside the
   interview. The chat panel has no password field or sign-in option.
3. Choose **Settings → Sharing → Integration → Copy bot ID**. You'll need
   this ID for the interview. Keep API keys out of the YAML.

### Set up the servers

Give the AskLit administrator your Docassemble site address (its **origin**),
such as `https://interviews.example.org`. Include the port if your site
uses a nonstandard one. Leave off the interview path and trailing slash.
Ask the administrator to add this address to `ASKLIT_CORS_ORIGINS` on the
AskLit server. Separate multiple addresses with commas. For Suffolk hosting,
contact [litlab@suffolk.edu](mailto:litlab@suffolk.edu).

On the Docassemble server, open [Package Management](https://docassemble.org/docs/packages.html).
Install `https://github.com/SuffolkLITLab/docassemble-AskLIT` from GitHub
using the `main` branch. If you don't have access, ask your Docassemble
administrator to install it.

:::note Check your version in Package Management

These examples use **docassemble.AskLIT 0.1.9**, available from the
package's `main` branch. Earlier versions handle sharing differently.
Check the installed version and test the sharing preview before using
the interview with participants.
:::

## Add chat to an existing interview

Paste these blocks into your interview. Replace `YOUR_PUBLIC_BOT_ID` with
the ID from Studio. If you already have an `include` list, add the package
line to it. Separate YAML blocks with `---`.

```yaml
include:
  - docassemble.AskLIT:asklit.yml
---
variable name: asklit_config
use objects: False
data:
  bot_id: "YOUR_PUBLIC_BOT_ID"
```

The package connects to the Suffolk LIT Lab server by default. For another
host, add `base_url: "https://asklit.example.org"` under `data`, aligned
with `bot_id`. Use the server origin without `/api` or a chat page path.

Run the interview and open **AskLIT · Need help?**. With the sharing box
unchecked, ask a general question. AskLit receives your message without
the interview details.

## Let participants share a past answer

Copy the [estate planning demo](https://github.com/SuffolkLITLab/docassemble-AskLIT/blob/main/docassemble/AskLIT/data/questions/demo.yml)
into your Playground. The first question stores the guardian's name in
`guardian_name`. The next question asks about a trustee and has the ID
`trustee`.

Replace the demo's `asklit_config` block with this one and paste in your
bot ID. This lets participants share the guardian's name on the trustee
screen only.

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

Under `screens`, use the question's `id` as the key. Give each question a
unique ID that will stay the same if you edit the wording.

In `Guardian: guardian_name`, the text on the left is the label in the
preview. The name on the right tells Docassemble which answer to look up.

Use `guidance` for a hint about this screen. It can't override the
[Studio prompt](studio-sources.md#write-instructions). If you want the
assistant to suggest a person as an option, make sure the prompt allows it.

### Test the sharing preview

1. Enter `Alex` for the guardian and choose **Continue**.
2. On the trustee screen, open **AskLIT · Need help?**. Make sure the
   sharing box is unchecked. Expand **Sharing details, terms & privacy**
   and scroll to **Preview optional details**. You should see the trustee
   question and `Guardian — Alex`.
3. Check **Include the current question and selected past answers with each
   message**. Ask "Who could I consider as trustee?" Leave Alex's name out
   of the message so you can tell whether the assistant uses the shared
   answer. Check the reply against your sources.
4. Choose **Minimize**, enter `Sam` for the trustee, and choose **Continue**.
   Reopen the preview on the last screen.
   The list of selected answers should no longer include Alex. Earlier
   chat messages may still mention the name.

## Control what the assistant sees

When someone opens chat, Docassemble loads the answers you selected into
the interview page, even if sharing is off. The preview updates as the
participant moves between screens. AskLit and its AI provider receive
these details only when the participant sends a message with sharing on.

In version 0.1.6 and later, new chats start with the sharing box checked
and a reminder above the messages. To start with the box unchecked, add
`consent: opt-in` under `data`, alongside `bot_id`. If someone turned sharing off,
upgrading to 0.1.9 keeps it off. With `consent: opt-in`, someone returning
to an older chat may need to confirm sharing again.

The preview can include the question ID, language, question text,
explanation, field labels, answer choices, and past answers you select.
It omits uploads, default values, and answers the participant hasn't
submitted. Check the wording on the screen, too. A question or help panel
may already contain a name or account number.

### Share visible labels and collapsed help

Version 0.1.9 includes visible conditional labels and collapsed help by
default. These can give AskLit enough context to answer a follow-up
question without a separate `guidance` entry for every screen.

**Conditional labels.** Suppose choosing **Married** reveals a field
labeled "Have you signed a prenuptial or postnuptial agreement?"
The label helps AskLit understand a follow-up like "What are those
agreements?" The preview omits the field's choices and
value. The label alone can reveal that the participant chose **Married**,
even before they select **Continue**.

Try changing the selection so the field disappears. Make sure its label
disappears from the preview before sending the next message.

**Collapsed help.** Leave the help panel closed and check that its
explanation appears once in the preview. With sharing on, ask "Can you
explain that example in simpler words?"

AskLit can use help from Assembly Line's `collapse_template`, Bootstrap
accordions, HTML `<details>`, and Docassemble's question help button.
It skips panels with form fields. Help and the subquestion share a limit
of 3,000 characters.

To leave out either kind of text throughout an interview, set
`visible_conditional_labels` or `include_help` to `False` under `data`.
A setting under a question ID overrides that default. This example includes
conditional labels only on the marriage screen and omits help on the
account screen.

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

If the account question itself contains personal details, give AskLit a
neutral version. Replace the `account` entry above with this one, using
the ID of your own question.

```yaml
    account:
      safe_question: Enter the account information from your statement.
      answers: {}
```

With `safe_question`, the preview shows your wording in place of the
question and omits the subquestion, help, field labels, and choices.
Use `answers: {}` to omit past answers on this screen, too.
Earlier chat messages stay in the conversation.

:::caution Keep private notes out of the chat settings

A participant can request details for another screen, even if the
interview hasn't shown it yet. Only select answers the participant may
see. Keep confidential staff notes and hidden answers out of every
screen's settings. Test with fictional answers.
:::

### Other settings under `data`

| Setting | What it controls |
| --- | --- |
| `visible_conditional_labels` | In 0.1.9, defaults to `True`. Shares visible conditional labels without their choices or values. |
| `include_help` | In 0.1.9, defaults to `True`. Includes [collapsed help](#share-visible-labels-and-collapsed-help) in the preview. |
| `answers` | Selects past answers for all screens. A screen's own `answers` replaces this selection. The default is empty. |
| `interview`, `jurisdiction` | Short descriptions to include with shared details. |
| `profile` | The published prompt key. Defaults to the first public profile. |
| `footer` | Plain text above the message box. Omit it for the translated default or set `footer: ""` to hide it. |
| `consent` | `opt-in` starts unchecked. `notice` starts checked and displays a reminder. Participants can switch sharing off. |
| `retention_days` | For custom hosts, set this positive integer to match the server's `ASKLIT_RETENTION_DAYS`. It controls the notice and how long Docassemble keeps the chat connection. |

For a Docassemble object, select one value, such as `children[0].name.first`.
Only previously defined text, numbers, and yes/no values appear. The package
includes up to 30 answers of up to 500 characters each. Long screens can
leave less room for answers. Check the preview.

## Translate the chat phrases

In **docassemble.AskLIT 0.1.7 and later**, the chat controls follow the
interview language. Translate buttons like **Send** and the other chat
phrases in your interview's Excel translation file. The English phrases are
Docassemble templates in `data/questions/strings.yml` in the AskLit package.

### Try the Spanish example

1. [Download the Spanish chat phrases (XLSX)](/assets/asklit/asklit-es.xlsx)
   and save the file as `asklit-es.xlsx` in your package's `data/sources`
   folder or the Playground's **Sources**. This sample covers the 51
   English phrases in version 0.1.9. For older versions, compare the source
   text with your installed templates. Have a fluent reviewer check the
   translations and privacy wording before using them with participants.
2. Put `translations` at the top of the interview, **before any questions
   or includes**. If you already have a `translations` list, add the
   filename to it. Keep your existing `asklit_config` block.

```yaml
translations:
  - asklit-es.xlsx
---
include:
  - docassemble.AskLIT:asklit.yml
```

3. [Switch the interview language](../components/AssemblyLine/translation.md#methods-to-change-interview-language)
   to Spanish (`es`). Adding the file alone won't switch languages.
4. Look for **AskLIT · ¿Necesita ayuda?**. Open the chat and check that
   **Send** reads **Enviar**. Type a draft, change the interview language
   back to English, and check that the controls change while the draft,
   conversation, and sharing choice stay in place.

### Prepare phrases for another language

After you include AskLit, use [Prepare Translation Files](../components/AssemblyLine/translation.md#making-a-translation-file)
to generate a workbook. You can also make a copy of the Spanish example.

1. In column F (`tr_lang`), replace `es` in every row with the language
   code your interview uses.
2. Read the English phrase in column G (`orig_text`) and enter its
   translation in column H (`tr_text`). For example, the Spanish workbook
   pairs `Send` with `Enviar`.
3. Save the copy with a new `.xlsx` filename. Add it to **Sources** and
   list it in your interview's `translations` block.

Keep the column headings, hidden columns, and English text intact.
Docassemble matches the original phrases exactly, including spaces and
punctuation. After a package update, compare your workbook with
`strings.yml` to catch new or changed phrases.

### Check the translation
- Preserve `{days}` in the message about how long the service keeps chats.
  The one-day message has a separate translation.
- Include the sharing notice, screen reader labels, confirmation prompts,
  and errors. Open the privacy details to check that the translated notice
  displays the correct number of days.
- Omit `footer` from `asklit_config` to use the translated
  `asklit_chat_footer` template. A custom footer replaces it in every language.

Existing messages and linked policy pages stay in their original language.
Translate your own text separately, including `safe_question`, `guidance`,
and labels such as `Guardian`. To choose the language of new replies,
set and test the [assistant's instructions](studio-sources.md#write-instructions)
in Studio.

## Resume or clear a conversation

When a participant returns to a saved interview, they can reopen chat
to see the conversation until it expires. Only the text returns. People
who share an anonymous interview session may also share its chat.
Signing in changes which conversation a participant can open.

Turning off sharing keeps screen details out of future messages. Earlier
messages and replies may still contain those details. **Clear chat**
deletes the conversation from AskLit. Closing or restarting the interview
leaves the chat intact.

In 0.1.9, if someone turns sharing off, it stays off even after they clear
the chat or the conversation expires. Docassemble saves that choice
separately in Redis until they turn sharing back on. With `consent: opt-in`,
clearing the chat always turns sharing off.

To test a prompt change, publish the update and start a new chat. An
existing conversation keeps the version it started with.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| No **AskLIT · Need help?** button | Confirm the package is installed and the interview includes `docassemble.AskLIT:asklit.yml`. |
| Chat opens but sending fails | Check the published bot ID and access mode. Ask the host to verify the Docassemble origin in `ASKLIT_CORS_ORIGINS`. |
| Some chat labels stay in English | Check the package version, translation file order, target language code, and exact English source phrase. A custom `footer` overrides the translation. |
| A past answer is missing | Check that the entry under `screens` matches the question's `id`. Make sure the participant submitted the earlier answer and the variable holds a single value. |
| The chat changed in another tab | Reload before continuing. Tabs don't update each other live. |
| History is unavailable | Ask the host to check that the AskLit server supports [embedded chat context and history](https://github.com/SuffolkLITLab/asklit/blob/main/docs/widget.md). |
