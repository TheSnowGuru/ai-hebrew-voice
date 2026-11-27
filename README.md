# ai-hebrew-voice

[![Built by Speaq.Ai](https://img.shields.io/badge/built%20by-Speaq.Ai-6c47ff)](https://speaq.ai)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

**Production-ready prompt templates for Hebrew AI voice agents.**

<div dir="rtl">

תבניות פרומפט מוכנות לסוכנים קוליים בעברית — שירות לקוחות, קביעת תורים, הזמנות, לידים ועוד. כל תבנית כוללת טון ושפה, טיפול נכון במגדר, הקראת מספרים, תאריכים וטלפונים בעברית מדוברת, כללי העברה לנציג/ה אנושי/ת ומה אסור לעשות. חינם ובקוד פתוח.

</div>

## Why

Generic voice-agent prompts break in Hebrew: numbers get read wrong, the agent flips gender mid-sentence, dates come out as `28/11`, and phone numbers become one long number. These templates are written in Hebrew, for Hebrew speech, and handle those details explicitly.

## Templates

| Template | Hebrew | Use case | Direction |
|---|---|---|---|
| [after-hours-receptionist](templates/after-hours-receptionist.md) | מזכירות אחרי שעות הפעילות | Take messages, answer FAQs, route urgent calls | Inbound |
| [clinic-appointment-booking](templates/clinic-appointment-booking.md) | קביעת תורים למרפאה | Clinics, dentists and therapists | In / Out |
| [customer-support](templates/customer-support.md) | שירות לקוחות — קו ראשון | First-line support from a knowledge base | Inbound |
| [delivery-status](templates/delivery-status.md) | סטטוס משלוח | "Where is my order" and delivery coordination | In / Out |
| [lead-qualification](templates/lead-qualification.md) | סינון והכשרת לידים | Web-lead follow-up and sales line | In / Out |
| [payment-reminder](templates/payment-reminder.md) | תזכורת תשלום | Courteous reminders for due/overdue payments | Outbound |
| [real-estate-inquiry](templates/real-estate-inquiry.md) | פניות נדל״ן | Property listing calls (sale/rent) | Inbound |
| [restaurant-reservations](templates/restaurant-reservations.md) | הזמנת מקומות במסעדה | Restaurants, cafés and bars | Inbound |

Machine-readable metadata for all templates (ids, titles, variables) is in [`templates/index.json`](templates/index.json).

Also read: **[Hebrew TTS/STT pitfalls](docs/tips.md)**.

## Usage

1. Pick a template from the table above.
2. Replace every `{{variable}}` — each template lists its variables in a table.
3. Paste the result as the system prompt of your voice agent (any LLM + TTS/STT stack).
4. Call it and listen. Adjust tone and escalation rules for your business.

Each template follows the same structure:

- **תפקיד** — role and goal
- **טון וסגנון דיבור** — tone, register, gender handling
- **משתנים** — variables to fill
- **מהלך השיחה** — call flow
- **מספרים, תאריכים ומספרי טלפון** — how to say numbers, dates and phones in Hebrew
- **כללי העברה לנציג/ה אנושי/ת** — escalation rules
- **מה לא לעשות** — guardrails

Fill variables programmatically:

```js
const meta = await (await fetch("templates/index.json")).json();
let prompt = await (await fetch(meta.templates[0].file)).text();
prompt = prompt.replace(/\{\{(\w+)\}\}/g, (_, k) => values[k] ?? `{{${k}}}`);
```

### Browse online

Open [`index.html`](index.html) (or the GitHub Pages site for this repo) to browse and preview all templates in the browser. To run locally:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Contributing

Contributions are welcome — new templates, fixes to Hebrew phrasing, and new pitfalls for `docs/tips.md`.

1. Fork and create a branch.
2. For a new template, copy an existing file in `templates/` and keep the same sections, header line (`Template ID` / `Use case`) and footer.
3. Add an entry to `templates/index.json` and a row to the table above.
4. Write numbers, dates and phone numbers the way they should be **spoken**, and keep the caller's gender neutral until it's clear.
5. Open a pull request describing the use case and how you tested it.

Please don't include real customer data, phone numbers or secrets in templates or examples.

## Built by Speaq.Ai

These templates come from building Hebrew voice agents in production at **[Speaq.Ai](https://speaq.ai)** — AI voice agents that speak natural Hebrew for businesses.

- Website: [speaq.ai](https://speaq.ai)
- Try it live: [app.speaq.ai](https://app.speaq.ai)

## License

[MIT](LICENSE) © 2026 Speaq.Ai
