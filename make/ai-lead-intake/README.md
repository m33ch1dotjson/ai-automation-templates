# AI lead intake, qualification and follow-up for service businesses (Make + Claude)

**Short description (max 240 characters, for the scenario description)**

Qualify every website lead with Claude, answer within a minute by e-mail or WhatsApp, ask only for the details that are missing, log it to Google Sheets, alert the owner in Slack and send up to 2 polite reminders.

**Template description (max 1500 characters, for the Make template page)**

Leads that wait for hours go to a competitor. This set of three Make scenarios gives every website lead a fast, personal and safe first reply, and makes sure nobody falls through the cracks.

1. Intake: a webhook receives the form, filters spam and test submissions, deduplicates repeat requests with a data store, and lets Claude (Anthropic) classify service, urgency and lead quality, detect missing information and draft a reply in the lead's own language. Missing details are turned into short questions. A safety check holds back any draft that mentions prices or appointments; risky or urgent leads go to you instead of being answered automatically. The reply is sent by Gmail or WhatsApp (Cloud API template), the lead is logged in Google Sheets and stored for follow-up, and you get a Slack summary.
2. Follow-up: every hour, leads that did not answer get a gentle AI-written reminder (max 2, configurable), then the lead is closed. You get one digest per run.
3. Responded: call one webhook when a lead answers (from your inbox, CRM or WhatsApp) and reminders stop.

Includes error handlers (retry with incomplete executions, skip with owner alert), no prices or bookings in AI replies, and prompt-injection-safe JSON handling.

Made by Pixelize, AI automation for local businesses: https://pixelize.nl/ai-automatisering

---

## How it works

```
Form ──► [1] Webhook ─► Configuration ─► Normalize lead ─► Data store: get record (dedupe)
                                                                │
                         ┌──────────────── Router ──────────────┼───────────────────────────┐
                         ▼                                      ▼                           ▼
                  Spam / test lead                    Repeat within 72 h               New lead
                  respond "ignored"                   update record (stop             respond "received"
                                                      reminders) + Slack              Transform to JSON
                                                                                      Claude (HTTP, forced tool)
                                                                                        └─ on error: Slack + Retry
                                                                                      Iterator: required fields
                                                                                      Text aggregator: questions
                                                                                      Compose reply + guard
                                                                                            │
                                              ┌──────────────────── Router ─────────────────┼──────────────┐
                                              ▼                                             ▼              ▼
                                      Gmail (auto-send ok)                    WhatsApp template      Get variable
                                        └─ on error: Slack + Skip              └─ on error: Slack    Sheets: add row (Retry on error)
                                      set deliveryStatus                       set deliveryStatus    Data store: add record
                                                                                                     Slack: owner summary

[2] Every hour: Configuration ─► Data store: search (awaiting_reply, due, < max) ─► Claude reminder ─► guard
        ─► Router: Gmail | WhatsApp template | update record + Activity log + Text aggregator ─► 1 Slack digest
[3] Webhook "lead responded" ─► Data store: get ─► Router: known → status responded + Slack | unknown → 404
```

### Scenario 1: lead intake (`blueprints/1-lead-intake.blueprint.json`)

1. **Webhooks > Custom webhook** receives the form fields (see `samples/webhook-sample-payload.json`).
2. **Configuration** (Tools > Set multiple variables) holds every setting in one place.
3. **Normalize lead** lower-cases the e-mail, turns the phone number into international format (`06…` → `316…`), builds a `contactKey` (SHA-1 of e-mail or phone, so no raw address is used as a key) and decides `isSpam`: hidden honeypot field filled, more than 2 links, typical SEO/crypto pitches, or the test marker (`[test]`) in the message.
4. **Data store > Get a record** looks the contact up. The router then picks one of three routes:
   - **Spam or test lead**: answer the webhook with `ignored`. No AI call, no cost.
   - **Repeat submission** (same contact within `dedupeWindowHours`): no second automatic reply. The record is set to `responded` (an active lead does not need reminders) and you get a Slack message.
   - **New lead**: answer the webhook right away (`received`), then continue.
