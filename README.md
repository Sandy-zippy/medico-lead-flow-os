# Medico Lead Flow OS

Complete lead generation and automation system for **Medico Construction & Design Ltd.** — healthcare clinic design-build specialists in BC & Alberta.

## Live Pages

| Page | URL |
|------|-----|
| **Funnel A — Landing Page** | [View](funnel-a/index.html) |
| **Funnel A — Thank You** | [View](funnel-a/thank-you.html) |
| **Funnel B — Dental Guide** | [View](funnel-b/dental-guide.html) |
| **Funnel B — Cost Guide** | [View](funnel-b/cost-guide.html) |
| **Funnel B — Thank You** | [View](funnel-b/thank-you.html) |

## Repository Structure

```
/
├── funnel-a/                    # Google Ads high-intent funnel
│   ├── index.html               # Landing page — "Get My Build Number"
│   └── thank-you.html           # Post-form thank you + calendar booking
├── funnel-b/                    # Meta Ads lead magnet funnel
│   ├── dental-guide.html        # Dental practice guide landing page
│   ├── cost-guide.html          # Clinic cost guide landing page
│   └── thank-you.html           # Post-download thank you + booking CTA
├── brand/                       # Brand assets
│   ├── logo.svg                 # Official Medico logo
│   ├── brand.css                # Reusable brand stylesheet
│   └── brand-guide.md           # Brand guidelines reference
├── ads/                         # Ad creative briefs
│   └── creative-pack.md         # Google + Meta ad copy & specs
├── n8n-workflows/               # 8 automation workflows (importable JSON)
│   ├── M01-instant-response.json
│   ├── M02-speed-to-lead.json
│   ├── M03-after-hours-morning.json
│   ├── M04-booking-reminders.json
│   ├── M05-nurture-sequence.json
│   ├── M06-monday-sync.json
│   ├── M07-jobthread-sync.json
│   └── M08-weekly-report.json
├── guides/                      # Setup documentation
│   └── medico-ghl-setup-steps.md
└── medico-lead-flow-os.md       # Master implementation document
```

## System Overview

- **CRM**: GoHighLevel (9-stage pipeline)
- **Automations**: 8 n8n workflows (instant response, speed-to-lead, nurture, booking, reporting)
- **Funnels**: 2 funnels (Google high-intent + Meta lead magnet)
- **Integrations**: GHL + n8n + Monday.com + JobThread + WhatsApp

## Brand

- **Primary Blue**: `#1B75BC`
- **Dark Gray**: `#404041`
- **Typography**: Montserrat (headings) + Open Sans (body)

---

Built by [ZippyScale](https://zippyscale.com) for Team Medico.
