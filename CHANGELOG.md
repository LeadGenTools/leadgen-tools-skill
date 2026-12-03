# Changelog

All notable changes to the LeadGen.tools skill. Versions follow [semver](https://semver.org).

## 1.6.2 · 2026-12-03

- Free plan: one launched campaign of up to 30 prospects. `campaigns/launch` on a second campaign answers
  `403 plan_required` (the `message` carries the trial / plans link); the campaign stays a draft, ready to launch.
- When a paid plan ends, its running campaigns pause that day and resume by themselves when a plan is active again.

## 1.6.1 · 2026-11-20

- Prospects LeadGen.tools found keep their phone and personal LinkedIn / WhatsApp links hidden, like their email, until
  the prospect is paid (contacted by a campaign or exported): `leads`, `prospects` search and `activity` return them
  masked with `contact_hidden: true`. What you saved yourself (`prospects`, `leads` POST) is always visible.
- `campaigns/control` action `channels`: leaving email out on a campaign that already started shows everyone on LinkedIn
  / WhatsApp at once, so the people not paid yet cost 1 credit each. The first call answers `409 confirm_required` with
  the amount and changes nothing; repeat it with `"confirm": true` once the user accepted (`402` when the balance is
  short). The answer has `prospects_charged`.
- Starting a campaign without email charges exactly the people it newly paid for: a repeated or parallel start costs
  nothing more. Its LinkedIn / WhatsApp lists return `unpaid`: people added since, waiting for the next start.
- `campaigns/launch` `quote: true` now answers for every campaign and never starts anything (before, it was only read
  for campaigns without email: on an email campaign it launched). For an email campaign it returns
  `prospects_with_email`, `emails_in_sequence`, `credits` (at most 1 per prospect) and `balance`.
- With 0 credits only the endpoints that cost credits answer `402`; the free ones keep working (pause, contact check,
  activity, LinkedIn / WhatsApp steps).
- `PUT campaigns/steps` changes the emails in place: what was already sent keeps its history. An email that was already
  sent to people can be edited but not removed.
- `campaigns/control` action `channels`: switching email back on for a campaign that already started needs a key that
  is allowed to send.
- `activity`: a reply, "not interested" or opt-out logged with only a LinkedIn URL now also stops the person's emails;
  `contact_check` by LinkedIn URL also reads what happened by email. `GET activity?lead_id=` keeps an unpaid address
  hidden.

## 1.6.0 · 2026-11-20

- `prospects` POST `merge_company: true`: a person found at a company already saved as a company-level row takes that
  row over (status `updated`) instead of adding a second one.
- Campaigns have **channels**: `email`, `linkedin`, `whatsapp`, in any combination (`campaigns` POST `channels`,
  `campaigns/control` action `channels`). A campaign without email sends nothing: its LinkedIn and WhatsApp lists
  show everyone from the start, people without an email address take part, and `campaigns/launch` quotes its cost
  with `quote: true`.
- New `events`: who is exhibiting at a trade show, from the show's own public directory. First event: CES 2027
  (3,700 exhibitors; filter by category, pavilion such as Eureka Park, and country; startups come with stage, funding
  and whether they seek funding). `with_websites=true` finds each company's site. Workflow 9 starts from it.
- `verify` answers with four verdicts instead of two: `valid`, `invalid` (certainly bad), `accept_all` (the domain takes
  any address) and `unknown` (the mail server wouldn't say). Before, everything not confirmed was called invalid and
  good addresses were thrown away. New fields: `score`, `cached`, `unconfirmed`, `details.accept_all`,
  `details.mail_provider`, `details.role_address`, `details.free_mailbox`.
- Answers are remembered: an address or a domain already known comes back at once.
- Throwaway-address services are now detected (about 10,000 domains).

## 1.5.0 · 2026-11-19

- `companies` with `with_emails` finds more: websites that hide their email (protected or encoded addresses), online
  stores, contact / about / press / legal pages.
- New in each company: `email_roles` (general, sales, press, support, hr, admin, person — pick who to write to) and
  `site` (phones, contact page and form, address, language, platform, the marketing tools the site loads, people).
- API keys have limits set by the account owner: credits per day, whether the key may launch campaigns, allowed IPs.
  New errors `daily_credit_limit`, `rate_limited`, `key_cannot_send`, `ip_not_allowed`.

## 1.4.0 · 2026-11-11

- `resolve`: company names → their own website, domain and LinkedIn page (free, 50 per call), for lists that come
  with names only: trade-show exhibitors, awards, rankings, spreadsheets.
- Workflow 9: a list of names (e.g. CES exhibitors) → websites → the right person at each → campaign.
- MCP server 0.2.0: campaigns end to end (generate emails, create, edit steps, add leads, launch with the user's
  confirmation, pause / resume / cancel, recipients) and `leadgen_resolve_websites`.

## 1.3.0 · 2026-10-15

- Team memory for several agents on one account: `contact_check` (ok / wait / blocked before contacting anyone),
  `prospects` (one shared list, duplicates across the team), `activity` (log LinkedIn / WhatsApp / calls / external
  emails / replies / "no", one timeline per person; a reply or a "no" stops campaign emails for everyone).
- Golden rule 9: check before contacting, save what you find, log what you do.
- An MCP server for the same API: `npx -y leadgen-tools-mcp` with `LEADGEN_API_KEY`.

## 1.2.2 · 2026-10-02

- README links the public page that shows how the skill works (leadgen.tools/v2/try/agents); install instructions
  point to GitHub only until the skill is on ClawHub.

## 1.2.1 — 2026-09-30

- New README: banner, animated pipeline, examples, one-click API key, LinkedIn & WhatsApp, pricing table.
- Setup: the API key is created in one click at LeadGen.tools → API & Agents (`…core.php?section=api&new=1`);
  keys start with `lgk_`, are shown once and can be revoked. Public repo: github.com/LeadGenTools/leadgen-tools-skill.

## 1.2.0 — 2026-09-30

- LinkedIn journey: `campaigns/linkedin` without campaign_id lists the campaigns with LinkedIn work; each person has
  a `next` action (invite / check / message / wait / done), a `message` to send once they accept, new states
  `accepted`, `messaged`, `replied` (with the reply `text`, classified by AI and stopping the emails) and
  `not_found`, and the daily `limits`. Workflow 8 is now a daily routine.

## 1.1.0 — 2026-09-30

- LinkedIn and WhatsApp after the email: `campaigns/linkedin` (profiles + ready connection notes) and
  `campaigns/whatsapp` (international phones, whether they're on WhatsApp, the message and a link that opens
  the chat with it typed), with their safety rules; new workflow 8. The old "no LinkedIn automation" limit
  is replaced by how to do it safely in the user's own browser.

## 1.0.0 — 2026-09-27

First public release.

- `SKILL.md`: capabilities map, setup for OpenClaw and other agents, golden rules (spend, approval before
  sending, quality, compliance), send-here vs export, the core pipeline, email writing guide, credits,
  errors, reporting format and limits.
- `references/api.md`: every API v1 endpoint — companies, people, crawl, search, ads, places, reviews,
  verify, projects, leads, accounts, campaigns, generate, steps, launch, control, status, recipients
  (with reply category, summary and text).
- `references/workflows.md`: step-by-step recipes.
- `references/playbooks.md`: 12 business automations (weekly prospecting, morning reply briefing,
  account-based outreach, city-by-city expansion, advertisers, review angle, CRM enrichment,
  pre-meeting brief, agencies, second-chance campaigns, performance tuning, inbound lead research).
- `scripts/leadgen.sh`: curl client that keeps the key out of the process list.
