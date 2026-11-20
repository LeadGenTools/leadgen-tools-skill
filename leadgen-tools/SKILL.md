---
name: leadgen-tools
description: Find B2B customers and run cold email outreach end to end with LeadGen.tools. Use when the user wants to find businesses in a niche and area (dentists in Austin, agencies in Madrid), get company emails or decision makers with verified emails, research a company before a call, verify an email list, enrich CRM records, write cold email sequences, launch campaigns with automatic follow-ups from their own Gmail/SMTP inboxes, triage replies (interested, wants a meeting, question), or automate weekly prospecting and reply briefings. Requires a LeadGen.tools API key.
homepage: https://leadgen.tools
metadata: {"openclaw":{"emoji":"🎯","homepage":"https://leadgen.tools","primaryEnv":"LEADGEN_API_KEY","requires":{"env":["LEADGEN_API_KEY"],"bins":["curl"]}}}
---

# LeadGen.tools — find customers and contact them, on autopilot

LeadGen.tools gives you the whole outbound pipeline behind one JSON API: real businesses from maps data,
their emails, the people who decide (AI-ranked for what the user sells, verified emails), email
verification, AI-written sequences, and campaigns that send from the user's own inboxes with human pacing,
follow-ups in the same thread that stop on reply, and every reply classified by AI.

You bring the judgment and the schedule; LeadGen.tools does the data and the sending.

## What you can do

