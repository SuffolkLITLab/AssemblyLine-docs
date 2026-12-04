---
id: studio-administration
title: Administer hosted AskLITs
sidebar_label: Studio administration
description: Manage school organizations, invitations, approvals, usage, archives, and permanent deletion.
---

# Administer hosted AskLITs

Only platform operators see the **Admin** button. Organization owners and
administrators manage their own school through **Workspace → Members & settings**.

For a new installation, see [Bootstrap an administrator](studio-deployment.md#bootstrap-an-administrator).
For the Suffolk service, request access from [litlab@suffolk.edu](mailto:litlab@suffolk.edu).

## Add a school and invite its initial professors

1. Open **Admin → Organizations → Add organization**.
2. Enter the school name and URL prefix, such as `example-law`. The prefix is
   unique across the service and uses lowercase letters, numbers, and hyphens.
3. Open **Members, invitations & usage** for the school.
4. Enter the professor's email and select Author, Administrator, or Owner.
5. Create the invitation link and share it with the recipient. **Studio does not
   send the email for you.**

Admin-issued invitations:

- Work once
- Apply to one email and organization
- Expire after seven days
- Include hosting approval

You can revoke pending invitations. Invitations created by school administrators do not grant
service-wide hosting approval.

Creating a school does not add you to it, so invite an owner to manage its
AskLits. Each local account belongs to one school. Avoid creating a second local
account with the same email. Inviting an existing local account to another school
does not move it automatically.

Use the member list and usage table to track access and usage for each school.
Studio does not enforce seat limits, manage billing subscriptions, or send invoices.
Agree on fees and allowances separately.

## Manage your workspace

Open **Workspace → Members & settings** to manage your organization. Use the
Members list to review roles and **Invite someone** to create a one-use link.
Share the link yourself; Studio does not send invitation email. Organization
invitations expire after seven days.

Members manage their own AskLits. Administrators can manage the organization's
AskLits and ordinary members. Owners can also manage administrators and owners.
Keep an active owner when changing roles. For ownership handoff, follow
[Transfer ownership](studio-publishing.md#collaborate-and-transfer-ownership).

Under **Gallery, links & sign-in**, set the gallery name and URL prefix, enable
its gallery, and choose whether the organization appears in search and accepts
join requests. Review pending requests in the membership area. Google Workspace
domains and Microsoft tenant rules grant participant access to restricted
AskLits only, without granting authoring approval.

## Manage users from Admin

Platform operators can open a user's management controls from the account list
to review organization memberships, roles, hosting approval, and available
account actions. The AskLits control lists work owned by that user. Review the
selected user and organization before changing a role or account setting.

Organization-managed local accounts also appear under **Members & settings →
Local accounts** when that feature is enabled. Create accounts, reset passwords,
or disable access there. Share any initial password directly with the recipient,
who must change it at sign-in.

## Open registration

The sign-in page reflects the installation's current registration policy. During
an open-registration period, people can create local accounts without hosting
approval, and Studio hides approval controls. Existing approvals remain saved,
and trial accounts keep their saved work. When the trial ends, unapproved authors
need approval to keep authoring and serving model answers.

Operators can change this policy as described in
[Registration policy](studio-deployment.md#registration-policy).

## Manage voice access and credentials

You do not need to enable paid voice to use browser voice. For **STT–LLM–TTS**
and hosted voice-to-voice models, check **Allow paid voice (STT–LLM–TTS and
hosted voice-to-voice)** in the workspace's **Voice** settings and set
**Paid speech requests per day**. Service operators can change the same settings
from **Admin → Organizations → Members, invitations & usage** under **Paid voice services**. The operator must also configure supported
providers. An exchange usually uses two speech requests plus a text-model call.

Voice-to-voice models also have their own availability and funding controls.
Organization or personal provider keys work even when paid voice is off. Review
those controls and **Organization voice provider keys** before asking builders
to select a model. Builders can also configure **My voice provider keys** for
creator-funded voice, where permitted. Follow the
[voice setup guide](studio-voice.md#configure-voice-to-voice).

Studio hides saved credentials after you enter them, so keep a secure copy.
Replacing or removing a key affects assistants that rely on it; test them after
rotating keys. Because provider bills and application allowances can cover
different usage, check each assistant's billing source to see which allowance
applies to its voice calls.

## Approve accounts and manage local logins

Use **Admin → Hosting approvals** to search by name, email, or account ID and
filter pending, approved, or deleted requests. Review requests before approving
hosting. When hosting approval is required, it applies to users who sign in
through OAuth too. Assigning a school role does not grant that approval.

**Delete request** hides a pending request without deleting the account or its
historical records; restore it later under **Deleted requests**. You cannot delete
requests for approved accounts or operator accounts.

For local account and sign-in settings, follow [Manage your workspace](#manage-your-workspace)
and [Manage users from Admin](#manage-users-from-admin).

## Monitor requests and cost

**Admin → Organizations** shows member counts, request volume, and estimated AI
cost for each school over the chosen period. **Members, invitations & usage**
provides school details. **Service usage** gives the overall view and monthly AI
allowance. Organization administrators can view their own school's usage from
workspace settings.

Usage includes provider attempts from public chat, preview, and evaluation,
including model judging. Reports distinguish successful, failed, unfinished,
and unknown-cost calls. Studio estimates costs from recorded token counts and configured rates. These
figures exclude Fly and Supabase hosting charges; check provider invoices for
actual charges. Usage reports never expose visitors' prompts or answers to school
administrators.

The Suffolk deployment starts with a **$100 monthly AI allowance**, measured by
UTC calendar month. The application reserves a conservative amount before a
model call; an unfinished or unknown-cost call can retain that reservation.
An AWS budget also sends alerts and can deny model invocation to the runtime
identity. Because AWS billing data lags behind live traffic, the cloud budget
alone cannot act as an instant spending cap.

| Visible reference | Meaning and operator response |
| --- | --- |
| `monthly_ai_budget_exceeded` | Application monthly allowance reached. Check committed and held amounts; wait for the next UTC month or explicitly adjust the allowance. |
| `ai_model_pricing_missing` | A selected model lacks valid pricing for the budget guard. Correct its server preset. |
| `ai_provider_access_denied` | AWS denied model access. Check the budget action, runtime IAM policy, and model permissions. |
| `ai_provider_quota_exceeded` | Provider quota reached. Inspect AWS service quotas and relevant usage. |

Increasing the application limit does not undo an AWS denial. Investigate both
controls before resuming traffic. Do not ask a user to repeatedly retry a billing
failure as a troubleshooting step.

## Archive or restore an organization

Choose **Archive** on its row in **Admin → Organizations**. Archiving:

- Hides the school from active organization lists and authors' workspace selectors.
- Pauses its public AskLits, invitations, and new AI work.
- Cancels queued tasks; already-running work may finish.
- Preserves accounts, documents, versions, and usage history.

Select **Archived organizations** to find it later, inspect its records, or
**Restore** it. Restoring resumes access to published assistants. Canceled tasks
need to be started again. Chat access that you previously revoked stays revoked.

## Delete an organization permanently

Archive it first, then select **Delete permanently** in the archived list. The
in-app confirmation explains the consequences and requires the organization name.
This is appropriate only when you accept losing its history.

Deletion removes the school's:

- AskLits and revisions
- Knowledge bases
- Conversations and attachments
- Invitations and membership records
- Per-school usage history

Studio removes managed local logins (leaving shared OAuth identities intact) and
queues private original files and export ZIPs for background deletion. Keep the
worker running to finish cleanup; a storage outage retries deletion later without
restoring the school. Existing backups remain under the deployment's separate
backup-retention policy.

Deletion waits for active work to finish. Studio refuses deletion if the school
manages a platform administrator's local login or a local login used by another
school. Resolve that account link with the operator first. Deleted organizations
have no automatic transfer or recovery button.

Anonymous monthly spending totals remain so deleting a school cannot reset the
AI budget. A minimal service audit retains the deletion action, actor, and resource
ID. Those records do not preserve the deleted school's chat or usage history.
