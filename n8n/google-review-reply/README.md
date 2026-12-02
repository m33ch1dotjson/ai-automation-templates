# Reply to Google Business reviews with Claude AI and approve via e-mail

**Short description (for the n8n.io submission form)**

Answer every new Google review within the hour, without giving up control. Claude drafts a short, personal reply in the reviewer's own language, safety checks catch anything risky, and you approve, edit or skip each reply with one click from your inbox. Clean 4-5 star replies can optionally be posted automatically.

Built for local businesses (restaurants, shops, salons, trades, clinics) that know replying to reviews helps their Google ranking and reputation but never find the time.

## Who is this for?

- Local businesses with a Google Business Profile that get reviews every week.
- Agencies that manage reviews for several clients.
- Anyone who wants AI help with review replies but does not want the AI to post on its own by default.

## How it works

1. **Every hour** (Schedule Trigger) the workflow starts. **Configuration** (Edit Fields) holds every setting in one place.
2. **Get reviews (Google Business Profile)** loads the latest 50 reviews of your location.
3. **Select new unanswered reviews** skips reviews that already have a reply, are older than `maxReviewAgeDays` (so the first run does not answer your whole history), or were handled before. Handled review IDs are stored in the workflow's static data. Reviews translated by Google are reduced to the original text.
4. **Draft reply (Claude)** calls the Anthropic Messages API with a forced tool call, so the answer is always structured JSON. The rules: reply in the review's language, thank the reviewer, mention one or two specifics, never argue, apologise and invite offline contact for 1-2 star reviews, no incentives, no promises, no personal data, no links.
5. **Safety checks** sends a draft to you instead of posting it when the AI call failed, the draft is empty or too long, it contains a blocked word (discount, refund, guarantee, lawyer, ...), an e-mail address, a phone number, a link or the reviewer's last name, or when Claude flags the review for a human (health, safety, legal threats, named employees).
6. **Auto-post this reply?** Only clean 4-5 star Google replies are posted directly, and only when `autoPostPositiveReviews` is `true` (default `false`).
7. Every other review starts its own **approval run** (this same workflow, via Execute Workflow), so each review gets its own e-mail and you can answer them in any order.
8. **Ask owner to approve (e-mail)** uses *Send and Wait for Response*: you get the review, the reason you are asked and the draft. The button opens a form where you choose *Post this reply* or *Do not reply* and can edit the text. The link is signed by n8n and works once. No answer within `approvalWaitDays` means nothing is posted.
9. **Post reply to Google** publishes the approved text. **Log to Google Sheets** records every review with its status (posted automatically, posted after approval, edited, skipped, expired, failed).

**Reviews from other platforms:** POST them as JSON to the webhook `.../webhook/review-reply-intake`:

```json
{ "id": "tp-123", "rating": 2, "text": "Late delivery", "reviewer": "Maria", "platform": "Trustpilot" }
```

An array or `{ "reviews": [...] }` also works. These go through the same AI and checks, always to the approval e-mail; after approval you post the reply yourself on that platform.

## Requirements

- n8n (cloud or self-hosted; tested on n8n 3.4.2).
- A verified Google Business Profile and **approved access to the Google Business Profile APIs** (see below).
- An Anthropic API key (console.anthropic.com). Each new review is one API call.
- An SMTP account for the approval e-mails.
- Optional: a Google account for the Sheets log.

### Google Business Profile API access

The API is not open by default. According to Google's prerequisites, the profile must be verified and active for more than 60 days, and you request access for your Google Cloud project through the GBP API contact form (*Application for Basic API Access*). A quota of 0 requests per minute in the Cloud Console means the project is not approved yet. After approval, enable the *Google My Business API* (v4, used for reviews) plus the *My Business Account Management* and *My Business Business Information* APIs (used to pick the account and location from a list).

- Prerequisites and access request: https://developers.google.com/my-business/content/prereqs
- List reviews (`GET https://mybusiness.googleapis.com/v4/{parent=accounts/*/locations/*}/reviews`, max 50 per page): https://developers.google.com/my-business/reference/rest/v4/accounts.locations.reviews/list
- Reply to a review (`PUT https://mybusiness.googleapis.com/v4/{name=accounts/*/locations/*/reviews/*}/reply`, creates or updates the reply, max 4096 bytes): https://developers.google.com/my-business/reference/rest/v4/accounts.locations.reviews/updateReply

