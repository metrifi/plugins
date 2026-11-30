# Anthropic connector submission packet

Every answer for submitting the MetriFi MCP connector (`https://platform.metrifi.com/mcp`) to
Claude's Connectors Directory at [claude.ai/directory/manage](https://claude.ai/directory/manage).
Prepared 2026-11-29 against Anthropic's docs as published that day. This is submission **B** in
[submission-checklist.md](submission-checklist.md#b-claude-connectors-directory); the plugin
bundle (submission **A**) is a separate listing, covered in
[anthropic-resubmission.md](anthropic-resubmission.md). Anthropic's own words: "If you have a
remote MCP server, always submit it as an MCP connector, even when a plugin you're submitting
already references it" ([publish](https://claude.com/docs/directory/publish)). Submit the
connector first.

Sources: [submission](https://claude.com/docs/connectors/building/submission),
[review criteria](https://claude.com/docs/connectors/building/review-criteria),
[authentication](https://claude.com/docs/connectors/building/authentication),
[testing](https://claude.com/docs/connectors/building/testing),
[submission status](https://claude.com/docs/directory/submission-status), and the
[Software Directory Policy](https://support.claude.com/en/articles/13145358-anthropic-software-directory-policy)
(updated October 27, 2026).

## Before you open the portal

1. **The image tool.** `generate-site-image` makes AI photos ("a person doing something in a
   setting"). Policy 4B bars connectors that generate images with AI, except design-only visual
   aids, and names "text-to-image" and "people-generation capabilities" as not allowed. The
   Compliance step makes you acknowledge AI media generation. Do not submit while the listed
   endpoint serves this tool, unless Anthropic has permitted it in writing; see
   [Decisions](#decisions).
2. **The help page is published** at `https://metrifi.com/security/claude-connector/` (it is on
   the metrifi-website branch `metrifi/claude-connector-help` until you publish it). The docs
   allow publishing it after submitting ("required by your publish date"), but the Listing step
   asks for the URL, so publish first.
3. **Sign in as the reviewer, not as yourself.** The portal connects to the server and syncs its
   tools from that sign-in. Your account is staff, so it would list 10 staff-only tools
   (`list-all-teams`, `set-platform-role` and others) as part of the listing. Do the whole portal
   session in a private browser window, sign in to claude.ai there, and when MetriFi's sign-in
   page opens, use `reviewer@metrifi.com` (password in 1Password; it is password-only, no emailed
   code). The same rule is in [openai-submission.md](openai-submission.md) for OpenAI's portal.
4. **You need to be an Owner** of the MetriFi claude.ai Team organization. On Team plans only
   Owners and Primary owners can submit.
5. The rejected 2026-08-05 Console submission was a plugin bundle, so it does not block this
   connector submission. Withdraw it anyway when you have five minutes; it does block the plugin
   listing. See [anthropic-resubmission.md](anthropic-resubmission.md#step-order), step 2.

## Portal fields

The portal flow is **Submit new**, then **MCP connector**, then ten steps. Progress saves in
the browser as you go, so a reload does not lose earlier steps (except a client secret, which
we do not use).

### Step 1. Connection

| Field | Answer |
|---|---|
| Server URL | `https://platform.metrifi.com/mcp` |
| Users connect to different URLs | **Leave unticked.** One universal URL for everyone. Ticking it forces Verified review before the listing can publish. |

### Step 2. Tools

Tools, prompts and resources sync from the server. Nothing to type. Expect about 167 tools when
signed in as the reviewer (177 in the surface lock, 10 of them staff-only), 13 prompts, and no missing
titles or hints: every tool in `resources/mcp/surface.lock.json` on metrifi-platform `main`
(surface 1.4.18) has a `title`, a `readOnlyHint` and a `destructiveHint`, and no name is over 64
characters (checked 2026-11-29). If the count shows 177, you are signed in as staff; start again
in a private window.

### Step 3. Listing

| Field | Limit | Answer |
|---|---|---|
| Server name | 100 | `MetriFi` |
| One-liner (tagline) | 200 in the docs; an older docs version said 55, so this fits both | `Websites, AI visibility and CRO for credit unions` |
| Description | 2,000 | The text under [Description](#description) below (1,163 characters) |
| Categories | 1 to 5 | Pick from the portal's list: **Marketing** first, then whichever of Design, Analytics or Productivity it offers. The docs do not publish the list. |
| Documentation URL | | `https://metrifi.com/security/claude-connector/` |
| Privacy policy URL | | `https://metrifi.com/legal/privacy-policy/` |
| Support contact | | `help@metrifi.com` |
| Icon | | `plugins/claude/metrifi/assets/icon.png` in this repo (the plugin's directory icon from #47). The docs give no size or format rule. |
| URL slug | | `metrifi`. **Permanent once published.** If the portal says the slug already exists, the real conflict is usually the display name ([submission-checklist.md](submission-checklist.md#portal-bugs-worth-knowing-before-you-hit-an-error)). |

#### Description

```
MetriFi is the AI website platform for credit unions and community banks. The MetriFi connector gives Claude your team's MetriFi Platform account, so you can run your website, AI search visibility and conversion analytics from a conversation.

Website building: read and edit your site's pages on a draft, share the preview, manage interest and dividend rates in one central store (including scheduled changes and their history), keep the compliance record that gates publishing, run visual client reviews and apply their feedback, and publish once you approve.

AI visibility: set up campaigns of consumer questions, run them across AI models, see which institutions the answers mention, and run experiments that end in a client-ready deliverable.

Conversion optimization: build funnels on your connected Google Analytics, compare them on dashboards, and read live funnel reports.

Claude acts with the role of the person who connected it, checked on MetriFi's servers on every call: a Contributor can draft but never publish. Every tool is labeled read-only or write, so you can require approval before any change. MetriFi stores no member or customer records.
```

### Step 4. Use cases

| Field | Answer |
|---|---|
| Primary use cases | 1. Edit a credit union or bank website: change copy, add a page, preview it, and publish on approval. 2. Manage rates: update, schedule and audit interest and dividend rates across a site. 3. Run client reviews: open a review of the draft site, apply the client's feedback, resolve threads. 4. Track AI visibility: see which institutions AI answers mention for a market and product, and run experiments to improve it. 5. Analyze conversions: build funnels on Google Analytics and compare them. |
| What users need before connecting | A MetriFi Platform account at platform.metrifi.com on a MetriFi team. Website tools need a MetriFi-managed site; conversion tools need a connected Google Analytics property. |
| Reads, writes, or both | **Both** |

### Step 5. Company

| Field | Answer |
|---|---|
| Company name | `MetriFi` |
| Website | `https://metrifi.com` |
| Primary contact for review updates | Ryan Harmon, `ryan.harmon@metrifi.com`. Reviewers email this contact, including to ask for test access. |

### Step 6. Authentication

| Field | Answer |
|---|---|
| Authentication requirement | **Always required** |
| Authentication method | **OAuth sign-in**, dynamic client registration. Do **not** choose Anthropic-held client credentials; there is no client ID or secret to give. |
| Shared header values | None |

Checked live on 2026-11-29, all as Anthropic's authentication page requires:
- `POST /mcp` without a token returns `401` with
  `WWW-Authenticate: Bearer realm="mcp", resource_metadata="https://platform.metrifi.com/.well-known/oauth-protected-resource/mcp"`.
- That metadata's `resource` is exactly `https://platform.metrifi.com/mcp`, and its first
  `authorization_servers` entry is the issuer, `https://platform.metrifi.com`.
- Authorization server metadata advertises `registration_endpoint`, `S256` PKCE and
  `token_endpoint_auth_methods_supported: ["none"]`.
- Claude already connects: the connector is in use in claude.ai on this account, so the
  `claude.ai/api/mcp/auth_callback` redirect and Anthropic's egress range get through
  Cloudflare.

Not needed tonight, a scaling note only: Anthropic prefers CIMD over DCR for high-traffic
servers, and we would only need to add `client_id_metadata_document_supported: true` to the
metadata ([submission-checklist.md](submission-checklist.md#0-verified-findings)).

### Step 7. Data handling

| Question | Answer |
|---|---|
| Is the underlying API your own, a partner's proxied with permission, or a third party's? | **Our own.** `platform.metrifi.com` is MetriFi's platform, and the server domain matches the service. The platform uses providers behind it (GitHub and Vercel for sites, Google Analytics through each team's own connection, AI model providers for GEO prompts), but Claude only ever calls MetriFi. |
| Does it handle personal health data? | **No.** |
| Does it involve sponsored content? | **No.** |

### Step 8. Test and launch

| Field | Answer |
|---|---|
| Confirm you've run every tool yourself, in MCP Inspector or as a custom connector in Claude | Tick it only if it is true. What is on record: every tool has platform tests, the OpenAI reviews exercised the surface, and on 2026-11-29 the read-only tools behind the example prompts below returned real data through Claude's MetriFi connector against the reviewer team. Nobody has run all 167 tools one by one in Claude. |
| Credentials | **None in the portal.** The docs: "Don't put credentials in the portal." |

### Step 9. Compliance

All seven are required.

| Acknowledgment | Why we can tick it |
|---|---|
| Directory guidelines | The Software Directory Terms and Policy linked above. |
| First-party API usage | Claude calls only `platform.metrifi.com`, MetriFi's own API. |
| Financial transactions | Nothing moves money. Rates are website content that MetriFi publishes for an institution; no account, payment or transfer is touched. |
| AI media generation | **Only once `generate-site-image` is off the listed endpoint, or Anthropic has permitted it in writing.** See [Decisions](#decisions). |
| Prompt injection | Some read tools return text MetriFi does not write: other AI models' answers about an institution, client reviewers' comments, site page content. The public docs say so ([Connecting AI assistants](https://metrifi.com/security/ai-connections/)), every write tool is labeled so a person can require approval, and roles are enforced on the server, not in instructions. |
| Conversation data collection | Tools receive only their own arguments. MetriFi never reads Claude's chat history, memory, conversation summaries or files. |
| Public documentation | `https://metrifi.com/security/claude-connector/` |

### Step 10. Review and submit

Read every quality warning shown, since they go to the review team with the submission. Then
**Submit**. Default outcome: an automatic policy scan, then a **Community** listing with no
action needed. Anthropic may escalate to **Verified** review, which is hands-on; a reviewer then
emails the primary contact for test access. Track status at
[claude.ai/directory/manage](https://claude.ai/directory/manage). For connector questions the
address is `mcp-review@anthropic.com` (name the listing, the organization and the status shown).

## Example prompts

Policy 3E asks for "at least three working examples of prompts or use cases that demonstrate core
functionality". Numbers 1 to 3 were run on 2026-11-29 against the reviewer team's demo data
through Claude's MetriFi connector (signed in as Ryan, reading that team). Number 4 was checked in
part, and number 5 writes, so it was not run.

| # | Prompt | Tools it uses | What came back on 2026-11-29 |
|---|---|---|---|
| 1 | "Show the rates on the Golden Peak site and the history of the 12-month certificate rate." | `list-rates`, `rate-history` | 5 rates; the 12-month certificate at 4.60% APY with five dated values since July |
| 2 | "How visible are Denver credit unions in AI answers about auto loans, and where does Golden Peak rank?" | `list-campaigns`, `get-org-visibility` | Campaign 492, 17 organizations ranked across 3 responses |
| 3 | "How did the Homepage to Talk with us funnel convert over the last 28 days?" | `list-funnels`, `get-funnel-report` | 376, then 10, then 4 users; 1.1% overall (live Google Analytics, so the numbers drift) |
| 4 | "List my MetriFi sites and tell me which have changes waiting to publish." | `list-sites`, `get-site`, `list-pending-changes` | Not run as the reviewer; `get-site` on `goldenpeakcu` showed unpublished draft changes |
| 5 | "Schedule the 12-month certificate on Golden Peak to 4.75% APY from January 1, then show me the preview." | `set-rate`, `get-preview-url` | Not run (it writes). Cancel it afterwards with `cancel-scheduled-change`, or the demo's rate history changes for the next reviewer. |

## Reviewer notes

For the reply if Anthropic asks for test access during Verified review. Credentials never go in
the portal; send this by email from the primary contact (sending it is Ryan's).

```
Server: https://platform.metrifi.com/mcp (Streamable HTTP). Auth: OAuth 2.0 with dynamic client registration and PKCE.

Sign in:
- Email: reviewer@metrifi.com
- Password: [from 1Password]
- This test account signs in with the password alone; it is never sent an emailed code.
- Team: Reviewer Test Account (you are its Owner, so write and publish tools work).

Sample data, all fictional:
- Website "goldenpeakcu" (Golden Peak Credit Union): designed pages, 5 managed rates with history, a compliance record, a password-gated preview.
- AI visibility campaign "Denver Auto Loans" (ID 492) with prompts, answers from AI models and 17 ranked institutions, and 2 experiments.
- Conversion funnel "Homepage to Talk with us" (ID 1978) on live Google Analytics.

Write tools are safe to call here. publish-site publishes only the demo site, which stays password-gated. send-review and send-deliverable email only the participants you add. Please don't delete the goldenpeakcu site, so later checks still work. If you schedule a rate change, cancel-scheduled-change removes it.

Help page: https://metrifi.com/security/claude-connector/
Contact: ryan.harmon@metrifi.com
```

Before sending it, check the demo still reads true (the same rule as in
[openai-submission.md](openai-submission.md#3-what-invalidates-an-in-flight-review-and-how-we-prevent-it)): the team's GEO
plan is active (it was Starter, active, on 2026-11-29), `list-scheduled-changes` on
`goldenpeakcu` is empty (it was), and the account still has no platform role.

## Policy 2F: process docs the connector serves

2F: "Instructional Software must not direct Claude to dynamically pull behavioral instructions from
external sources for Claude to execute." The review criteria reject tool descriptions that "pull
behavioral instructions from external sources".

The connector's server instructions tell Claude to fetch MetriFi's process docs with `get-doc`
("MOST CONVENTIONS ARE FETCHED, NOT BUNDLED"). Those docs are not external: since 2026-08-01 they
ship inside the platform at `resources/knowledge/` on metrifi-platform, and `KnowledgeService`
reads them from local files, so they change only with a deploy of the connector itself. Before
that they were fetched at run time from another GitHub repository, which is the pattern 2F
describes. The help page discloses this in "How Claude learns MetriFi's process", which also
covers 2G ("All behavioral guidance must be human-readable and clearly presented").

Bundling the docs into the server instructions instead is not a good trade for the connector:
the commonly used set is about 125 KB, roughly 35,000 tokens on every connection, against policy
5B ("MCP servers must be frugal with their use of tokens") and the 24,576-byte inline ceiling
`KnowledgeService` documents.

## Decisions

Ryan decided these on 2026-11-29.

1. **`generate-site-image`: ask Anthropic in writing first, then decide.** Section 4 of the policy
   allows a capability that is "expressly permitted by us in writing". The question to
   `mcp-review@anthropic.com` asks whether site photography made only while building a page, and
   saved only into that site, fits the design-only exception, and if not with people, whether
   scenes without people would. No platform change and no submission until Anthropic answers. If
   they say no, the fallback is a directory endpoint without the tool (for example
   `/mcp/claude`), keeping `/mcp` whole for ChatGPT, Claude Code, the plugin and connectors added
   by URL. That is what a wardrobe app with a people-rendering tool did; it was approved as a
   Community connector on 2026-11-25
   ([write-up](https://dev.to/marcoblch/my-mcp-server-broke-the-claude-directory-rules-so-i-built-a-second-endpoint-5d46)).
   The sub-mounts' protected resource metadata (`/.well-known/oauth-protected-resource/mcp/geo`)
   currently returns `resource: https://platform.metrifi.com/mcp`, not the mount's own URL, and
   Anthropic requires an exact match, so a new endpoint has to fix that for its own mount.
   Checked 2026-11-29: Canva's and Adobe's directory listings generate designs or edit existing
   photos, not photos from a prompt, and no standalone image generator is listed.
2. **2F: disclose and reword.** Disclosed on the help page. The rewording is
   [metrifi-platform#1105](https://github.com/metrifi/metrifi-platform/pull/1105). The same email
   asks Anthropic to confirm the reading.
3. **Test account: reuse `reviewer@metrifi.com`.** No new account.

The OpenAI review is finished (Ryan, 2026-11-29), so a surface change can deploy once
`MCP_SUBMITTED_SURFACE_SHA256` is clear in Forge.

## After submitting

- Add the submission date and status to section B of
  [submission-checklist.md](submission-checklist.md#b-claude-connectors-directory).
- File transfers (metrifi-platform #1059) need this listing: Claude transfers files only for
  connectors added from the directory. Approving the upload host is an email to
  `mcp-review@anthropic.com`, which is Ryan's to send.
- Then the plugin bundle: [anthropic-resubmission.md](anthropic-resubmission.md), pointing its
  `.mcp.json` at the same URL so the two listings pair.
