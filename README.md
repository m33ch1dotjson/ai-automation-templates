# AI automation templates for service businesses

Free, ready-to-import automation workflows that use **Claude (Anthropic)** to handle the repetitive office work of small service businesses: following up on new leads and replying to Google reviews. Built and tested by [Pixelize](https://pixelize.nl/ai-automatisering), a Dutch studio for websites, ads and AI automation.

| Template | Platform | What it does |
|---|---|---|
| [AI lead follow-up](n8n/ai-lead-followup/) | n8n | Website form → Claude classifies the request (service, urgency, missing info, spam) → safe first reply to the customer, summary to the owner, optional Google Sheets log |
| [Google review replies](n8n/google-review-reply/) | n8n | Hourly: new unanswered Google reviews → Claude drafts a personal reply → safety checks → auto-post (opt-in) or approval by email → post and log |

| [AI lead intake + follow-up](make/ai-lead-intake/) | Make | 3 scenarios: intake (spam/dedupe, Claude triage + safe draft, email/WhatsApp, Sheets, Slack, error handling), reminders for leads that don't reply (max 2), stop when a lead responds |
| [Google review approval](zapier/google-review-approval/) | Zapier | Build recipe: new review → Claude reply draft → approval in Slack (human in the loop) → post reply → log |

More templates are added over time.

## How to use
1. Download the `.json` of the template you want.
2. In n8n: **Workflows → Import from file**. In Make: **Create scenario → ⋯ → Import blueprint**. Zapier: follow the build recipe.
3. Follow the **Setup** section in the template's README (credentials, configuration node).
4. Test with a few real inputs before switching anything to automatic.

## Principles
- The AI never quotes prices and never books appointments on its own.
- Anything uncertain goes to a human first.
- No credentials or personal data are stored in the workflow files.

## License
MIT, see [LICENSE](LICENSE). Use, adapt and share freely.

---
Built by **[Pixelize](https://pixelize.nl/ai-automatisering)**. Want this set up for your business? See [pixelize.nl/ai-automatisering](https://pixelize.nl/ai-automatisering).

*Nederlands:* gratis AI-automatiseringen voor vakbedrijven en ondernemers: opvolging van nieuwe aanvragen en het beantwoorden van Google-reviews met Claude. Gemaakt door [Pixelize](https://pixelize.nl/ai-automatisering).