| Goal | How |
|---|---|
| **Find companies** in any niche + city/region, with phone, address, rating, reviews, hours | `companies` |
| **Get their emails** (from their website, or verified by our data partners) | `companies` with `with_emails=true` |
| **Find the decision maker** (owner, CEO, marketing head…) with a verified email, picked by AI for the user's offer | `people` |
| **List who exhibits at a trade show** (CES 2027: by category, pavilion, country; startups with stage and funding) | `events` — free |
| **Turn a list of names into websites** (trade-show exhibitors like CES, award winners, rankings, a spreadsheet) so `people` can find who decides | `resolve` — free |
| **Research one company** (emails, phones, socials, what they do) | `crawl`, `people?lookup=false` |
| **Find companies spending on ads** for a keyword | `ads` |
| **Read Google reviews** for a sales angle | `places/reviews` |
| **Search the web** with operators for non-local niches | `search` |
| **Verify emails** (mailbox, domain, SPF/DMARC, accept-all, throwaway services; remembered) | `verify` — free |
| **Store prospects** in projects in the user's account | `projects`, `leads` — free |
| **Write a cold email sequence** (1 email + up to 5 follow-ups, merge fields, variations) | `campaigns/generate` |
| **Launch campaigns** from the user's connected Gmail/SMTP inboxes, rotated, business hours, daily limits | `campaigns`, `campaigns/launch` |
| **Follow up automatically** in the same thread until they reply | built into every campaign |
| **Know who's interested**: replies classified interested / meeting / question / not interested / out of office… with summary and text | `campaigns/recipients?category=hot` |
| **Pause, resume, cancel, edit** campaigns; track sent, replies, bounces | `campaigns/control`, `campaigns/steps`, `campaigns/status` |
| **LinkedIn after the email**: invite with a note → they accept → one message → their reply, in the user's signed-in browser; the API keeps each person's state and tells you the next action; a LinkedIn reply stops the emails | `campaigns/linkedin` — free |
| **Check before contacting anyone** (email, LinkedIn, WhatsApp, phone): ok / wait / blocked, with why (do-not-contact list, bounced, said no, replied, in a sequence, contacted by a teammate's agent in the last 30 days, a colleague at that company contacted) | `contact_check` — free |
| **Save prospects found anywhere** (LinkedIn, maps, a website, a directory) to the team's one list; duplicates across the team are reported with where they are | `prospects` — free |
| **Log what you did outside campaigns** (LinkedIn invitation/message, WhatsApp, an email from the user's own mailbox, a call, their answer, a "no") and read **one timeline per person**; a reply or a "no" stops their campaign emails for everyone | `activity` — free |
| **WhatsApp after the email**: decision makers' phones in international format, whether they're on WhatsApp, the message and a link that opens the chat with it typed | `campaigns/whatsapp` — free |

Ready-made automations (weekly prospecting, morning reply briefing, account-based lists, city-by-city
expansion, advertisers, review angles, CRM enrichment, pre-meeting briefs, agencies, second-chance
campaigns, performance tuning, inbound lead research): [references/playbooks.md](references/playbooks.md).

## Setup

1. **API key** — one click: the user opens https://leadgen.tools/v2/app/core.php?section=api&new=1 (signs in, or creates a free account at
   https://leadgen.tools first) and clicks **Create API key**. Keys start with `lgk_`, are shown once, and can be
   revoked there; an older license key also works. It spends the account's credits — treat it like a password:
   never print it, log it, put it in files or share it in chat. No key yet? Send the user that link and wait.
2. OpenClaw: set it once in `~/.openclaw/openclaw.json`:
   ```json5
   { skills: { entries: { "leadgen-tools": { enabled: true, apiKey: "THE_KEY" } } } }
   ```
   (or `env: { LEADGEN_API_KEY: "THE_KEY" }`, or export `LEADGEN_API_KEY` in the environment).
3. Base URL `https://leadgen.tools/v2/api/v1/` (override with `LEADGEN_BASE_URL`).
4. Check the connection with a free call: `GET accounts` (lists the user's sending inboxes).

## How to call the API

Use the bundled client — it URL-encodes parameters, sends JSON bodies and keeps the key out of the process
list:

```bash
{baseDir}/scripts/leadgen.sh GET companies query="dental clinics" location="Austin, TX" limit=20 with_emails=true
{baseDir}/scripts/leadgen.sh GET people domain=acme.com want=1 offer="Online booking software for clinics"
{baseDir}/scripts/leadgen.sh POST verify '{"emails":["info@acme.com","ana@acme.com"]}'
{baseDir}/scripts/leadgen.sh POST campaigns/launch '{"campaign_id": 8}'
```

Or any HTTP tool: `api_key` always goes in the **query string**; POST/PUT bodies are JSON
(`Content-Type: application/json`); `companies` and `people` also accept everything as GET parameters.
Use a timeout of at least 180 s.

Every response:

```json
{"status": "success", "credits_used": 4, "data": { ... }}
{"status": "error", "code": "insufficient_credits", "message": "..."}
```

Read `credits_used` on every call and keep a running total to report.

## Golden rules

1. **Ask before spending big.** Estimate first (see Credits). Over ~100 credits, or emails/people the user
   didn't ask for → state the estimate and wait for a yes. Respect any budget the user set.
2. **Launching is sending real email to real people.** Never launch a campaign, add prospects to a
   running flow, or send a reply without the user's explicit approval of the emails, the inboxes, the
   daily limit and the number of prospects — unless they gave you a standing rule with a cap.
   **Ask which channels** before creating a campaign: email, LinkedIn, WhatsApp or a mix (`channels`). Without
   email nothing is sent by the server: the user's own browser agent works the LinkedIn / WhatsApp lists.
3. **Quality over volume.** One contact per company by default (`want=1`). Verify emails with a `null`
   grade before sending. Drop duplicates by domain. 20–30 emails per inbox per day on new domains.
4. **Relevant B2B only.** Contact businesses about something that fits them. Campaigns add an opt-out line
   and honor unsubscribes automatically; if the user sends with another tool, remind them to do the same.
5. **Never invent data.** Report only companies, people, emails and numbers the API returned. No fake
   personalization, no made-up case studies in emails.
6. **Go slow on slow endpoints.** One call at a time for `companies` with emails (30–120 s), `people`
   (up to ~60 s), `crawl` (up to 2 min), `verify` (a few seconds per new email). Max 5 concurrent calls otherwise.
7. **Page with tokens.** Pass `next_page_token` back as `page_token` unchanged; stop at `null` or when you
   have enough. Repeating a `companies`/`people` call within 30 days doesn't charge again, so retrying
   after a timeout is safe.
8. **Don't name the data sources.** Say "LeadGen.tools" or "its data partners".
9. **You are one of several agents on the account.** Before writing to, inviting or messaging anyone:
   `POST contact_check` and contact only `verdict: "ok"` (`wait` = a teammate or a campaign is on it, `blocked` =
   never). Save every prospect you find with `POST prospects` (pass `agent`, e.g. "Ana's Claude"). Right after
   anything you do outside a LeadGen.tools campaign, `POST activity`. See *Team memory* below.

## Team memory (several people, several agents, one account)

Every teammate's agent uses a key of the same account, so they share one prospect list and one timeline.

```bash
{baseDir}/scripts/leadgen.sh POST contact_check '{"items":[{"email":"ana@clinic.com"},{"linkedin":"https://www.linkedin.com/in/ana-lopez"}]}'
{baseDir}/scripts/leadgen.sh POST prospects '{"agent":"Ana'"'"'s Claude","project":"Dentists Austin","prospects":[{"name":"Ana Lopez","title":"Owner","company":"Bright Dental","website":"brightdental.com","email":"ana@brightdental.com","linkedin":"https://www.linkedin.com/in/ana-lopez","source":"LinkedIn search"}]}'
{baseDir}/scripts/leadgen.sh POST activity '{"type":"linkedin_invite","email":"ana@brightdental.com","text":"the note you sent","agent":"Ana'"'"'s Claude"}'
{baseDir}/scripts/leadgen.sh GET activity email=ana@brightdental.com
```

- `contact_check` → per person `verdict` (`ok` | `wait` | `blocked`), `can_contact`, `reasons[]` (`suppressed`,
  `bounced`, `said_no`, `replied`, `in_sequence`, `recently_contacted`, `linkedin_invited`…, `whatsapp_sent`,
  `company_contacted`) with dates and who, `last_touch`, and `known` (the prospect's `lead_id` and project). Max 200 per call.
- `prospects` POST → per prospect `added` | `duplicate` (with where it already is) | `invalid`, plus its check.
  An email or a LinkedIn URL is required. Default project "Agent prospects". `GET prospects?q=` searches the list.
- `activity` POST types: `email_sent`, `linkedin_invite`, `linkedin_accepted`, `linkedin_message`,
  `whatsapp_sent`, `call`, `meeting`, `reply`, `note`, `not_interested`, `opt_out` (also `{"events":[…]}`, max 100).
  `reply` stops that person's running campaign sequences; `not_interested` / `opt_out` also put them on the
  do-not-contact list. `GET activity?email=|linkedin=|lead_id=` → the merged timeline (agents + campaign emails +
  replies) and the verdict for now.
- Campaigns ask the same memory: before a first email, anyone the organization already contacted (another campaign, an agent's touch, a reply or a "no" anywhere) is skipped, so launching a list never writes to the same person twice.
- Email at volume through a campaign, not from a personal mailbox: campaigns rotate the team's mailboxes, keep
  daily limits, check every address before the first email and stop follow-ups on any reply.

## Send with LeadGen.tools or export?

Ask how the user sends email today if you don't know.

- **Send here** when they have no cold-email tool or want one place for everything: rotation across
  several Gmail/SMTP inboxes, business-hours sending with human pacing, per-inbox daily limits, a bounce
  guard that pauses the campaign, follow-ups that stop on reply, AI reply classification, per-prospect
  first lines (`{icebreaker}`). Needs at least one inbox connected in the web app (LeadGen.tools → My
  email — inboxes can't be connected through the API). Costs 1 credit per prospect contacted,
  follow-ups included.
- **Export** when they already use Instantly, Smartlead, lemlist, Apollo, HubSpot, Outreach, their own
  SMTP/ESP or a CRM, only need data, or need Outlook/Microsoft 365. Return CSV/JSON with
  `company, website, domain, first_name, last_name, title, email, email_grade, phone, address, rating,
  reviews` (verified emails only), or push it with the user's other tools. Saving them in a project too
  (`leads`, free) avoids buying or contacting them twice.

## The core pipeline

1. **Brief** — who (niche + area), how many, what the user sells and the proof, emails only or decision
   makers, send here or export, budget.
2. **Find** — `companies?with_emails=true`, page until enough.
3. **Decision makers** (optional) — `people?domain=…&offer=…` one company at a time; keep the company
   email when nobody is found.
4. **Clean** — `verify` for `null`-grade emails (20 per call); drop invalid, disposable, duplicates.
5. **Store** — `projects` (find or create) → `leads` (≤500 per call). Put useful facts (title, specialty,
   rating) in `description`: the server writes each prospect's personal first line from it.
6. **Write** — `campaigns/generate` with a concrete brief (offer, audience, proof, call to action, tone,
   language, number of follow-ups). Show the emails; apply the user's edits. Keep `<p>{icebreaker}</p>`
   after the greeting of the first email; greet generic mailboxes (info@) without `{firstname}`.
7. **Launch** — `accounts` → `campaigns` (draft) → user approves → `campaigns/launch`.
8. **Watch** — `campaigns/status` and `campaigns/recipients?category=hot`; bring hot replies to the user
   with a suggested answer.

Exact calls and bodies: [references/workflows.md](references/workflows.md). Every parameter and field:
[references/api.md](references/api.md).

## Writing emails that get answers

- 50–120 words, one idea, one clear ask (a 15-minute call, "worth a look?"), no attachments or images.
- Personal first line (`{icebreaker}`), then the problem they likely have, the result you bring with proof,
  the ask. Follow-ups add a new angle each (a case, a question, a resource), 2–4 days apart.
- Merge fields: `{firstname}`, `{lastname}`, `{company}`, `{website}`, `{email}`, `{icebreaker}`;
  fallback for a missing name: `{firstname|team}`. Variations: `{Hi|Hello|Hey}` picks one per email.
- The user's language and the prospect's language: write each campaign in the language the prospects use.
- Subjects: short, lowercase-friendly, specific ("quick idea for {company}"). Follow-ups reply in the same
  thread automatically.

## Credits

| Action | Credits |
|---|---|
| `companies` | 2 per page of ~20 companies + 1 per email found on a website + 2 per verified email from data partners |
| `people` | 2 per person with a verified email · 1 per person without (`lookup=false`) · 0 if nobody |
| `crawl` | 1 per valid email found (min 1 if any data) · 0 if cached |
| `search` | 10 if more than 7 results, else 1 per email found · 0 if cached |
| `ads` | 10 if more than 7 fresh ads, else 1 per ad with an email |
| `places/search` · `places/reviews` | 2 per page · 1 per lookup (0 if cached) |
| `campaigns/generate` | 1 per email written (min 2, max 10) |
| Campaign sending | 1 per prospect contacted, all follow-ups included |
| `verify`, `projects`, `leads`, `accounts`, `campaigns`, `steps`, `launch`, `control`, `status`, `recipients` | 0 |

`companies` and `people` charge each delivered item once per 30 days. If the balance runs out mid-call you
get what the balance covers plus a `warning` — never a charge beyond the balance.

Quick estimates: 50 companies with emails ≈ 6 + 35–70 credits · their 50 decision makers ≈ +100 ·
contacting 50 prospects = 50 · a 3-email sequence = 3.

## Errors

| HTTP | code | Do this |
|---|---|---|
| 401 | `missing_api_key`, `invalid_api_key` | Ask the user for a valid key: https://leadgen.tools/v2/app/core.php?section=api&new=1 → Create API key. Stop. |
| 402 | `insufficient_credits` | Tell the user the balance (`message`); they can top up in the app. Don't retry. |
| 400 | `missing_param`, `invalid_param`, `invalid_json`, `invalid_body` | Fix the request, retry once. |
| 400 | `invalid_state`, `launch_error`, `campaign_error` | Read `message` (wrong status, no steps, no inbox, no valid recipients) and fix. |
| 404 | `not_found` | Wrong id or not this account's; list again. |
| 409 | `duplicate_project` | Reuse it (`projects?search=`). |
| 405 | `method_not_allowed` | Use the documented method. |
| 502 | `provider_error`, `api_error`, `search_error`, `crawl_error`, `ai_error` | Temporary, nothing charged. Retry once after ~10 s, then report. |
| 503 | `auth_error`, `not_available` | Service temporarily unavailable; try later. |
| 500 | `db_error`, `config_error` | Report to the user; don't loop. |

A success may carry `warning` (items withheld for lack of credits) or `message` (nothing found, 0 credits):
always pass them on.

## Reporting back

After each job, tell the user in a few lines: what you found (counts), a small table (company, contact,
email + grade, city), what it cost (`credits_used` total), what's waiting for their approval, and the next
step you suggest. For campaigns: sent, replies by category, bounces, what's pending.

## Limits (be upfront about them)

- Inboxes are connected in the web app, not through the API; Outlook/Microsoft 365 isn't supported for
  sending yet (export instead).
- The API reads replies' category, summary and first ~600 characters; answering happens from the user's
  inbox (or your own mail tool, only if the user asks).
- A launched campaign doesn't accept new leads: each new batch is a new campaign (copy the approved steps).
- Brands, team members, autopilot and mailbox-to-brand assignment are managed in the web app.
- LinkedIn daily routine: [references/workflows.md](references/workflows.md) §8 (check accepted → replies → messages → invitations, within `limits`).
- LinkedIn and WhatsApp: the API gives you the people, the ready message and the links; you act only in the
  user's own signed-in browser, only when they ask, a few per day, spaced out, and you stop on any warning,
  limit, verification or CAPTCHA. Never messages/InMails on LinkedIn, never attachments or calls on WhatsApp.
  Mark each person afterwards (`POST`) so nobody gets it twice. No phone dialing, no SMS.
