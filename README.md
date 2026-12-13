# WhatsApp and CRM two-way sync

**Status:** Reply sync running; booking sequence in testing  
**Stack:** Zapier code workflows, Twilio WhatsApp, CRM

## Purpose
Puts WhatsApp conversations inside the CRM where the sales team already works.

## What makes it different
Inbound messages become CRM notes and owner tasks, and the team replies by writing a note.

## Why it was built
Leads in countries not covered by SMS needed a channel the team could track.

## Flow
```mermaid
flowchart TD
 I[Inbound WhatsApp] --> S{Opt-out?}
 S -- Yes --> O[Record opt-out]
 S -- No --> T[CRM note and owner task]
 N[Team writes reply note] --> W[Send on WhatsApp]
```

## Edge cases handled
- Opt-outs are stored on the lead

_Generalized case study. No client data, credentials or configuration._