5. **JSON > Transform to JSON** escapes the business context and the lead's message into one JSON string, so quotes, line breaks or "ignore previous instructions" in the form cannot break the API request.
6. **HTTP > Make a request** calls the Anthropic Messages API with a **forced tool call** (`tool_choice`), so Claude always returns structured fields: `service`, `urgency` (emergency/high/normal/low), `lead_quality` (hot/warm/cold/spam), `language`, `summary`, `missing_fields[]`, `reply_subject`, `reply_body`, `needs_human`, `needs_human_reason`. The prompt forbids prices, estimates, discounts and appointment dates, and treats the lead text as data only. Only "E-mail given: yes/no" is sent, not the address itself.
   *Error handler*: Slack alert + **Break** (retry 3× every 15 minutes, stored as an incomplete execution).
7. **Iterator** over your `requiredFields` list + **Text aggregator** turn Claude's `missing_fields` into a list of questions, always in your order, and skip fields that were provided.
8. **Compose reply** adds the questions and your signature, chooses the channel (WhatsApp only if enabled, a phone number exists and the lead preferred it; otherwise e-mail) and runs a **guard**: if the draft still mentions a price, cost, discount or appointment, it is not sent.
9. **Router** (routes run in order):
   - **Gmail > Send an email**, only when auto-send is on, `needs_human` is false and the guard is clean. *Error handler*: Slack alert + **Ignore**, so logging still happens.
   - **WhatsApp Cloud API** (HTTP): sends your approved template (first name + detected service). WhatsApp does not allow free text to someone who has not messaged you in the last 24 hours, so the AI draft goes to you, ready to use once the lead answers. *Error handler*: Slack alert + Ignore.
   - **Always**: reads the delivery result (Tools > Get variable), adds a row to **Google Sheets** (*error handler*: Break/retry), stores the lead in the **data store** with status `awaiting_reply`, `needs_owner` or `send_failed`, and posts an owner summary in **Slack** (emergency flag, quality, urgency, missing info, the reply text and why it was held back if so).

### Scenario 2: follow-up reminders (`blueprints/2-follow-up-reminders.blueprint.json`)

Runs on a schedule (e.g. every hour). **Data store > Search records** finds leads with status `awaiting_reply`, `nextFollowUpAt` in the past and fewer than `maxFollowUps` reminders. For each lead Claude writes a 2-3 sentence reminder in the lead's language (no prices, no dates, the last one says no more messages will follow). The same guard applies. It is sent by Gmail or a WhatsApp reminder template, the record is updated (`followUpsSent + 1`, next reminder after `followUpAfterHours`, `closed_no_reply` after the last one), an **Activity** row is logged and a **Text aggregator** sends you one Slack digest per run.

Why not the Sleep module? Make's Sleep waits at most 300 seconds, so "remind after 24 hours" needs state (data store) plus a scheduled scenario. That also survives restarts and lets you change the rules later.

### Scenario 3: lead responded (`blueprints/3-lead-responded.blueprint.json`)

POST `{"email": "..."}` or `{"phone": "..."}` (plus optional `"channel"`) to its webhook when a lead answers, for example from a Gmail filter scenario, your CRM or a WhatsApp webhook. The record is set to `responded`, reminders stop and you get a Slack message. Unknown contacts get a 404.

## Requirements

- A Make account. The scenarios use about 15-20 operations per lead plus a few per reminder.
- An Anthropic API key (console.anthropic.com). One call per lead and per reminder.
- Gmail (or swap in your own e-mail module), Google Sheets and Slack connections.
- One Make **data store** (all three scenarios share it).
- Optional: WhatsApp Business Cloud API (Meta) with a phone number ID, an access token and two approved message templates.

## Setup

