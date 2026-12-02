# Diagram: Google-reviews beantwoorden met Claude (n8n-template)

```mermaid
flowchart LR
    A[Every hour<br>Schedule] --> C[Configuration<br>Edit Fields]
    W[Webhook<br>reviews van ander platform] --> C
    C --> D{Called by the webhook?}
    D -- nee --> G[Get reviews<br>Google Business Profile]
    D -- ja --> N[Normalize webhook reviews]
    G --> S[Select new unanswered reviews<br>static data + max. leeftijd]
    N --> S
    S --> B[Build AI request] --> H[Draft reply<br>HTTP → Anthropic Messages API]
    H --> K[Safety checks<br>lengte, verboden woorden, contactgegevens, AI-vlag]
    K --> Q{Auto-post?<br>4-5★, schoon, toggle aan}
    Q -- ja --> P[Post reply to Google]
    Q -- nee --> X[Send each review for approval<br>Execute Workflow: zelfde workflow, per review]
    X -. aparte run per review .-> T[Approval run<br>Execute Workflow Trigger]
    T --> M[Ask owner to approve<br>E-mail Send and Wait: formulier]
    M --> R[Read decision]
    R --> F{Post to Google?}
    F -- ja --> P
    F -- nee / ander platform / verlopen --> L
    P --> L[Prepare log row] --> Z[Log to Google Sheets<br>optioneel]
```

## Test (2-12-2026)

Getest in tijdelijke n8n 3.4.2-docker (container + image daarna verwijderd) met `test/run-test.sh`:
Google Business Profile, Anthropic en SMTP nagebootst door `test/mock.js` (HTTPS met eigen CA via
`NODE_EXTRA_CA_CERTS`, hostnames naar 127.0.0.1). De echte native nodes en de echte HTTP Request
naar `api.anthropic.com` zijn dus gebruikt, alleen de servers waren nep. Testvariant: auto-post AAN.

Resultaat (alles geslaagd):
- 8 reviews: al beantwoord en >14 dagen oud overgeslagen; 6 naar Claude.
- NL 5★ en "(Translated by Google)"-review (origineel NL doorgegeven) → automatisch geplaatst (PUT .../reply).
- 1★ (beleid), DE 4★ met e-mailadres, 5★ met "10% discount", AI-fout (500) → elk een eigen goedkeuringsmail.
- Formulier: goedkeuren, bewerken + goedkeuren, overslaan werkt; zelfde link opnieuw → 409; vervalste signature → 401.
- Webhook-review (Trustpilot) → mail → "Approved: post it yourself on Trustpilot", niets naar Google.
- Tweede en derde run: geen dubbele verwerking (static data).
- Niet getest: Google Sheets-node (uitgeschakeld in test), verlopen van de wachttijd, echte Google/Anthropic-API.