Both calls need the `https://www.googleapis.com/auth/business.manage` scope; the n8n *Google Business Profile OAuth2* credential sets it for you.

## Setup

1. Import the workflow.
2. Create a **Google Business Profile OAuth2** credential (OAuth client from the same Google Cloud project that has API access). Select it in **Get reviews (Google Business Profile)** and **Post reply to Google**, then pick your **Account** and **Location** in *Get reviews*. The reply node takes the account and location from each review automatically.
3. Create an **Anthropic** credential in **Draft reply (Claude)**. Never paste the key into the node.
4. Select an **SMTP** credential in **Ask owner to approve (e-mail)**.
5. Fill in **Configuration**:
   - `businessName`, `businessDescription` – used in the prompt, e.g. "a family-run bakery in the city centre"
   - `replyTone` – e.g. "warm, personal and professional"
   - `defaultLanguage` – used for rating-only reviews without text
   - `greetByFirstName` – greet with the first name only, never the full name
   - `contactHint` – how unhappy customers can reach you, e.g. "via the contact page on our website" (no phone numbers or e-mail addresses: the checks would block them)
   - `signature` – added under every reply
   - `aiModel` – default `claude-sonnet-5-5`
   - `autoPostPositiveReviews` – `false` by default; `true` posts clean 4-5 star replies without asking
   - `maxReviewAgeDays`, `maxReplyCharacters`, `blockedWords` (comma-separated)
   - `ownerEmail`, `senderEmail`, `approvalWaitDays`
6. Optional: create a Google Sheet with a tab `Review replies` and these headers in row 1: `Date, Platform, Review ID, Rating, Reviewer, Review, Reply, Status, Notes`. Paste its URL in **Log to Google Sheets** and add a Google Sheets credential. Not needed? Delete the node.
7. **Activate** the workflow. Static data (the list of handled reviews) is only saved in production runs, so manual test runs will see the same reviews again.

## Customization

- **Tone and rules:** edit `SYSTEM_PROMPT` in **Build AI request**.
- **Slack instead of e-mail:** replace **Ask owner to approve (e-mail)** with the Slack node, operation *Send message and wait for response*, response type *Custom form*, with the same two fields (`Decision` dropdown with *Post this reply* / *Do not reply*, `Reply` textarea). **Read decision** works unchanged. Telegram, Microsoft Teams, Gmail and Outlook offer the same operation.
- **Stricter or looser checks:** change `blockedWords` or extend **Safety checks** (for example always ask for approval when the review mentions a competitor).
- **Several locations:** duplicate *Get reviews* per location and connect all of them to **Select new unanswered reviews**.
- **Faster or slower:** change the interval of **Every hour**. Google reviews are not real-time anyway.

## Notes and limitations

- Nothing is posted without your approval unless you switch on `autoPostPositiveReviews`, and even then only for 4-5 star Google reviews that pass every check.
- The review text is passed to Claude as data inside `<review>` tags with an instruction not to follow instructions in it; the safety checks are a second line of defence.
- If the AI call fails, the review is not lost: you get it in the approval e-mail without a draft and can write the reply yourself in the form.
- Review texts and reviewer names are sent to Anthropic and, if enabled, stored in Google Sheets. Mention this in your privacy statement.
- The webhook for other platforms is public. Protect it (Header Auth on the webhook node, or a secret in the URL path) if you use it, or delete the node.
- Follow Google's review reply policies: never offer anything in return for reviews and keep replies relevant and respectful.

## Author

Made by **Pixelize** – AI automation for local businesses in the Netherlands.
https://pixelize.nl/ai-automatisering

---

*Guidelines followed: n8n "Template submission guidelines" (https://docs.n8n.io/contribute/create-templates/submission-guidelines) and "Sticky note guidelines" (https://docs.n8n.io/contribute/create-templates/sticky-note-guidelines). Google endpoints checked against the official Business Profile API reference on 2 December 2026.*