1. **Data store**: create a data structure from `samples/data-store-record-sample.json` (Data structures > Add > Generator) and a data store "AI lead intake" (1 MB is plenty) that uses it. In every Data store module, select this store.
2. **Import** the three blueprints (Scenarios > Create > ⋯ > Import Blueprint).
3. **Webhooks**: in scenario 1 and 3, add a webhook in the first module. Send one test submission from your form (or the sample payload) with "Redetermine data structure", so the fields can be mapped.
4. **Anthropic key**: in the two Claude HTTP modules the `x-api-key` header is empty on purpose. Best: switch the module to an HTTP **API key connection** (Make stores the key and only sends it to the allowed origin `https://api.anthropic.com`), or replace the module by the Anthropic Claude app. Do not paste keys into the header field of a template you share.
5. **Connections**: select your Gmail, Google Sheets and Slack connections. Pick the spreadsheet with tabs `Leads` (headers: Date, Name, E-mail, Phone, Service, Urgency, Quality, Summary, Missing info, Channel, Delivery, Reply, Needs owner because, Source, Contact key) and `Activity` (Date, Name, Event, Status, Channel, Message, Contact key).
6. **Configuration** module in each scenario (keep the values the same):
   - `businessName`, `businessDescription`, `servicesOffered`, `serviceArea`, `replyTone`, `defaultLanguage`, `signature`
   - `aiModel` (default `claude-sonnet-5-5`)
   - `requiredFields` (default `name,contact,service,location,timing,description`; order = order of the questions)
   - `missingInfoIntro`, `autoSendReplies` (`true`/`false`; `false` = you approve everything from Slack)
   - `whatsappEnabled`, `whatsappPhoneNumberId`, `whatsappTemplateName`, `whatsappReminderTemplateName`, `whatsappTemplateLanguage`, `defaultCountryCode`
   - `dedupeWindowHours` (72), `followUpAfterHours` (24), `maxFollowUps` (2), `ownerSlackChannelId`, `testMarker`
7. **WhatsApp** (optional): add a Bearer-token connection (or the token in the Authorization header in your own copy) and create two templates in Meta Business Manager: `lead_received` with body variables {{1}} first name and {{2}} service, and `lead_reminder` with {{1}} first name.
8. **Scenario settings**: allow storing incomplete executions (already on in the blueprint) so retries work. Schedule scenario 2 every 60 minutes. Turn on scenario 1 and 3 ("Immediately").
9. Test with a message containing `[test]` (should be ignored), then a real one.

## Customization

- **Rules and tone**: edit the `system` text in the Claude HTTP module body. Keep the "no prices / no appointments" rules if you keep auto-send on.
- **Guard words**: extend the regular expression in `guardHit` (Compose reply) with words from your own trade.
- **Spam rules**: edit the regex in `isSpam` (Normalize lead).
- **CRM**: replace the Google Sheets module by Airtable, HubSpot or Pipedrive. All values are in the same mapping.
- **Telegram instead of Slack**: swap the Slack modules for Telegram Bot > Send a text message.
- **Twilio WhatsApp/SMS**: replace the WhatsApp HTTP module by Twilio > Create a message.
- **Approval first**: set `autoSendReplies` to `false`; you then get every draft in Slack and reply yourself.

## Notes and limitations

- Lead data (name, message, service) is sent to Anthropic and stored in Make and Google Sheets. Mention this in your privacy statement.
- The webhooks are public URLs. Add a secret query parameter and a filter, or use Make's webhook IP restrictions, if spam becomes a problem.
- Module versions change over time. If a module shows as "outdated" after import, open it and upgrade it; the mappings stay the same.
- Every AI reply is checked twice: by the prompt rules and by the guard. Even so, start with `autoSendReplies = false` for a week and read the drafts.

## Author

Made by **Pixelize** – AI automation for local businesses in the Netherlands.
https://pixelize.nl/ai-automatisering

---

### Technical notes (not for the listing)

- Blueprint format and module names: Make's official examples in `github.com/integromat/make-skills` (`skills/make-scenario-building/examples` + `references/*.md`: `gateway:CustomWebHook`, `gateway:WebhookRespond`, `builtin:BasicRouter`, `builtin:BasicFeeder`, `util:TextAggregator`, `util:SetVariable2`/`GetVariable2`, `builtin:Break`/`Ignore`, `slack:CreateMessage` v4, `google-sheets:addRow` v2), and a real exported blueprint (`github.com/EricTechPro/Ai-Agent-templates`, `Make-Daily-Job-Collector.json`: top-level `name/flow/metadata`, `routes[].flow`, `onerror[]`, `http:ActionSendData` v3, `util:FunctionSleep` max 300 s). Gmail `google-email:ActionSendEmail` v2 with `to/cc/bcc/subject/html/attachments`: community blueprint (community.make.com/t/weekly-daily-ai-generated-motivational-emails/75016).
- Not verified against a live Make account: `datastore:*` (module names, `insert`/`overwrite` params, search output `key`/`data`), `json:TransformToJSON`, `util:SetVariables` and Slack's `channelWType`. Check these on the first import; if one shows as unknown, replace it with the same module from the app list and keep the mappings.
- Tests: `python3 generate.py && python3 test/run_tests.py` (static checks + offline simulation with a mocked Claude API, 40+ cases).
