# Dead Lead Retrieval

> A daily n8n workflow that reopens dormant leads: it reads the `Dead Leads` tab, writes a
> context-aware check-in with OpenAI, sends it signed, and pings Discord with the lead's name.
> A reply flips the row to **Replied** on its own.

![n8n](https://img.shields.io/badge/automation-n8n-EA4B71?logo=n8n&logoColor=white)
![Google Sheets](https://img.shields.io/badge/list-Google%20Sheets-34A853?logo=googlesheets&logoColor=white)
![OpenAI](https://img.shields.io/badge/llm-OpenAI-412991?logo=openai&logoColor=white)
![Gmail](https://img.shields.io/badge/email-Gmail-EA4335?logo=gmail&logoColor=white)
![Discord](https://img.shields.io/badge/ping-Discord-5865F2?logo=discord&logoColor=white)

![Dead Lead Retrieval workflow canvas](./assets/screenshot.png)

▶ **[Watch the 30s overview →](https://inodepi.github.io/dead-lead-retrieval/)**

---

## Why this exists

Dormant leads rarely die because someone said "no". They die because nobody followed up. Manual
follow-up is slow and gets deprioritised; a blind blast burns the relationship.

This build takes the middle path: every check-in is written from the lead's own notes, sent in the
operator's voice, and tracked. Nothing waits on a human, and nothing gets chased twice.

## Flow

```
Daily 10:00 (Asia/Manila)
  → Read Dead Leads (Sheets, tab "Dead Leads")
  → Cap & Filter (Status = To Do, 30-day cooldown, max 10 per run)
  → Write Check-in (OpenAI, three sentences, from the original notes)
  → Prepare Email (escape, HTML body + inodepi signature)
  → Send Check-in (Gmail, auto-send)
  → Mark Sent (Status = Sent, Sent At = now)
  → Notify Dead Lead (Discord #dead-leads: "👻 {name} is haunting you")

Gmail Replies (poll every minute)
  → Read Leads Again
  → Match Reply (sender email against rows with Status = Sent)
  → Mark Replied (Status = Replied)
  → Notify Reply (Discord: "🎉 {name} came back from the dead")
```

`Send Check-in`, `Notify Dead Lead` and `Notify Reply` continue on error, so one bad row never
stops the run.

## Dead Leads tab

Tab in the `LEADS` spreadsheet (`11LHKzu-cjY4GgrTIuYO2RT2UhRsBw9_SXXL105hdLq8`).

| Column | Example | Notes |
|---|---|---|
| `Lead ID` | `DL-001` | Match key for every update |
| `Lead Name` | `Marisol Reyes` | Used in the subject and the ping |
| `Company` | `Reyes Roofing` | Context for the model |
| `Email` | `marisol@reyesroofing.com` | Send target and reply match |
| `Interest Notes` | `invoice reminders + missed calls` | The only context the model gets |
| `Status` | `To Do` / `Sent` / `Replied` | `To Do` is the only status the run picks up |
| `Last Contact` | `2026-09-15` | Rows newer than 30 days are skipped |
| `Sent At` | `2026-11-28 21:01` | Written by the workflow |

## Email

Plain HTML, Gmail account, no drafts. Subject `Checking in, {first name}`.

The body is three sentences written from `Interest Notes`, then the standard inodepi signature:

```
--
Your Name
n8n Automation Architect • inodepi
inodepi.github.io  |  GitHub  |  you@example.com  |  WhatsApp: +00 000 000 0000
Fully automated — this email was written and sent by a workflow I built. The same build can run for your business.
```

The last line renders below the contact row, 11.5px italic grey. Model text is HTML-escaped before
it is wrapped, so a stray `<` or `&` cannot break the body.

Paragraphs: the prompt asks for one sentence per line, and `Prepare Email` falls back to splitting
on sentence boundaries when the model returns a single block. Lines are joined with `<br><br>`, so
the check-in never renders as one wall of text.

## Discord

Webhook credential `dead-leads`, channel `#dead-leads`.

- Check-in sent: `👻 {Lead Name} is haunting you` — rose embed, fields for lead, company, email and interest.
- Reply received: `🎉 {Lead Name} came back from the dead` — teal embed.

## Bind before activating

1. **Google Sheets** — `Read Dead Leads`, `Mark Sent`, `Read Leads Again`, `Mark Replied` → `LEADS` spreadsheet, tab `Dead Leads`. Credential `google-service`.
2. **OpenAI** — `OpenAI Model` → `OpenAI account`.
3. **Gmail** — `Send Check-in` and `Gmail Replies` → `Gmail account` (OAuth, not the service account).
4. **Discord** — both notify nodes → the `dead-leads` webhook.
5. **Timezone** — workflow settings are `Asia/Manila`, so `Daily 10:00` is 10:00 PHT.

The export is not stored in this repo; download it from the editor link above
(n8n → ⋯ → Download).
