# Diagram: AI-opvolging van nieuwe aanvragen

```mermaid
flowchart LR
    A[Webhook<br>Receive form submission] --> B[Configuration<br>Edit Fields]
    B --> C[Validate and normalize lead<br>Code]
    C --> D{Is the submission valid?}
    D -- nee --> E[Respond: invalid input<br>400]
    D -- ja --> F[Respond: thank you<br>200]
    F --> G[Build AI request<br>Code]
    G --> H[Classify lead and draft reply<br>HTTP → Anthropic Messages API]
    H --> I[Parse AI result<br>Code + guardrails]
    I --> J{Is it spam?}
    J -- ja --> K[Spam: stop here]
    J -- nee --> L{Safe to auto-reply?}
    L -- ja --> M[Send reply to lead<br>SMTP]
    M --> N[Build owner summary<br>Code]
    L -- nee: twijfel/prijs/API-fout --> N
    N --> O[Notify business owner<br>SMTP]
    O --> P[Log lead in Google Sheets<br>optioneel]
```

Zonder Mermaid:

```
Formulier ─POST─> [Webhook] → [Configuration] → [Validate & normalize] → <geldig?>
                                                                          │nee → [Respond 400]
                                                                          │ja  → [Respond 200 "bedankt"]
                                                                                    ↓
                                     [Build AI request] → [Claude: classificeer + concept] → [Parse + guardrails]
                                                                                                   ↓
                                                                    <spam?> ─ja→ [stop]
                                                                       │nee
                                                              <veilig om te sturen?>
                                                    ja ↙                              ↘ nee (prijs, leeg, API-fout, auto-reply uit)
                                        [Mail naar lead]                               │
                                                    ↘                                 ↙
                                                 [Samenvatting eigenaar] → [Mail eigenaar] → [Google Sheets]
```
