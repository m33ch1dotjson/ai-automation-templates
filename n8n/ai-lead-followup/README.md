# AI follow-up for new service requests (form → Claude → e-mail, owner alert, Google Sheets)

**Short description (for the n8n.io submission form)**

Answer every website request within a minute. Claude sorts each new lead by service and urgency, spots spam and missing details, and drafts a short, friendly reply that only asks for what is missing. No prices, no promises, no appointments: the owner stays in control and gets a clear summary of every lead.

Built for trades and local service businesses (roofers, plumbers, installers, gardeners, cleaners) that get requests through a website form and lose jobs by answering too late.

## Who is this for?

- Small businesses that receive quote or call-back requests via a contact form.
- Agencies that build lead follow-up for local clients.
- Anyone who wants an AI first reply but does not want the AI to quote prices or plan appointments.

## How it works

1. **Webhook** receives the form submission (`naam`/`name`, `email`, `telefoon`/`phone`, `dienst`/`service`, `bericht`/`message`, JSON or form-encoded). An optional honeypot field `website` catches simple bots.
2. **Configuration** (Edit Fields node) holds every value you need to change in one place.
3. **Validate and normalize lead** checks the e-mail address, trims the fields and converts Dutch phone numbers to `+31` format. Invalid input gets a `400` with the reasons; valid input gets an instant `200` "thank you", so your form never waits for the AI.
4. **Classify lead and draft reply (Claude)** calls the Anthropic Messages API with a forced tool call, so the result is always structured JSON: service, urgency (`urgent` / `normal` / `low`), complete or not, missing info, spam, a summary for the owner and a draft reply.
5. **Parse AI result** adds guardrails: if the API fails, the draft is empty or too long, or it mentions a price or amount, the lead is **not** answered automatically and goes to the owner for manual review instead.
6. **Is it spam?** Spam stops here.
7. **Safe to auto-reply?** Safe drafts are sent to the lead by e-mail (reply-to: the owner). Doubtful ones are not sent.
8. **Notify business owner** sends a summary with urgency, service, missing info, contact details, the original message, the reply status and the draft.
9. **Log lead in Google Sheets** appends one row per lead (optional).

## Requirements

- n8n (cloud or self-hosted; tested on n8n 3.4.2).
- An Anthropic API key (console.anthropic.com). Each lead is one API call.
- An SMTP account to send e-mail (any provider: your own mail host, Brevo, Mailgun, Google Workspace SMTP relay, ...).
- Optional: a Google account for the Sheets log.
- A website form that can POST to a URL (most form builders support webhooks; a custom form can use `fetch`).

## Setup

1. Import the workflow.
2. Open **Classify lead and draft reply (Claude)** and create an **Anthropic** credential with your API key. Do not paste the key into the node.
3. Open **Send reply to lead** and **Notify business owner** and select an **SMTP** credential.
4. Open **Configuration** and fill in:
   - `businessName` – shown in the reply and the From name
   - `ownerEmail` – receives the summaries and the customers' replies
   - `senderEmail` – an address your SMTP account may send from
   - `services` – comma-separated list the AI picks from, e.g. `Roof repair, Gutter cleaning, Solar panels, Other`
   - `replyLanguage` – e.g. `Dutch`, `English`, `German`
   - `aiModel` – default `claude-sonnet-5-5`
   - `autoReplyEnabled` – set to `false` to review every draft yourself first
   - `signature` – added under every reply
5. Optional: create a Google Sheet with a tab `Leads` and these headers in row 1: `Received, Name, Email, Phone, Service, Urgency, Complete, Missing info, Summary, Message, AI reply`. Paste the sheet URL in **Log lead in Google Sheets** and add a Google Sheets credential. Not needed? Delete the node.
6. Activate the workflow and send your form to the **Production URL** of the webhook (`.../webhook/lead-followup`).

Test it with:

```bash
curl -X POST https://YOUR-N8N/webhook-test/lead-followup \
  -H 'content-type: application/json' \
  -d '{"naam":"Jan de Vries","email":"jan@example.com","telefoon":"0612345678","dienst":"Roof repair","bericht":"My roof has been leaking near the chimney since yesterday."}'
```

## Customization

- **Tone and rules:** edit `SYSTEM_PROMPT` in the **Build AI request** node (for example your region, opening hours wording or extra services).
- **WhatsApp or SMS:** replace or add next to **Send reply to lead** a Twilio, MessageBird or WhatsApp Business Cloud node and use `{{$json.lead.phone}}` (already in `+31` format) and `{{$json.replyBody}}`. Note that WhatsApp requires an approved template for the first message.
- **Owner alert in Telegram or Slack:** swap **Notify business owner** for a Telegram or Slack node and send `{{$json.ownerText}}`.
- **CRM instead of Sheets:** replace the Sheets node with HubSpot, Pipedrive, Airtable or Notion.
- **Stricter guardrails:** extend the checks in **Parse AI result** (for example block words like "guarantee" or "tomorrow").

## Notes and limitations

- The reply always says it is an automatic first reply. The AI never mentions prices, dates or availability and never books appointments; the owner follows up personally.
- The customer's message is passed to Claude as data inside `<lead>` tags with an instruction not to follow instructions in it. Guardrails in **Parse AI result** are a second line of defence.
- The webhook is public. Add your own protection if needed (Header Auth on the webhook, a captcha on the form, or rate limiting at your proxy).
- Personal data is sent to Anthropic and, if enabled, stored in Google Sheets. Mention this in your privacy statement.

## Author

Made by **Pixelize** – AI automation and lead follow-up for local businesses in the Netherlands.
https://pixelize.nl/ai-automatisering

---

*Guidelines followed: n8n "Template submission guidelines" (https://docs.n8n.io/contribute/create-templates/submission-guidelines), "Sticky note guidelines" (https://docs.n8n.io/contribute/create-templates/sticky-note-guidelines) and "Create workflow templates" (https://docs.n8n.io/contribute/create-templates), read 2 December 2026.*
