# Medico Lead Flow OS — Master Implementation Guide

> **Client:** Medico Construction & Design Ltd. (Team Medico)
> **Prepared by:** ZippyScale | Sandy
> **Date:** February 14, 2026
> **Version:** 1.1
> **Status:** Implementation ready — GHL contacts created, 8 n8n workflows built, awaiting manual GHL UI setup

### Build Status

| Component | Status | Notes |
|-----------|--------|-------|
| Master document | Done | This file |
| GHL contacts (Dal + Rochelle) | Done | IDs: `HjYec8lft66lTRzkngqm`, `tLMAQjezCOhb2KBDn8xg` |
| GHL pipeline + stages | **Pending** | Manual GHL UI — see [setup guide](/Users/sandy/Downloads/Claude%20Code/guides/medico-ghl-setup-steps.md) |
| GHL custom fields (24) | **Pending** | Manual GHL UI — see setup guide |
| GHL calendar | **Pending** | Manual GHL UI — see setup guide |
| GHL forms (A + B) | **Pending** | Manual GHL UI — after fields created |
| GHL tags | **Pending** | Manual GHL UI — see setup guide |
| n8n workflows (8) | Done | JSON files at `/n8n-workflows/medico-automations/` |
| n8n env vars | **Pending** | Need pipeline/stage IDs from GHL UI setup |
| Funnel A landing page | **Pending** | Copy ready below, needs design + build |
| Funnel B landing pages | **Pending** | Copy ready below, needs design + build |
| Lead magnet PDFs (3) | **Pending** | Outlines ready below, needs design |
| Google Ads restructure | **Pending** | Strategy ready below |
| Meta Ads restructure | **Pending** | Strategy ready below |
| Monday.com API setup | **Pending** | Need Dal's API token |
| Acceptance tests (11) | **Pending** | Run after all components live |

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Current State & Problems](#2-current-state--problems)
3. [System Architecture](#3-system-architecture)
4. [GHL Setup — Step-by-Step](#4-ghl-setup)
5. [Funnel Architecture & Landing Pages](#5-funnel-architecture)
6. [Automation Logic Map](#6-automation-logic-map)
7. [n8n Workflow Specifications](#7-n8n-workflow-specifications)
8. [Copy Pack — All Templates](#8-copy-pack)
9. [Google Ads Strategy](#9-google-ads-strategy)
10. [Meta Ads Strategy](#10-meta-ads-strategy)
11. [Social Media Strategy](#11-social-media-strategy)
12. [UTM & Tracking Plan](#12-utm--tracking-plan)
13. [Monday.com Integration](#13-monday-integration)
14. [JobThread Integration](#14-jobthread-integration)
15. [Mac Mini Offline Marketing](#15-mac-mini-offline-marketing)
16. [Weekly Reporting System](#16-weekly-reporting)
17. [Acceptance Tests](#17-acceptance-tests)
18. [Implementation Timeline](#18-implementation-timeline)
19. [Assumptions & Prerequisites](#19-assumptions)

---

## 1. Executive Summary

Medico Construction is a healthcare clinic design-build firm (50+ clinics, BC & Alberta) with a broken lead flow. Leads come through scattered Google/Meta ads, get manually qualified on business.facebook, and manually entered into Monday CRM. No automation, no attribution, no tracking.

**This document builds:** A complete automated lead pipeline where:
- GHL is the single source of truth
- Two funnels (Google high-intent + Meta lead magnet) capture leads with qualification data
- Automations handle instant response, speed-to-lead escalation, after-hours logic, booking reminders, and nurture sequences
- n8n glues everything together with WhatsApp alerts to Rochelle (follow-up person, PT timezone)
- Qualified leads auto-sync to Monday.com; Won deals auto-sync to JobThread
- Weekly reports generate automatically with actionable insights

**Key constraint:** All follow-ups handled by Rochelle in Canada (America/Vancouver, Mon-Fri 9AM-6PM PT).

---

## 2. Current State & Problems

| Area | Current State | Problem |
|------|--------------|---------|
| **Google Ads** | $50 USD/day, scattered keywords | No strategy, broad match waste, traffic to messy website |
| **Meta Ads** | $100 USD/day, old creatives | No lead magnet, native lead forms (low quality), stale creative |
| **Website** | medicoconstruction.com | No clear CTAs, missing contact details, no conversion path |
| **Lead Flow** | Facebook → manual qualify → manual Monday entry | Broken attribution, leads fall through cracks |
| **CRM** | Monday.com (for ops) | No automation feeding it, manual data entry |
| **Tracking** | None | Can't trace lead-to-call, qualified appointments, or revenue |
| **Instagram** | @team.medico, 1,581 followers, 607 posts | Weak engagement, no lead gen, no DM automation |
| **Follow-up** | Rochelle manually calling | No speed-to-lead tracking, no after-hours handling |

**Revenue at risk:** Every day without automation = leads going cold, Rochelle's time wasted on manual tasks, zero attribution on $150+/day ad spend.

---

## 3. System Architecture

```
                    TRAFFIC SOURCES
                    ┌────────────────┐
                    │  Google Ads    │──── Funnel A (High Intent)
                    │  Meta Ads      │──── Funnel B (Lead Magnet)
                    │  Instagram     │──── Bio Link
                    │  Organic/Ref   │──── Website
                    └───────┬────────┘
                            │
                    ┌───────▼────────┐
                    │  GHL FORMS     │  ← UTM tracking captured
                    │  (Form A / B)  │
                    └───────┬────────┘
                            │
                    ┌───────▼────────┐
                    │  GHL (BRAIN)   │  ← Single source of truth
                    │  Pipeline      │
                    │  Custom Fields │
                    │  Calendar      │
                    │  Automations   │
                    └───────┬────────┘
                            │ Webhooks
                    ┌───────▼────────┐
                    │    n8n         │  ← Glue layer
                    │  8 Workflows   │
                    └──┬──┬──┬──┬───┘
                       │  │  │  │
            ┌──────────┘  │  │  └──────────┐
            ▼             ▼  ▼             ▼
    ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
    │ WhatsApp │  │ SMS/Email│  │ Monday   │  │ JobThread│
    │ Alerts   │  │ Nurture  │  │ (Design) │  │  (Won)   │
    │ Rochelle │  │ Sequences│  │          │  │          │
    └──────────┘  └──────────┘  └──────────┘  └──────────┘
```

**Data Flow Rules:**
- NO lead goes to Monday before "Signed — Design" stage
- NO lead goes to JobThread before "Signed — Construction" stage
- NO Facebook native lead forms — landing pages ONLY
- EVERY lead must have: clinic type, location, timeline, lease status, contact details
- ALL automations respect Rochelle's timezone (America/Vancouver, Mon-Fri 9-6 PT)

---

## 4. GHL Setup

### 4.1 Create Medico Sub-Account

**IMPORTANT:** Create a SEPARATE GHL sub-account for Medico (NOT inside ZippyScale's location).

| Setting | Value |
|---------|-------|
| Location Name | Medico Construction & Design Ltd. |
| Timezone | America/Vancouver |
| Currency | CAD |
| Address | 200-2630 Croydon Dr, Surrey, BC V3Z6T3 |
| Phone | Provision Canadian number (604 or 778 area code) via LC Phone |
| Email Domain | medicoconstruction.com (requires DKIM/SPF/DMARC verification) |

**Users to create:**
| User | Role | Email |
|------|------|-------|
| Dal Riar | Admin | dal@riargroup.com | GHL Contact ID: `HjYec8lft66lTRzkngqm` |
| Rochelle | Sales | (get Rochelle's email) | GHL Contact ID: `tLMAQjezCOhb2KBDn8xg` |
| Sandy (ZippyScale) | Agency Admin | prandy@zippyscale.com | — |

### 4.2 Pipeline: "Medico — Sales"

Create this pipeline with 9 stages:

| # | Stage Name | Purpose | Auto-Actions |
|---|-----------|---------|-------------|
| 1 | New Lead | Form submit lands here | M01: Instant response + WhatsApp |
| 2 | Contacted | Rochelle made first contact | Speed-to-lead tracking ends |
| 3 | Discovery Scheduled | Call booked via calendar | M04: Reminder sequence starts |
| 4 | Discovery Completed | Call done, needs proposal | Design proposal prep |
| 5 | Design Proposal Sent | Design proposal delivered | Follow-up sequence |
| 6 | Signed — Design | Client signed design contract | M06: Monday.com sync |
| 7 | Construction Proposal Sent | Build proposal delivered | Follow-up sequence |
| 8 | Signed — Construction | Client signed build contract | M07: JobThread sync |
| 9 | Closed Lost | Dead / not proceeding | Post-mortem, add to nurture |

> **Note:** Record the Stage IDs after creation — they're needed for n8n workflow configuration.

### 4.3 Custom Fields

#### Opportunity Fields (18)

| # | Field Name | Key | Type | Options |
|---|-----------|-----|------|---------|
| 1 | Clinic Type | `opportunity.clinic_type` | SINGLE_OPTIONS | Dental, Optometry, Ophthalmology, Pharmacy, Veterinary, Physiotherapy, Medical, Naturopathy, Medispa, Multi-Disciplinary, Other |
| 2 | Location City | `opportunity.location_city` | TEXT | — |
| 3 | Province | `opportunity.province` | SINGLE_OPTIONS | BC, Alberta |
| 4 | Square Footage | `opportunity.sqft` | NUMERICAL | — |
| 5 | Lease Status | `opportunity.lease_status` | SINGLE_OPTIONS | Secured, Negotiating, Looking, Owned, Unknown |
| 6 | Timeline | `opportunity.timeline` | SINGLE_OPTIONS | 0-3 months, 3-6 months, 6-12 months, 12+ months |
| 7 | Budget Range | `opportunity.budget_range` | SINGLE_OPTIONS | Under $50K, $50K-100K, $100K-200K, $200K-500K, $500K+ |
| 8 | Lead Source | `opportunity.lead_source` | SINGLE_OPTIONS | Google Ads, Meta Ads, Instagram, Website Organic, Referral, Email |
| 9 | Lead Source Detail | `opportunity.lead_source_detail` | TEXT | — (UTM campaign name) |
| 10 | Funnel | `opportunity.funnel` | SINGLE_OPTIONS | A-Google-HighIntent, B-Meta-LeadMagnet, Organic, Referral |
| 11 | Designer | `opportunity.designer` | TEXT | — |
| 12 | Engineer | `opportunity.engineer` | TEXT | — |
| 13 | Design Proposal Link | `opportunity.design_proposal_link` | TEXT | — |
| 14 | Construction Proposal Link | `opportunity.construction_proposal_link` | TEXT | — |
| 15 | Monday Item ID | `opportunity.monday_item_id` | TEXT | — (auto-populated by M06) |
| 16 | JobThread Project ID | `opportunity.jobthread_project_id` | TEXT | — (auto-populated by M07) |
| 17 | After Hours | `opportunity.after_hours` | SINGLE_OPTIONS | Yes, No |
| 18 | Speed to Lead | `opportunity.speed_to_lead` | SINGLE_OPTIONS | Yes, No, After Hours |

#### Contact Fields (6)

| # | Field Name | Key | Type | Options |
|---|-----------|-----|------|---------|
| 1 | Clinic Type Interest | `contact.clinic_type` | SINGLE_OPTIONS | (same as opportunity) |
| 2 | Province | `contact.province` | SINGLE_OPTIONS | BC, Alberta |
| 3 | Lead Magnet Downloaded | `contact.lead_magnet` | TEXT | — |
| 4 | Booking Status | `contact.booking_status` | SINGLE_OPTIONS | Not Booked, Booked, Completed, No-Show, Cancelled |
| 5 | Nurture Stage | `contact.nurture_stage` | SINGLE_OPTIONS | Day 1, Day 2, Day 3, Day 4, Day 5, Complete |
| 6 | DNC | `contact.dnc` | SINGLE_OPTIONS | Yes, No |

### 4.4 Calendar: "Free Clinic Design Consultation"

| Setting | Value |
|---------|-------|
| Name | Free Clinic Design Consultation |
| Type | Simple (1:1) |
| Duration | 30 minutes |
| Availability | Mon-Fri, 9:00 AM - 5:30 PM PT |
| Buffer Before | 15 minutes |
| Buffer After | 15 minutes |
| Minimum Notice | 2 hours |
| Assigned To | Rochelle (primary) |
| Meeting Location | Google Meet (auto-generate) |
| Confirmation | Auto email + SMS |

**Booking page URL** will be used throughout landing pages and email CTAs. Record it after creation.

### 4.5 Forms

#### Form A — Google High-Intent Qualification

| Field | Type | Required | Maps To |
|-------|------|----------|---------|
| First Name | Text | Yes | contact.first_name |
| Last Name | Text | Yes | contact.last_name |
| Email | Email | Yes | contact.email |
| Phone | Phone | Yes | contact.phone |
| Clinic Type | Dropdown | Yes | contact.clinic_type |
| City | Text | Yes | opportunity.location_city |
| Province | Dropdown (BC, Alberta) | Yes | contact.province |
| Approx. Square Footage | Text | No | opportunity.sqft |
| Lease Status | Dropdown | Yes | opportunity.lease_status |
| Timeline | Dropdown | Yes | opportunity.timeline |
| Anything else? | Textarea | No | opportunity.notes |
| utm_source | Hidden | No | contact.source |
| utm_medium | Hidden | No | — |
| utm_campaign | Hidden | No | opportunity.lead_source_detail |
| utm_content | Hidden | No | — |
| utm_term | Hidden | No | — |

**On submit:** Redirect to Thank You page with calendar embed.

#### Form B — Meta Lead Magnet (Short)

| Field | Type | Required | Maps To |
|-------|------|----------|---------|
| First Name | Text | Yes | contact.first_name |
| Email | Email | Yes | contact.email |
| Phone | Phone | Yes | contact.phone |
| Clinic Type | Dropdown | Yes | contact.clinic_type |
| Province | Dropdown (BC, Alberta) | Yes | contact.province |
| utm_source | Hidden | No | contact.source |
| utm_campaign | Hidden | No | opportunity.lead_source_detail |

**On submit:** Redirect to Thank You page with PDF download + calendar CTA.

### 4.6 Tag Taxonomy

Create these tags in GHL:

**Temperature:**
- `medico-hot` — High intent, ready to start
- `medico-warm` — Interested, timeline 3-6 months
- `medico-cool` — Early stage, just researching

**Clinic Type:**
- `clinic-dental`, `clinic-optometry`, `clinic-ophthalmology`, `clinic-pharmacy`
- `clinic-veterinary`, `clinic-physiotherapy`, `clinic-medical`
- `clinic-naturopathy`, `clinic-medispa`, `clinic-other`

**Source:**
- `source-google`, `source-meta`, `source-instagram`, `source-organic`, `source-referral`

**Funnel:**
- `funnel-a-google`, `funnel-b-meta`, `funnel-organic`

**Status:**
- `after-hours-lead` — Submitted outside business hours
- `medico-no-show` — Missed 2+ appointments
- `medico-nurture` — Completed nurture sequence, in long-term drip
- `medico-signed-design` — Design contract signed
- `medico-signed-construction` — Construction contract signed
- `medico-lost` — Closed lost

### 4.7 Webhook Configuration

After creating the GHL sub-account, configure these webhooks to point to n8n:

| Event | n8n Webhook URL | Workflow |
|-------|----------------|----------|
| Form Submission | `https://sandyautomations.app.n8n.cloud/webhook/medico-new-lead` | M01 |
| Calendar Booking | `https://sandyautomations.app.n8n.cloud/webhook/medico-appointment-booked` | M04 |
| Stage → Signed Design | `https://sandyautomations.app.n8n.cloud/webhook/medico-signed-design` | M06 |
| Stage → Signed Construction | `https://sandyautomations.app.n8n.cloud/webhook/medico-signed-construction` | M07 |

**How to set up (GHL UI):**
1. Go to **Settings → Webhooks** in the Medico sub-account
2. Add each webhook URL
3. Select the appropriate trigger event
4. For stage-specific webhooks, use **Automation → Workflows** in GHL:
   - Create workflow trigger: "When opportunity stage changes to [stage]"
   - Add action: "Send webhook" to the n8n URL

---

## 5. Funnel Architecture

### 5.1 Funnel A — Google High Intent: "Clinic Feasibility & Cost Clarity Plan"

**Traffic:** Google Ads (high-intent healthcare construction keywords)
**Target:** Healthcare professionals actively searching for clinic builders
**URL:** `medicoconstruction.com/free-plan` or GHL-hosted funnel page

#### Landing Page Structure

**Section 1: Hero**
```
HEADLINE: Building a Healthcare Clinic in BC or Alberta?
         Get Your Free Feasibility & Cost Clarity Plan.

SUBHEADLINE: 50+ clinics built. Dental, optometry, pharmacy, veterinary,
             medical — we only build healthcare. Talk to a specialist,
             not a general contractor.

CTA BUTTON: Get My Free Clinic Plan →

TRUST BAR: 50+ Clinics Built | BC & Alberta | Design to Completion | A+ BBB Rating
```

**Section 2: Problem**
```
HEADLINE: Building a clinic is nothing like building an office.

BODY:
Healthcare spaces have unique requirements that general contractors
don't understand — and learning on your project costs you time and money.

• Compliance codes (CSA Z8000) that most builders have never heard of
• Infection control design that impacts your clinic's accreditation
• Equipment coordination — your dental chairs, X-ray units, and exam
  tables have specific plumbing, electrical, and ventilation needs
• Patient flow design that affects your revenue per hour
• Healthcare-specific permits that add 4-12 weeks if you don't plan ahead

You need a builder who's done this before. 50+ times.
```

**Section 3: What You Get (The Free Plan)**
```
HEADLINE: Here's What You'll Get — Free, No Obligation

✓ Feasibility assessment for your specific space and clinic type
✓ Preliminary cost range based on your square footage and requirements
✓ Timeline estimate from design through move-in day
✓ Permit and compliance roadmap for your municipality
✓ Equipment coordination checklist specific to your clinic type

No pressure. No obligation. Just clarity before you commit.
```

**Section 4: Social Proof**
```
HEADLINE: 50+ Healthcare Clinics Built Across Western Canada

[Grid of 3-4 project thumbnails with labels:]
- "Dr. Tony Lin — Optometry, Surrey — 1,752 sqft"
- "Pure Integrative Pharmacy — Vancouver — 2,100 sqft"
- "EPIC Veterinary Hospital — Richmond — 3,300 sqft"
- "West Airdrie Dental — Calgary — 1,800 sqft"

TESTIMONIAL: "Team Medico understood our practice from day one.
They made every square foot count." — [Client Name]
```

**Section 5: Clinic Type Grid**
```
HEADLINE: We Build Every Type of Healthcare Clinic

[Visual grid with icons:]
🦷 Dental Clinics (15+ built)
👁 Optometry Centers (8+ built)
💊 Pharmacies (6+ built)
🐾 Veterinary Hospitals (5+ built)
🏥 Medical Offices (10+ built)
🧘 Physiotherapy & Wellness (4+ built)
🌿 Naturopathic Clinics (3+ built)
✨ Med-Spas (2+ built)
```

**Section 6: Form A** (inline, not pop-up)
```
HEADLINE: Tell Us About Your Clinic Project
SUBHEADLINE: Takes 2 minutes. We'll review before your consultation.

[Form A fields from Section 4.5]

BUTTON: Get My Free Clinic Plan →
```

**Section 7: Thank You Page** (`/free-plan/thank-you`)
```
HEADLINE: Great — Here's What Happens Next

Step 1: Book your free consultation call below ↓
Step 2: We'll review your project details before the call
Step 3: You'll get a preliminary feasibility + cost range on the call

[GHL Calendar Embed]

Prefer to call? Reach Rochelle directly: 604-725-5505
```

### 5.2 Funnel B — Meta Lead Magnet: Niche-Specific Guides

**Traffic:** Meta Ads (interest-based targeting)
**Target:** Healthcare professionals thinking about a clinic but not actively searching
**URL:** `medicoconstruction.com/guide/[clinic-type]` or GHL funnel

#### Lead Magnets (3 to start)

**Guide 1 — Dental (highest volume clinic type):**
"The Complete Guide to Building Your Dental Practice in BC — Costs, Timeline & What Most Dentists Miss"

**Guide 2 — Generic (broadest reach):**
"How Much Does It Really Cost to Build a Healthcare Clinic in 2026? The BC & Alberta Guide"

**Guide 3 — Optometry:**
"From Empty Shell to Optometry Clinic: The 2026 Planning Guide for BC & Alberta"

#### Lead Magnet Page Structure

**Section 1: Hero**
```
HEADLINE: [Clinic-Type Specific]
         The 2026 Guide to Building Your [Clinic Type] in BC

SUBHEADLINE: Everything you need to know about costs, timelines, permits,
             and design — from a team that's built 50+ clinics.

CTA: Download the Free Guide →

[Mock-up image of the PDF guide cover]
```

**Section 2: What's Inside**
```
HEADLINE: What You'll Learn

Chapter 1: Is Now the Right Time? (Market conditions, interest rates)
Chapter 2: Finding the Right Space (Zoning, visibility, sqft requirements)
Chapter 3: The True Cost Breakdown (Design, permits, construction, equipment)
Chapter 4: Timeline — What to Expect (Phase by phase)
Chapter 5: The Permit Maze (BC vs. Alberta, health authority approvals)
Chapter 6: Design Decisions That Impact Revenue (Patient flow, layout)
Chapter 7: 7 Common Mistakes (and How to Avoid Them)
Chapter 8: Choosing a Construction Partner (Questions to ask)
Chapter 9: Your First 10 Steps Checklist

Based on 50+ real clinic projects across Western Canada.
```

**Section 3: Form B** (short form)
```
HEADLINE: Get Your Free Guide

[Form B fields — 5 fields only]

BUTTON: Send Me the Guide →
```

**Section 4: Thank You Page** (`/guide/thank-you`)
```
HEADLINE: Your guide is on the way! Check your email.

Want to skip the research? Book a free consultation now:
[GHL Calendar Embed]

Rochelle can walk you through everything in 30 minutes.
Call directly: 604-725-5505
```

#### Lead Magnet PDF Outline (Dental Example)

**Title Page:** "The Complete Guide to Building Your Dental Practice in BC"
**Branding:** Team Medico logo, medicoconstruction.com, 604-725-5505

**Chapter 1: Is Now the Right Time?** (2 pages)
- BC commercial real estate trends for healthcare
- Interest rate impact on build costs
- Why waiting costs more (inflation on materials)
- Decision framework: "If you have 2 of these 3, you're ready"

**Chapter 2: Finding the Right Space** (2 pages)
- Minimum sqft for dental practices (1,200-2,500 sqft typical)
- Zoning requirements for healthcare in BC municipalities
- Lease vs. buy considerations
- Location checklist: visibility, parking, accessibility

**Chapter 3: The True Cost Breakdown** (2 pages)
- Design fees: $15K-40K (or waived with build contract)
- Permits: $5K-15K depending on municipality
- Construction: $150-300/sqft depending on complexity
- Equipment coordination: $0-10K (if integrated with build)
- Contingency: 10-15% of total
- **Total range for dental:** $200K-750K depending on sqft and scope

**Chapter 4: Timeline** (1 page)
- Design phase: 4-6 weeks
- Permits: 4-12 weeks (BC) / 6-16 weeks (Alberta)
- Construction: 8-16 weeks
- Equipment install + commissioning: 1-2 weeks
- **Total: 4-9 months typical**

**Chapter 5: The Permit Maze** (1 page)
- BC: building permit, business license, health authority approval
- Alberta: development permit + building permit (longer timelines)
- Pro tip: Start design before lease is signed to overlap timelines

**Chapter 6: Design Decisions That Impact Revenue** (2 pages)
- Number of operatories (more = more revenue potential)
- Patient flow: reception → operatory → checkout (minimize backtracking)
- Sterilization center placement (infection control codes)
- Digital imaging room requirements (X-ray shielding)
- Staff areas (often overlooked, affects retention)

**Chapter 7: 7 Common Mistakes** (1 page)
1. Starting construction before design is finalized
2. Hiring a general contractor without healthcare experience
3. Underestimating permit timelines
4. Not coordinating equipment with the builder
5. Skipping the feasibility phase
6. Choosing the cheapest option (change orders cost more)
7. Not planning for future expansion

**Chapter 8: Choosing a Construction Partner** (1 page)
- Questions to ask: "How many healthcare clinics have you built?"
- Red flags: no healthcare portfolio, won't provide references, no design team
- What to look for: specialized experience, design-build model, permit expertise

**Chapter 9: Your First 10 Steps Checklist** (1 page)
1. Define your clinic type and services
2. Determine square footage needs
3. Research locations and zoning
4. Secure financing pre-approval
5. Find a healthcare-specialized builder
6. Get a feasibility assessment
7. Finalize your lease/purchase
8. Start the design process
9. Submit permits (overlap with design if possible)
10. Construction begins

**Back Cover:**
```
Ready to get started?

Book a free 30-minute consultation with Team Medico.
We'll give you a personalized feasibility plan for your dental practice.

[QR Code to booking page]
medicoconstruction.com/free-plan
604-725-5505

50+ healthcare clinics built across BC & Alberta.
```

---

## 6. Automation Logic Map

### Overview of All Automations

```
FORM SUBMIT
    │
    ├──→ M01: Instant Response (0-1 min)
    │     ├── SMS + Email (business hours version OR after-hours version)
    │     ├── WhatsApp Alert to Rochelle
    │     ├── Tags applied (clinic type, source, funnel)
    │     └── If Funnel B: PDF guide email
    │
    ├──→ M02: Speed-to-Lead (business hours only)
    │     ├── T+10min: WhatsApp ping to Rochelle if still "New Lead"
    │     └── T+30min: Escalation to Dal if still "New Lead"
    │
    └──→ M05: Nurture (if no booking within 24h)
          ├── Day 1: Educational email (clinic-type specific)
          ├── Day 2: SMS from Rochelle
          ├── Day 3: Case study email
          ├── Day 4: SMS with stat + booking link
          └── Day 5: Breakup email → Tag "medico-nurture"

CALENDAR BOOKING
    │
    └──→ M04: Booking Reminders
          ├── Confirmation email + WhatsApp to Rochelle
          ├── T-24h: Reminder email
          ├── T-1h: Reminder SMS
          └── T+30min: No-show detection → reschedule sequence

DAILY 9AM PT
    │
    └──→ M03: After-Hours Morning Brief
          └── WhatsApp to Rochelle: list of overnight leads

STAGE → "Signed — Design"
    │
    └──→ M06: Monday.com Sync
          └── Create board item with all fields mapped

STAGE → "Signed — Construction"
    │
    └──→ M07: JobThread Sync
          └── Create project (or send notification for manual entry)

FRIDAY 4PM PT
    │
    └──→ M08: Weekly Report
          └── Pipeline stats + source breakdown + stale leads → email + WhatsApp
```

### 6.1 Automation A: Instant Response (M01)

**Trigger:** GHL form submission (Form A or Form B)
**SLA:** Response within 60 seconds

```
Form Submit
  │
  ▼
[Extract: contactId, firstName, lastName, phone, email, clinicType,
         city, province, sqft, leaseStatus, timeline, funnel, UTMs]
  │
  ▼
[Check: Is it business hours?]
  │     America/Vancouver timezone
  │     Mon-Fri 9:00 AM - 6:00 PM PT
  │
  ├── YES (Business Hours) ──────────────────┐
  │                                           │
  │   SMS: "Hi {firstName}, thanks for        │
  │   reaching out to Team Medico! We         │
  │   specialize in {clinicType} clinic       │
  │   construction. Rochelle will call        │
  │   you within 10 minutes."                 │
  │                                           │
  │   Email: Welcome + next steps +           │
  │   booking link (clinic-type specific)     │
  │                                           │
  │   WhatsApp to Rochelle:                   │
  │   "NEW LEAD: {name}, {clinicType}         │
  │   in {city}. Phone: {phone}.              │
  │   CALL WITHIN 10 MINUTES!"               │
  │                                           │
  ├── NO (After Hours) ──────────────────────┐│
  │                                          ││
  │   SMS: "Hi {firstName}, our team         ││
  │   operates Mon-Fri 9AM-6PM PT.           ││
  │   Rochelle will call next business       ││
  │   day. Book directly: {link}"            ││
  │                                          ││
  │   Email: After-hours ack +               ││
  │   booking link + process overview        ││
  │                                          ││
  │   WhatsApp to Rochelle:                  ││
  │   "[AFTER HOURS] NEW LEAD: {name}        ││
  │   Contact next business day 9AM"         ││
  │                                          ││
  │   Tag: "after-hours-lead"                ││
  │                                          ││
  └──────────────────────────────────────────┘│
                                              │
  [Both branches continue:]                   │
  │                                           │
  ▼                                           │
  Tag: clinic-{type}, source-{source},        │
       funnel-{funnel}                        │
  │                                           │
  ▼ (If Funnel B only)                        │
  Email: PDF guide attachment                 │
  (clinic-type specific)                      │
```

### 6.2 Automation B: Speed-to-Lead (M02)

**Trigger:** Chained from M01 (business hours leads ONLY)
**Purpose:** Ensure Rochelle contacts leads fast

```
[Business hours lead submitted]
  │
  ▼
  Wait 10 minutes
  │
  ▼
  [Check GHL: Is opportunity still in "New Lead" stage?]
  │
  ├── YES (still New Lead) ──────────────────┐
  │                                           │
  │   WhatsApp to Rochelle:                   │
  │   "URGENT: {firstName} ({clinicType}      │
  │   in {city}) submitted 10 min ago.        │
  │   Phone: {phone}. Call NOW."              │
  │                                           │
  │   Wait 20 more minutes                    │
  │                                           │
  │   [Check GHL: Still "New Lead"?]          │
  │   ├── YES ────────────────────────────┐   │
  │   │   WhatsApp to Dal:                │   │
  │   │   "ESCALATION: {firstName}        │   │
  │   │   submitted 30 min ago.           │   │
  │   │   Rochelle hasn't contacted.      │   │
  │   │   Phone: {phone}."               │   │
  │   │                                   │   │
  │   │   WhatsApp to Rochelle:           │   │
  │   │   "FINAL: {firstName} still not   │   │
  │   │   contacted. Dal notified."       │   │
  │   │                                   │   │
  │   └── NO → End                        │   │
  │                                           │
  └── NO (moved from New Lead) → End          │
```

### 6.3 Automation C: After-Hours Handling (M03)

**Trigger:** Cron Mon-Fri at 9:00 AM PT

```
[9:00 AM PT, Monday-Friday]
  │
  ▼
  [Get all contacts tagged "after-hours-lead" still in "New Lead"]
  │
  ├── Any leads found?
  │   ├── YES ────────────────────────────────┐
  │   │   WhatsApp to Rochelle:               │
  │   │   "GOOD MORNING — You have {N}        │
  │   │   after-hours leads to contact:       │
  │   │                                       │
  │   │   1. {name} - {clinicType} - {city}   │
  │   │      Phone: {phone}                   │
  │   │   2. {name} - {clinicType} - {city}   │
  │   │      Phone: {phone}                   │
  │   │   ...                                 │
  │   │                                       │
  │   │   Call in order (oldest first)."      │
  │   │                                       │
  │   └── NO → End (no overnight leads)       │
```

### 6.4 Automation D: Booking Reminders + No-Show (M04)

**Trigger:** GHL calendar booking webhook

```
[Calendar booking confirmed]
  │
  ▼
  Move opportunity → "Discovery Scheduled"
  │
  ▼
  Send confirmation email (agenda + what to prepare)
  │
  ▼
  WhatsApp to Rochelle: "BOOKING: {name} booked for {date/time}"
  │
  ▼
  Wait until 24h before appointment
  │
  ▼
  Send reminder email: "Looking forward to tomorrow!"
  │
  ▼
  Wait until 1h before appointment
  │
  ▼
  Send reminder SMS: "Consultation with Rochelle in 1 hour"
  │
  ▼
  Wait until 30min AFTER appointment time
  │
  ▼
  [Check: Did stage move past "Discovery Scheduled"?]
  │
  ├── YES (completed) → End
  │
  └── NO (no-show) ──────────────────────────┐
      │                                       │
      SMS: "We tried reaching you.            │
      Reschedule: {link}"                     │
      │                                       │
      WhatsApp to Rochelle:                   │
      "NO-SHOW: {name} missed call"           │
      │                                       │
      Wait 24 hours                           │
      │                                       │
      [Check: Still no reschedule?]           │
      ├── YES → Second SMS:                   │
      │   "Still hoping to connect.           │
      │   Book here: {link}"                  │
      │                                       │
      └── NO → End                            │
      │                                       │
      After 2 no-shows:                       │
      Tag: "medico-no-show"                   │
      Enter nurture sequence                  │
```

### 6.5 Automation E: Non-Booking Nurture (M05)

**Trigger:** Cron daily 10:00 AM PT
**Targets:** Leads 24h+ old, no booking, not already in nurture

```
[Daily 10AM PT check]
  │
  ▼
  [Find eligible leads: stage = New Lead / Contacted,
   created > 24h ago, no booking, nurture_stage ≠ Complete]
  │
  ▼
  For each lead, check nurture_stage:
  │
  ├── Empty / Day 1:
  │   Email: "3 things every {clinicType_adj} gets wrong"
  │   Update nurture_stage → "Day 2"
  │
  ├── Day 2:
  │   SMS: Rochelle personal outreach + lease question
  │   Update nurture_stage → "Day 3"
  │
  ├── Day 3:
  │   Email: Case study for their clinic type
  │   Update nurture_stage → "Day 4"
  │
  ├── Day 4:
  │   SMS: Specific stat + booking link
  │   Update nurture_stage → "Day 5"
  │
  └── Day 5:
      Email: Breakup ("Last email from us")
      Update nurture_stage → "Complete"
      Tag: "medico-nurture"
```

**Clinic-type personalization map:**

| clinic_type | clinicType_adj | Pain point example | Project count |
|------------|---------------|-------------------|---------------|
| Dental | dentist | operatory plumbing, compressor placement | 15+ |
| Optometry | optometrist | exam room layout, imaging equipment | 8+ |
| Pharmacy | pharmacist | compounding areas, workflow design | 6+ |
| Veterinary | veterinarian | surgical suites, large animal handling | 5+ |
| Physiotherapy | physiotherapist | treatment rooms, gym equipment areas | 4+ |
| Medical | doctor | exam rooms, lab space, patient flow | 10+ |
| Naturopathy | naturopath | treatment rooms, consultation spaces | 3+ |
| Medispa | med-spa owner | treatment suites, recovery rooms | 2+ |

---

## 7. n8n Workflow Specifications

### 7.1 Environment Variables (n8n Settings → Variables)

Add these in the n8n instance at `sandyautomations.app.n8n.cloud`:

| Variable | Description | How to Get |
|----------|-------------|-----------|
| `MEDICO_GHL_API_KEY` | Private Integration Token for Medico GHL sub-account | GHL → Settings → Integrations → Private Integration Token |
| `MEDICO_GHL_LOCATION_ID` | Medico sub-account Location ID | GHL → Settings → Business Info → Location ID |
| `MEDICO_GHL_PIPELINE_ID` | Medico Sales Pipeline ID | GHL → Opportunities → Pipeline settings |
| `MEDICO_NEW_LEAD_STAGE_ID` | Stage ID for "New Lead" | GHL API or Pipeline settings |
| `MEDICO_CONTACTED_STAGE_ID` | Stage ID for "Contacted" | GHL API or Pipeline settings |
| `MEDICO_DISCOVERY_SCHEDULED_STAGE_ID` | Stage ID for "Discovery Scheduled" | GHL API or Pipeline settings |
| `MEDICO_DISCOVERY_COMPLETED_STAGE_ID` | Stage ID for "Discovery Completed" | GHL API or Pipeline settings |
| `MEDICO_SIGNED_DESIGN_STAGE_ID` | Stage ID for "Signed — Design" | GHL API or Pipeline settings |
| `MEDICO_SIGNED_CONSTRUCTION_STAGE_ID` | Stage ID for "Signed — Construction" | GHL API or Pipeline settings |
| `MEDICO_ROCHELLE_CONTACT_ID` | Rochelle's contact ID in GHL (for WhatsApp) | **`tLMAQjezCOhb2KBDn8xg`** (already created) |
| `MEDICO_DAL_CONTACT_ID` | Dal's contact ID in GHL (for escalations) | **`HjYec8lft66lTRzkngqm`** (already created) |
| `MONDAY_API_KEY` | Monday.com API token | Monday → Admin → API |
| `MONDAY_BOARD_ID` | Medico board ID in Monday | Monday → Board URL |
| `MEDICO_BOOKING_LINK` | GHL calendar booking URL | GHL → Calendars → Booking link |
| `MEDICO_FROM_EMAIL` | Sender email for Medico emails | `info@medicoconstruction.com` (after domain verification) |
| `MEDICO_SANDY_EMAIL` | Sandy's email (CC on reports) | `prandy@zippyscale.com` |
| `MEDICO_ROCHELLE_EMAIL` | Rochelle's email (CC on projects) | (get from Rochelle) |

### 7.2 Workflow Files

All 8 workflow JSON files are in:
```
/Users/sandy/Downloads/Claude Code/n8n-workflows/medico-automations/
├── M01-instant-response.json
├── M02-speed-to-lead.json
├── M03-after-hours-morning.json
├── M04-booking-reminders.json
├── M05-nurture-sequence.json
├── M06-monday-sync.json
├── M07-jobthread-sync.json
└── M08-weekly-report.json
```

### 7.3 Import & Configuration Steps

1. Log in to n8n: `sandyautomations.app.n8n.cloud`
2. Add all environment variables from Section 7.1
3. Import each workflow JSON:
   - Click **+ Add Workflow**
   - Click **...** menu → **Import from file**
   - Select the JSON file
   - Click **Save**
4. For webhook-triggered workflows (M01, M02, M04, M06, M07):
   - Open the workflow
   - Click the webhook trigger node
   - Note the **Production URL** (it will include the path from the JSON)
   - Use this URL in GHL webhook configuration (Section 4.7)
5. For scheduled workflows (M03, M05, M08):
   - Verify the cron schedule matches PT timezone
   - Activate the workflow
6. Test each workflow individually before going live (see Section 17)

### 7.4 After-Hours Detection Code

This JavaScript runs in the Code node of M01:

```javascript
// After-hours detection for America/Vancouver timezone
const now = new Date();

// Convert to PT
const ptOptions = { timeZone: 'America/Vancouver', hour12: false };
const ptTimeStr = now.toLocaleString('en-US', ptOptions);
const ptDate = new Date(ptTimeStr);

const hour = ptDate.getHours();
const day = ptDate.getDay(); // 0=Sun, 6=Sat

// Business hours: Mon-Fri (1-5), 9AM-6PM
const isBusinessHours = (day >= 1 && day <= 5) && (hour >= 9 && hour < 18);
const isAfterHours = !isBusinessHours;

return [{
  json: {
    ...$input.first().json,
    isAfterHours,
    isBusinessHours,
    currentPTTime: ptTimeStr,
    dayName: ['Sunday','Monday','Tuesday','Wednesday','Thursday','Friday','Saturday'][day],
    hour
  }
}];
```

---

## 8. Copy Pack — All Templates

### 8.1 SMS Templates

#### SMS-01: Business Hours Instant Response
```
Hi {firstName}, thanks for reaching out to Team Medico! We specialize
in {clinicType} clinic construction and received your request. Rochelle
from our team will call you within 10 minutes. - Team Medico
```

#### SMS-02: After-Hours Instant Response
```
Hi {firstName}, thanks for reaching out to Team Medico! Our team operates
Mon-Fri 9AM-6PM Pacific Time. Rochelle will call you first thing next
business day. Book directly: {BOOKING_LINK} - Team Medico
```

#### SMS-03: Lead Magnet Instant Response
```
Hi {firstName}, your clinic building guide is on its way to your email!
We've helped 50+ healthcare professionals build their dream clinics.
Questions? Rochelle is available Mon-Fri 9-6 PT at 604-725-5505.
- Team Medico
```

#### SMS-04: Nurture Day 2 (Rochelle Personal)
```
Hi {firstName}, Rochelle here from Team Medico. Quick question — have
you secured a space for your {clinicType} project yet? That's usually
step 1 and we can help you evaluate it. Reply or call: 604-725-5505
```

#### SMS-05: Nurture Day 4 (Stat + CTA)
```
Hi {firstName}, did you know we've built {count}+ {clinicType} clinics?
The #1 mistake owners make is underestimating permit timelines. Want
to chat about yours? {BOOKING_LINK} - Team Medico
```

#### SMS-06: Booking Reminder (1 hour)
```
Hi {firstName}, just a reminder — your clinic consultation with Rochelle
is in 1 hour. She'll call you at {phone}. - Team Medico
```

#### SMS-07: No-Show Follow-Up
```
Hi {firstName}, we tried reaching you for your clinic consultation today.
No worries — things come up! Reschedule here: {BOOKING_LINK} - Team Medico
```

#### SMS-08: No-Show Day 2 Follow-Up
```
Hi {firstName}, still hoping to connect about your {clinicType} project.
Book a new time here: {BOOKING_LINK}. Or reply and we'll set something up.
- Team Medico
```

### 8.2 Email Templates

#### EMAIL-01: Business Hours Welcome (Funnel A)

**Subject:** We received your clinic project request, {firstName}

```html
Hi {firstName},

Thank you for reaching out to Team Medico about your {clinicType} project
in {city}, {province}.

We've built 50+ healthcare clinics across BC and Alberta — and we ONLY
build healthcare. That means we understand the compliance codes, equipment
coordination, and patient flow design that generic contractors miss.

HERE'S WHAT HAPPENS NEXT:

1. Rochelle from our team will call you within 10 minutes
2. She'll ask a few questions about your project
3. If we're a fit, we'll schedule a 30-minute consultation to discuss
   feasibility, cost clarity, and timelines

You can also book a time directly:
[BOOK YOUR FREE CONSULTATION → {BOOKING_LINK}]

We look forward to learning about your project.

Team Medico
604-725-5505
medicoconstruction.com
```

#### EMAIL-02: After-Hours Welcome

**Subject:** Thanks for reaching out, {firstName} — we'll be in touch!

```html
Hi {firstName},

Thanks for your interest in Team Medico for your {clinicType} project.

Our team operates Monday-Friday, 9AM-6PM Pacific Time. Rochelle will
call you first thing on the next business day.

If you'd like to skip the wait and book a consultation directly,
pick a time here:
[BOOK YOUR FREE CONSULTATION → {BOOKING_LINK}]

In the meantime, here's a quick overview of our process:

Step 1: Discovery call — understand your vision, space, and budget
Step 2: Design proposal — layout, materials, preliminary budget
Step 3: Permits and engineering
Step 4: Construction — typically 8-16 weeks for most clinics

We've built 50+ healthcare clinics across Western Canada.
We look forward to helping with yours.

Team Medico
604-725-5505
medicoconstruction.com
```

#### EMAIL-03: Lead Magnet Delivery (Funnel B)

**Subject:** Your {clinicType} clinic building guide is ready, {firstName}

```html
Hi {firstName},

Here's the guide you requested:

📄 [DOWNLOAD: {guide_title}]

This guide covers everything from costs and timelines to permits and
common mistakes — based on 50+ real clinic projects across BC and Alberta.

WHAT TO DO NEXT:

If you're ready to move forward (or even just exploring), book a free
30-minute consultation with our team. We'll give you a personalized
feasibility plan for your {clinicType} project.

[BOOK YOUR FREE CONSULTATION → {BOOKING_LINK}]

No pressure, no obligation — just clarity.

Team Medico
604-725-5505
medicoconstruction.com
```

#### EMAIL-04: Nurture Day 1 (Educational)

**Subject:** 3 things every {clinicType_adj} gets wrong when building a clinic

```html
Hi {firstName},

After building 50+ healthcare clinics, we've noticed the same 3 mistakes
come up again and again:

1. UNDERESTIMATING PERMIT TIMELINES

In BC, building permits for healthcare spaces can take 4-12 weeks
depending on the municipality. In Alberta, development permits can take
even longer. Starting the design process before you've signed a lease
saves months.

2. HIRING A GENERAL CONTRACTOR INSTEAD OF A SPECIALIST

{clinicType} clinics have specific requirements — from {niche_detail}.
A general contractor figures this out on your dime. A specialist already
knows.

3. NOT PLANNING FOR EQUIPMENT EARLY

Your {clinicType} equipment has specific space, electrical, plumbing, and
ventilation requirements. If the design doesn't account for this from day
one, you'll pay for expensive change orders later.

Want to avoid these? We can walk you through the right sequence in a
30-minute call.

[BOOK A FREE CONSULTATION → {BOOKING_LINK}]

Team Medico
604-725-5505
```

**Niche detail by clinic type:**

| Clinic Type | {niche_detail} |
|------------|---------------|
| Dental | operatory plumbing, air compressor placement, and suction system routing |
| Optometry | exam room darkening, autorefractor/phoropter layout, and optical dispensary flow |
| Pharmacy | compounding room ventilation, controlled substance storage, and workflow design |
| Veterinary | surgical suite sterilization, kennel ventilation, and large animal handling areas |
| Physiotherapy | treatment room acoustics, gym equipment spacing, and hydrotherapy plumbing |
| Medical | exam room layout, lab specimen handling, and imaging room shielding |

#### EMAIL-05: Nurture Day 3 (Case Study)

**Subject:** How a {clinicType} clinic in {province} went from empty shell to opening day

```html
Hi {firstName},

We recently completed a {clinicType} project and thought you might find
it interesting.

THE CHALLENGE:
A {clinicType_adj} needed a {sqft_range} sqft clinic built in {city_example}
but was overwhelmed by the permit process and couldn't find a contractor
who understood {niche_requirement}.

THE SOLUTION:
Team Medico handled everything — from initial feasibility to design,
permits, construction, and equipment coordination. Our healthcare-specific
expertise meant zero compliance surprises.

THE TIMELINE:
{weeks} weeks from design start to move-in day.

THE RESULT:
A fully functional {clinicType} clinic designed for optimal patient flow
and built to code — on time and on budget.

Every clinic project is different, but seeing what's possible helps set
expectations. If you're curious what your project might look like, we'd
love to chat.

[BOOK A FREE CONSULTATION → {BOOKING_LINK}]

Team Medico
604-725-5505
```

#### EMAIL-06: Nurture Day 5 (Breakup)

**Subject:** Last email from us, {firstName}

```html
Hi {firstName},

We've reached out a few times about your {clinicType} project and I
don't want to be a pest.

Building a clinic is a big decision, and I understand if the timing
isn't right. We'll step back for now.

But when you're ready — whether it's next month or next year — we'll
be here. Just reply to this email or call Rochelle directly: 604-725-5505.

In the meantime, feel free to follow our work on Instagram
(@team.medico) where we share behind-the-scenes clinic builds, design
tips, and transformation reveals.

Wishing you the best,
Team Medico
medicoconstruction.com
```

#### EMAIL-07: Booking Confirmation + Agenda

**Subject:** Your Clinic Design Consultation is Confirmed, {firstName}!

```html
Hi {firstName},

Great news — your consultation with Team Medico is confirmed for
{appointmentDate} at {appointmentTime} PT.

WHAT TO PREPARE (optional, but helpful):

• Photos of your space (if you have one secured)
• Your lease terms or property details
• Any design inspiration you've collected (Pinterest, photos of clinics
  you like)
• A rough budget range in mind

Don't worry if you don't have all of this — we can work with whatever
you have.

WHAT TO EXPECT ON THE CALL:

Rochelle will walk you through:
1. Your vision and requirements for the {clinicType} project
2. Feasibility of your space and location
3. Preliminary cost range and timeline
4. Next steps if we're a good fit

This is NOT a sales pitch. It's a working session to give you clarity
on your project.

NEED TO RESCHEDULE?

Call Rochelle directly: 604-725-5505
Or use this link: {BOOKING_LINK}

See you on the call!

Team Medico
604-725-5505
medicoconstruction.com
```

#### EMAIL-08: Booking Reminder (24 hours)

**Subject:** Looking forward to our call tomorrow, {firstName}!

```html
Hi {firstName},

Just a quick reminder about your clinic consultation with Team Medico
tomorrow at {appointmentTime} PT.

TO MAKE THE MOST OF OUR 30 MINUTES:

• Photos of your space (if you have one)
• Lease terms or property details
• Design inspiration
• Budget range in mind

Don't worry if you're not fully prepared — we'll guide the conversation.

Talk tomorrow!

Rochelle
Team Medico
604-725-5505
```

### 8.3 WhatsApp Alert Templates

#### WA-01: New Lead (Business Hours)
```
🚨 NEW LEAD

Name: {firstName} {lastName}
Clinic: {clinicType}
City: {city}, {province}
Phone: {phone}
Email: {email}
Source: {funnel}
Sqft: {sqft || 'N/A'}
Lease: {leaseStatus || 'N/A'}
Timeline: {timeline || 'N/A'}

📞 CALL WITHIN 10 MINUTES!
```

#### WA-02: New Lead (After Hours)
```
🌙 [AFTER HOURS] NEW LEAD

Name: {firstName} {lastName}
Clinic: {clinicType}
City: {city}, {province}
Phone: {phone}
Email: {email}
Source: {funnel}

⏰ Contact next business day 9AM PT
Auto-response sent to lead.
```

#### WA-03: Speed-to-Lead 10min
```
⚡ URGENT: {firstName} ({clinicType} in {city}) submitted 10 min ago
and hasn't been contacted.
📞 Phone: {phone}
Call NOW.
```

#### WA-04: Speed-to-Lead 30min Escalation (to Dal)
```
🔴 ESCALATION: {firstName} ({clinicType} in {city}) submitted 30 min ago.
Rochelle hasn't made contact.
📞 Phone: {phone}
Please intervene.
```

#### WA-05: After-Hours Morning Brief
```
☀️ GOOD MORNING — You have {count} after-hours leads to contact today:

1. {name1} — {clinicType1} — {city1} — {phone1}
2. {name2} — {clinicType2} — {city2} — {phone2}
...

Call in order of submission time (oldest first).
```

#### WA-06: Booking Confirmed
```
📅 BOOKING CONFIRMED

{firstName} ({clinicType}) booked for:
{appointmentDate} at {appointmentTime} PT

Prep: review lead notes in GHL
```

#### WA-07: No-Show Alert
```
❌ NO-SHOW: {firstName} missed their {appointmentTime} call.
Auto-reschedule message sent.
```

#### WA-08: Monday Sync Confirmation
```
✅ SIGNED: {firstName} ({clinicType} in {city}) signed design contract!
Monday.com item created. ID: {mondayItemId}
```

#### WA-09: Construction Signed
```
🏗️ CONSTRUCTION SIGNED!

{firstName} ({clinicType}, {city}, {sqft} sqft)
Budget: {budgetRange}

Create JobThread project. All details emailed.
```

#### WA-10: Weekly Report Summary
```
📊 WEEKLY REPORT — Week of {weekStart}

Total leads: {total}
New this week: {newThisWeek}
Booked calls: {bookedCount}
Signed: {signedCount}
Stale leads: {staleCount}

Full report emailed to Dal + Sandy.
```

---

## 9. Google Ads Strategy

### 9.1 Current Problems

- $50 USD/day (~$68 CAD/day) with scattered keywords
- Broad match terms eating budget on irrelevant searches
- Traffic going to messy website (not a conversion-optimized landing page)
- No conversion tracking beyond clicks
- No negative keywords filtering out residential/DIY/job searches

### 9.2 Restructured Account

**Total budget:** $50 USD/day (keep same, just focus it)

```
Account: Medico Construction
│
├── Campaign 1: [Search] High Intent — BC ($35/day)
│   │
│   ├── Ad Group: Healthcare Construction General
│   │   "healthcare clinic construction vancouver" [Exact]
│   │   "medical clinic builder bc" [Exact]
│   │   "healthcare construction company vancouver" [Exact]
│   │   "clinic build out vancouver" [Phrase]
│   │   "medical office construction bc" [Phrase]
│   │   "healthcare facility construction near me" [Phrase]
│   │
│   ├── Ad Group: Dental Construction
│   │   "dental office construction vancouver" [Exact]
│   │   "dental clinic builder" [Exact]
│   │   "build dental practice bc" [Phrase]
│   │   "dental office renovation vancouver" [Phrase]
│   │   "dental clinic design and build" [Phrase]
│   │
│   ├── Ad Group: Optometry Construction
│   │   "optometry clinic construction" [Exact]
│   │   "build optometry practice vancouver" [Phrase]
│   │   "optical store build out bc" [Phrase]
│   │
│   ├── Ad Group: Pharmacy Construction
│   │   "pharmacy construction vancouver" [Exact]
│   │   "pharmacy build out bc" [Phrase]
│   │   "compounding pharmacy construction" [Phrase]
│   │
│   ├── Ad Group: Veterinary Construction
│   │   "veterinary hospital construction" [Exact]
│   │   "vet clinic builder vancouver" [Phrase]
│   │   "animal hospital construction bc" [Phrase]
│   │
│   └── Ad Group: General Clinic Build-Out
│       "clinic build out" [Phrase]
│       "commercial tenant improvement healthcare" [Phrase]
│       "medical office renovation" [Phrase]
│
├── Campaign 2: [Search] High Intent — Alberta ($10/day)
│   │   (Mirror Campaign 1 structure with Alberta/Calgary/Edmonton geo)
│   │
│   ├── Ad Group: Healthcare Construction Alberta
│   │   "healthcare construction calgary" [Exact]
│   │   "medical clinic builder edmonton" [Exact]
│   │   "clinic construction alberta" [Phrase]
│   │
│   ├── Ad Group: Dental — Alberta
│   │   "dental office construction calgary" [Exact]
│   │   "dental clinic builder edmonton" [Phrase]
│   │
│   └── (Mirror remaining ad groups for Alberta)
│
└── Campaign 3: [Search] Brand ($5/day)
    "medico construction" [Exact]
    "team medico" [Exact]
    "medico construction vancouver" [Phrase]
    "medico construction calgary" [Phrase]
```

### 9.3 Negative Keywords (Account-Level)

```
residential, home, house, apartment, condo, townhouse
DIY, how to, tutorial, course, training, certification
free, cheap, budget, discount
jobs, hiring, career, salary, recruitment, internship
India, UK, USA, Australia, international
cleaning, janitorial, maintenance
insurance, malpractice, licensing
```

### 9.4 Ad Copy

**Responsive Search Ad — Healthcare General:**

| Element | Content |
|---------|---------|
| Headline 1 | Healthcare Clinic Construction |
| Headline 2 | 50+ Clinics Built in BC & Alberta |
| Headline 3 | Free Feasibility & Cost Plan |
| Headline 4 | Dental, Optometry, Pharmacy & More |
| Headline 5 | Design to Completion Under One Roof |
| Headline 6 | Specialized Healthcare Builder |
| Headline 7 | Get Your Free Clinic Plan Today |
| Headline 8 | A+ BBB Rating |
| Headline 9 | Serving Vancouver & Calgary |
| Headline 10 | From Concept to Opening Day |
| Headline 11 | Healthcare-Only Construction |
| Headline 12 | No-Obligation Consultation |
| Headline 13 | Permits, Design & Build |
| Headline 14 | Call 604-725-5505 |
| Headline 15 | Western Canada's Clinic Builder |
| Description 1 | Specialized healthcare construction for dental, optometry, pharmacy & veterinary clinics. Design, permits, and build — all under one roof. Get a free cost clarity plan. |
| Description 2 | We've built 50+ healthcare clinics across BC & Alberta. Get a free feasibility & cost plan for your clinic project. No obligation. |
| Description 3 | Planning a healthcare clinic? We only build medical spaces. 50+ completed projects. Free consultation with timeline & cost estimate. |
| Description 4 | From empty shell to opening day. Healthcare-specific design, permits, and construction. Book your free 30-minute consultation today. |

**Responsive Search Ad — Dental Specific:**

| Element | Content |
|---------|---------|
| Headline 1 | Dental Office Construction |
| Headline 2 | 15+ Dental Clinics Built |
| Headline 3 | Free Dental Clinic Feasibility Plan |
| Headline 4 | Vancouver & BC Dental Builders |
| Headline 5 | Operatory Design Specialists |
| Description 1 | Planning a dental practice build-out? We specialize in dental clinic construction — operatory design, plumbing, compliance, permits. Free cost & timeline plan. |
| Description 2 | We've built 15+ dental clinics across Western Canada. From operatory layout to equipment coordination — we handle it all. Free consultation. |

**Ad Extensions:**
- **Sitelinks:** "Our Process" | "Dental Clinics" | "Optometry Clinics" | "View Our Portfolio" | "Book Free Consultation"
- **Callouts:** "50+ Clinics Built" | "Healthcare Only" | "BC & Alberta" | "Free Feasibility Plan" | "Design-Build Firm"
- **Structured Snippets:** Clinic Types: Dental, Optometry, Pharmacy, Veterinary, Medical, Physiotherapy
- **Call Extension:** 604-725-5505 (Rochelle's hours: Mon-Fri 9-6 PT)
- **Location Extension:** 200-2630 Croydon Dr, Surrey, BC

### 9.5 Landing Page

ALL Google Ads traffic goes to the Funnel A landing page (`medicoconstruction.com/free-plan`), NOT the main website. The main website stays as-is for organic/brand traffic but is not the conversion target for paid campaigns.

### 9.6 Conversion Tracking

Set up TWO conversion actions in Google Ads:

| Conversion | Trigger | Value | Count |
|-----------|---------|-------|-------|
| Form Submission | GHL form completion (via GA4 event) | $50 (estimated) | Every |
| Booking | Calendar booking confirmed (via GA4 event) | $200 (estimated) | Every |

Later, add offline conversion import for:
- Design Signed → $5,000 estimated value
- Construction Signed → $25,000+ estimated value

---

## 10. Meta Ads Strategy

### 10.1 Current Problems

- $100 USD/day on old creatives with broad targeting
- Using Facebook native lead forms (low quality, no qualification)
- No lead magnet to capture mid-funnel prospects
- Creative fatigue (same ads running since Sep 2025)

### 10.2 Restructured Campaigns

**Total budget:** $100 USD/day (redistribute)

```
Campaign 1: Lead Magnet — Cold ($60/day)
│
├── Ad Set: Dental Professionals (BC)
│   Targeting: Dentists, dental practice managers, dental hygienists
│   Age: 28-60 | Location: BC
│   Creative: Dental guide lead magnet
│   → Landing: Funnel B (Dental guide page)
│
├── Ad Set: Healthcare Professionals (BC)
│   Targeting: Optometrists, pharmacists, veterinarians, physicians
│   Age: 28-60 | Location: BC
│   Creative: Generic guide lead magnet
│   → Landing: Funnel B (Generic guide page)
│
├── Ad Set: Healthcare Professionals (Alberta)
│   Targeting: Same as above | Location: Alberta
│   Creative: Generic guide lead magnet
│   → Landing: Funnel B (Generic guide page)
│
└── Ad Set: Lookalike (1-3%) — Website Visitors
    Source: Website visitors + form submitters
    Creative: Mix of guides
    → Landing: Funnel B

Campaign 2: Retargeting ($25/day)
│
├── Ad Set: Website Visitors (7-30 days)
│   Creative: Social proof + booking CTA
│   → Landing: Funnel A (direct booking)
│
├── Ad Set: Guide Downloaders (no booking)
│   Creative: Case study + booking CTA
│   → Landing: Funnel A
│
└── Ad Set: Instagram Engagers (30 days)
    Creative: Transformation reel + booking CTA
    → Landing: Funnel A

Campaign 3: Top-of-Funnel Brand ($15/day)
│
└── Ad Set: Broad Healthcare Interest (BC + AB)
    Creative: Transformation reels (boosted organic)
    Objective: Reach / Video Views
    → Feeds retargeting pools
```

### 10.3 Creative Direction

**Lead Magnet Ads (Cold):**
- Format: Static image (guide mockup) OR carousel (chapter previews)
- Primary text: "Planning to build a dental practice? Before you sign a lease or hire a contractor, read this first. We've built 50+ healthcare clinics and put everything you need to know into one free guide."
- Headline: "Free Guide: Building a Dental Practice in BC"
- CTA: Download

**Retargeting Ads:**
- Format: Before/after image OR transformation Reel
- Primary text: "You checked out our site — still thinking about your clinic project? Book a free 30-minute consultation and get a personalized feasibility plan. No obligation."
- Headline: "Get Your Free Clinic Plan"
- CTA: Book Now

**Brand/Awareness Ads:**
- Format: Reels (15-30 sec transformations from Instagram)
- No hard CTA — just brand exposure and feeding retargeting pools

### 10.4 Creative Refresh Schedule

- Week 1-2: Launch with 3 static + 2 video per ad set
- Week 3-4: Review performance, kill underperformers
- Monthly: New creative batch (2 static + 1 video minimum)
- Use Instagram transformation reels as paid creative (repurpose)

---

## 11. Social Media Strategy

### 11.1 Integration with Lead Flow OS

The existing Instagram strategy (`TeamMedico_Instagram_Strategy_Client.md.pdf`) is comprehensive. Here's how it connects to the Lead Flow OS:

| Element | Connection |
|---------|-----------|
| Bio Link | → GHL booking page (`{BOOKING_LINK}`) with UTMs: `utm_source=instagram&utm_medium=organic&utm_campaign=bio_link` |
| DM Keywords | "DESIGN", "COST", "START" → Auto-send booking link via GHL DM automation or ManyChat |
| Story CTAs | "DM us DESIGN for a free consultation" → Triggers DM automation |
| Content Posting | 4x/week via GHL social scheduler or Later/Buffer |
| Paid Boost | Top organic reels → Meta Campaign 3 (brand awareness) |
| Attribution | All bio link clicks tracked via UTMs → GHL contact source |

### 11.2 Content Pillars (from strategy doc)

| Pillar | % of Content | Examples |
|--------|-------------|---------|
| Transformations | 40% | Before/after reveals, project walkthroughs, time-lapses |
| Expertise | 30% | "3 mistakes dentists make", permit tips, cost breakdowns |
| Process | 20% | Behind-the-scenes, team footage, inspections, material selection |
| Proof | 10% | Client testimonials, grand openings, milestone stats |

### 11.3 Posting Schedule

| Day | Content Type |
|-----|-------------|
| Monday | Transformation Reveal (Reel) |
| Tuesday | Educational Tip (Reel or Carousel) |
| Wednesday | Behind-the-Scenes (Reel) |
| Friday | Transformation OR Testimonial (Reel) |

**Times:** 12-1 PM PST and 6-8 PM PST
**Hashtags:** `#healthcareconstruction #clinicdesign #dentalofficedesign #medicoconstruction #vancouverconstruction #calgaryconstruction #clinicbuildout`

### 11.4 Growth Tactics

1. **Location tagging** on every post (project city)
2. **Collaboration** with healthcare equipment suppliers, designers (Horvath Design), real estate agents
3. **Reels from active projects** — get B-roll from current builds
4. **Engage** with healthcare professional communities, dental/optometry associations
5. **User-generated content** — ask completed clients for video testimonials

### 11.5 DM Automation Setup (GHL or ManyChat)

| Keyword | Auto-Response |
|---------|--------------|
| DESIGN | "Hey {name}! Thanks for your interest in building a healthcare clinic. Here's a link to book a free 30-minute consultation with our team: {BOOKING_LINK}. We'll give you a personalized feasibility plan. Talk soon! - Team Medico" |
| COST | "Great question! Clinic costs vary based on type, size, and location. We put together a free guide that breaks it all down: {GUIDE_LINK}. Want a personalized estimate? Book a free call: {BOOKING_LINK}" |
| START | "Awesome — let's get started! Book a free 30-minute consultation here: {BOOKING_LINK}. We'll discuss your vision, space, and timeline. - Team Medico" |

---

## 12. UTM & Tracking Plan

### 12.1 UTM Convention

| Source | utm_source | utm_medium | utm_campaign | utm_content | utm_term |
|--------|-----------|-----------|-------------|------------|---------|
| Google Ads | google | cpc | `medico_google_{intent}_{geo}_{clinictype}` | `{ad_group}` | `{keyword}` |
| Meta Ads | facebook | paid_social | `medico_meta_{funnel}_{audience}_{clinictype}` | `{ad_set}` | `{ad_name}` |
| Instagram (organic) | instagram | organic | bio_link | — | — |
| Email | email | nurture | `{sequence_name}` | `{email_number}` | — |
| Direct/Referral | referral | word_of_mouth | — | — | — |

**Campaign name examples:**
- `medico_google_highintent_bc_dental`
- `medico_google_highintent_alberta_general`
- `medico_meta_leadmagnet_dental_cold`
- `medico_meta_retarget_guidedownloaders`

### 12.2 Tracking Implementation

1. **GHL Forms:** Add hidden fields for all 5 UTM parameters. JavaScript on landing page auto-populates from URL.
2. **GA4:** Install on all landing pages + main website. Configure these events:

| Event Name | Trigger | Parameters |
|-----------|---------|-----------|
| `form_submit` | GHL form completion | clinic_type, funnel, source |
| `guide_download` | Funnel B form completion | clinic_type, guide_name |
| `booking_confirmed` | Calendar booking | clinic_type, source |
| `qualified_lead` | Stage → Discovery Completed | (via n8n Measurement Protocol) |
| `design_signed` | Stage → Signed Design | value (contract amount) |
| `construction_signed` | Stage → Signed Construction | value (contract amount) |

3. **Google Ads:** Import `form_submit` and `booking_confirmed` as conversion actions. Later: offline conversion import for design_signed and construction_signed.
4. **Meta Pixel:** Fire `Lead` on form submit, `Schedule` on booking, `Purchase` on design signed.

### 12.3 UTM JavaScript for Landing Pages

Add this to the landing page `<head>`:

```javascript
<script>
// Capture UTM parameters and populate hidden form fields
(function() {
  const params = new URLSearchParams(window.location.search);
  const utmFields = ['utm_source', 'utm_medium', 'utm_campaign', 'utm_content', 'utm_term'];

  utmFields.forEach(function(field) {
    const value = params.get(field);
    if (value) {
      // Store in sessionStorage for persistence across pages
      sessionStorage.setItem(field, value);
    }
  });

  // On form load, populate hidden fields
  window.addEventListener('load', function() {
    utmFields.forEach(function(field) {
      const value = sessionStorage.getItem(field) || params.get(field) || '';
      const input = document.querySelector('input[name="' + field + '"]');
      if (input) input.value = value;
    });
  });
})();
</script>
```

---

## 13. Monday.com Integration

### 13.1 Sync Rules

- **Direction:** One-way, GHL → Monday.com
- **Trigger:** Opportunity moves to "Signed — Design" stage
- **Board:** "Medico CRM & Pre-Construction" (existing board)
- **NO sync before qualification** — Monday is for ops, not lead management

### 13.2 Column Mapping

| Monday Column | Type | GHL Source |
|--------------|------|-----------|
| Item Name | Text | `{firstName} {lastName} - {clinicType}` |
| Status | Status | "Design" (auto-set) |
| Clinic Type | Dropdown | `opportunity.clinic_type` |
| Location | Text | `opportunity.location_city`, `opportunity.province` |
| SQFT | Number | `opportunity.sqft` |
| Designer | Text | "TBD" (default, updated manually) |
| Engineer | Text | "TBD" (default, updated manually) |
| Budget Range | Dropdown | `opportunity.budget_range` |
| Lease Status | Dropdown | `opportunity.lease_status` |
| Timeline | Dropdown | `opportunity.timeline` |
| Email | Email | `contact.email` |
| Phone | Phone | `contact.phone` |
| Lead Date | Date | `opportunity.createdAt` |
| Source | Text | `opportunity.lead_source` |
| GHL Contact ID | Text | `contact.id` (hidden column) |
| GHL Opportunity ID | Text | `opportunity.id` (hidden column) |
| Notes | Long Text | `opportunity.notes` + discovery notes |

### 13.3 Monday.com API Setup

1. Get API token: Monday.com → Profile → Admin → API
2. Get Board ID: Open board URL → extract number after `/boards/`
3. Add both to n8n environment variables (`MONDAY_API_KEY`, `MONDAY_BOARD_ID`)

### 13.4 GraphQL Mutation (used in M06)

```graphql
mutation {
  create_item (
    board_id: {BOARD_ID},
    item_name: "{firstName} {lastName} - {clinicType}",
    column_values: "{
      \"status\": {\"label\": \"Design\"},
      \"text\": \"{clinicType}\",
      \"text0\": \"{city}, {province}\",
      \"numbers\": {sqft},
      \"email\": {\"email\": \"{email}\", \"text\": \"{email}\"},
      \"phone\": {\"phone\": \"{phone}\", \"countryShortName\": \"CA\"},
      \"date\": {\"date\": \"{today}\"},
      \"long_text\": \"GHL Contact: {contactId}. Source: {funnel}. Budget: {budgetRange}. Timeline: {timeline}. Notes: {notes}\"
    }"
  ) {
    id
  }
}
```

> **Note:** Column IDs (`text`, `text0`, `numbers`, etc.) must be verified against the actual Monday board. Open the board → click a column → check column ID in the settings.

---

## 14. JobThread Integration

### 14.1 Sync Rules

- **Direction:** One-way, GHL → JobThread
- **Trigger:** Opportunity moves to "Signed — Construction" stage
- **NO sync before "Won"** — JobThread is for active construction projects only

### 14.2 Field Mapping

| JobThread Field | GHL Source |
|----------------|-----------|
| Project Name | `{firstName} {lastName} - {clinicType} - {city}` |
| Client Name | `contact.first_name + contact.last_name` |
| Client Email | `contact.email` |
| Client Phone | `contact.phone` |
| Project Type | `opportunity.clinic_type` |
| Location | `opportunity.location_city`, `opportunity.province` |
| Square Footage | `opportunity.sqft` |
| Budget | `opportunity.monetary_value` |
| Designer | `opportunity.designer` |
| Engineer | `opportunity.engineer` |
| GHL Reference | `opportunity.id` |
| Monday Item ID | `opportunity.monday_item_id` |

### 14.3 Implementation

**If JobThread has an API:**
- M07 workflow makes HTTP POST to create project
- Update GHL opportunity with `jobthread_project_id`

**If JobThread does NOT have an API (likely):**
- M07 sends a formatted email to Dal + Rochelle with ALL project details
- M07 sends WhatsApp alert to Dal: "CONSTRUCTION SIGNED — create JobThread project"
- Include a pre-formatted project template in the email for easy copy-paste

---

## 15. Mac Mini Offline Marketing

The always-on Mac Mini at Medico's office can run automated scripts for:

### 15.1 Nightly Data Backup

```bash
# Cron: 0 3 * * * (3AM PT daily)
# Script: /Users/admin/medico-scripts/backup-ghl.sh

#!/bin/bash
DATE=$(date +%Y-%m-%d)
BACKUP_DIR="/Users/admin/medico-backups/$DATE"
mkdir -p "$BACKUP_DIR"

# Export contacts
curl -s "https://services.leadconnectorhq.com/contacts/" \
  -H "Authorization: Bearer $MEDICO_GHL_API_KEY" \
  -H "Version: 2021-07-28" \
  > "$BACKUP_DIR/contacts.json"

# Export opportunities
curl -s "https://services.leadconnectorhq.com/opportunities/search?pipeline_id=$MEDICO_GHL_PIPELINE_ID&location_id=$MEDICO_GHL_LOCATION_ID" \
  -H "Authorization: Bearer $MEDICO_GHL_API_KEY" \
  -H "Version: 2021-07-28" \
  > "$BACKUP_DIR/opportunities.json"

# Keep 30 days of backups
find /Users/admin/medico-backups -maxdepth 1 -type d -mtime +30 -exec rm -rf {} \;
```

### 15.2 Lead Scoring Script

```python
# Cron: 0 * * * * (every hour)
# Script: /Users/admin/medico-scripts/lead-scorer.py

import requests, json, os

API_KEY = os.environ['MEDICO_GHL_API_KEY']
HEADERS = {'Authorization': f'Bearer {API_KEY}', 'Version': '2021-07-28'}

# Score matrix
CLINIC_SCORES = {'Dental': 10, 'Optometry': 9, 'Pharmacy': 8, 'Veterinary': 8,
                 'Medical': 7, 'Physiotherapy': 6, 'Medispa': 5, 'Other': 4}
TIMELINE_SCORES = {'0-3 months': 10, '3-6 months': 7, '6-12 months': 4, '12+ months': 2}
LEASE_SCORES = {'Secured': 10, 'Negotiating': 7, 'Looking': 4, 'Owned': 10, 'Unknown': 2}
SQFT_SCORES = lambda s: 10 if s > 2000 else 7 if s > 1000 else 4 if s > 500 else 2

def score_lead(contact):
    score = 0
    score += CLINIC_SCORES.get(contact.get('clinic_type', ''), 4)
    score += TIMELINE_SCORES.get(contact.get('timeline', ''), 2)
    score += LEASE_SCORES.get(contact.get('lease_status', ''), 2)
    sqft = int(contact.get('sqft', 0) or 0)
    score += SQFT_SCORES(sqft)
    return score  # Max 40

# Fetch and score new leads, update GHL, alert if score > 30
```

### 15.3 Creative Production Pipeline

Use Puppeteer to screenshot ad templates at correct dimensions:

```bash
# Run when new project photos are added
# Script: /Users/admin/medico-scripts/generate-creatives.sh

node /Users/admin/medico-scripts/screenshot-ads.js \
  --template "transformation-before-after" \
  --before "/path/to/before.jpg" \
  --after "/path/to/after.jpg" \
  --clinic-type "Dental" \
  --city "Vancouver" \
  --output "/Users/admin/medico-creatives/"
```

Output sizes: 1080x1080 (feed), 1080x1350 (portrait), 1080x1920 (story)

### 15.4 Content Scheduling Prep

```python
# Cron: 0 18 * * * (6PM PT daily)
# Reads tomorrow's content from Google Sheet
# Resizes images using Pillow
# Sends WhatsApp preview to Rochelle
```

---

## 16. Weekly Reporting

### 16.1 Report Structure

The M08 workflow generates this report every Friday at 4PM PT:

**Subject:** Medico Weekly Lead Report — Week of {weekStart}

**Section 1: Pipeline Summary**

| Stage | Count | Change vs Last Week |
|-------|-------|-------------------|
| New Lead | X | +Y |
| Contacted | X | +Y |
| Discovery Scheduled | X | +Y |
| Discovery Completed | X | +Y |
| Design Proposal Sent | X | +Y |
| Signed — Design | X | +Y |
| Construction Proposal Sent | X | +Y |
| Signed — Construction | X | +Y |
| Closed Lost | X | +Y |

**Section 2: This Week's Activity**

| Metric | Value |
|--------|-------|
| New leads this week | X |
| Leads contacted | X |
| Calls booked | X |
| Calls completed | X |
| Proposals sent | X |
| Deals signed | X |

**Section 3: By Source**

| Source | Leads | % of Total |
|--------|-------|-----------|
| Google Ads | X | X% |
| Meta Ads | X | X% |
| Instagram | X | X% |
| Organic | X | X% |
| Referral | X | X% |

**Section 4: By Clinic Type**

| Clinic Type | Leads | Signed |
|------------|-------|--------|
| Dental | X | X |
| Optometry | X | X |
| Pharmacy | X | X |
| Veterinary | X | X |
| Medical | X | X |
| Other | X | X |

**Section 5: Stale Leads (Attention Required)**

| Name | Stage | Days Since Last Update | Phone |
|------|-------|----------------------|-------|
| {name} | {stage} | {days} | {phone} |

**Section 6: What Happened / Why / What to Do Next**

(Generated by code node — template):
```
WHAT HAPPENED:
- {newThisWeek} new leads this week ({topSource} drove {topSourcePct}%)
- {bookedCount} discovery calls booked, {completedCount} completed
- {staleCount} leads have been stale for 7+ days

WHY:
- {analysis based on data — e.g., "Google Ads driving higher quality
  but Meta volume is 3x higher"}

WHAT TO DO NEXT:
- [ ] Follow up on {staleCount} stale leads
- [ ] Review {clinicType} targeting — {insight}
- [ ] {action item based on data}
```

---

## 17. Acceptance Tests

### Test 1: Form → Instant Response (Business Hours)

**Setup:** Submit Form A on a weekday between 9AM-6PM PT

| # | Check | Expected | Pass? |
|---|-------|----------|-------|
| 1 | GHL contact created | All fields populated | [ ] |
| 2 | GHL opportunity created | "New Lead" stage | [ ] |
| 3 | Tags applied | clinic-{type}, source-{source}, funnel-{funnel} | [ ] |
| 4 | SMS received | Business hours message within 60s | [ ] |
| 5 | Email received | Welcome email with clinic-type personalization | [ ] |
| 6 | WhatsApp to Rochelle | "NEW LEAD" alert within 60s | [ ] |
| 7 | No after-hours tag | `after-hours-lead` NOT applied | [ ] |

### Test 2: Speed-to-Lead Escalation

**Setup:** Submit form during business hours, do NOT move from "New Lead"

| # | Check | Expected | Pass? |
|---|-------|----------|-------|
| 1 | T+10min WhatsApp | "URGENT" message to Rochelle | [ ] |
| 2 | T+30min WhatsApp | "ESCALATION" to Dal + "FINAL" to Rochelle | [ ] |
| 3 | No false escalation | If stage moved before 10min, no alert fires | [ ] |

### Test 3: After-Hours Handling

**Setup:** Submit Form A on Saturday or after 6PM PT

| # | Check | Expected | Pass? |
|---|-------|----------|-------|
| 1 | SMS received | After-hours message + booking link | [ ] |
| 2 | Email received | After-hours acknowledgement | [ ] |
| 3 | WhatsApp | `[AFTER HOURS]` prefix on alert | [ ] |
| 4 | Tag applied | `after-hours-lead` | [ ] |
| 5 | No escalation | No 10min/30min pings fire | [ ] |
| 6 | Morning brief | Next business day 9AM, Rochelle gets list | [ ] |

### Test 4: Booking + Reminders

**Setup:** Book test appointment for next business day 2PM PT

| # | Check | Expected | Pass? |
|---|-------|----------|-------|
| 1 | Stage update | Opportunity moves to "Discovery Scheduled" | [ ] |
| 2 | Confirmation email | Agenda + what to prepare | [ ] |
| 3 | WhatsApp to Rochelle | "BOOKING CONFIRMED" alert | [ ] |
| 4 | 24h reminder | Email sent day before | [ ] |
| 5 | 1h reminder | SMS sent 1 hour before | [ ] |

### Test 5: No-Show Handling

**Setup:** Let appointment time pass without stage update

| # | Check | Expected | Pass? |
|---|-------|----------|-------|
| 1 | T+30min SMS | Reschedule link sent | [ ] |
| 2 | WhatsApp | "NO-SHOW" alert to Rochelle | [ ] |
| 3 | T+24h SMS | Second reschedule if still no booking | [ ] |

### Test 6: Nurture Sequence

**Setup:** Submit form, do NOT book, wait 5 days

| # | Check | Expected | Pass? |
|---|-------|----------|-------|
| 1 | Day 1 email | Educational, clinic-type specific | [ ] |
| 2 | Day 2 SMS | Rochelle personal outreach | [ ] |
| 3 | Day 3 email | Case study | [ ] |
| 4 | Day 4 SMS | Stat + booking link | [ ] |
| 5 | Day 5 email | Breakup email | [ ] |
| 6 | Tag applied | `medico-nurture` after Day 5 | [ ] |
| 7 | Sequence stops | No Day 6 message | [ ] |

### Test 7: Funnel B (Lead Magnet)

**Setup:** Submit Form B with clinic type = Dental

| # | Check | Expected | Pass? |
|---|-------|----------|-------|
| 1 | PDF email | Dental guide delivered | [ ] |
| 2 | Different SMS | Acknowledges guide download | [ ] |
| 3 | WhatsApp alert | Fires with lead details | [ ] |
| 4 | Thank-you page | Booking CTA works | [ ] |

### Test 8: Monday.com Sync

**Setup:** Move test opportunity to "Signed — Design"

| # | Check | Expected | Pass? |
|---|-------|----------|-------|
| 1 | Monday item created | In correct board/group | [ ] |
| 2 | Fields mapped | Name, type, location, sqft, contact info | [ ] |
| 3 | GHL updated | `monday_item_id` populated | [ ] |
| 4 | WhatsApp | Confirmation to Rochelle | [ ] |

### Test 9: UTM Tracking

**Setup:** Click Google ad with full UTMs

| # | Check | Expected | Pass? |
|---|-------|----------|-------|
| 1 | Landing page | UTMs in URL | [ ] |
| 2 | Form hidden fields | UTMs captured | [ ] |
| 3 | GHL contact | Source fields populated | [ ] |
| 4 | Opportunity | `lead_source_detail` = campaign name | [ ] |

### Test 10: Weekly Report

**Setup:** Trigger M08 manually or wait for Friday 4PM PT

| # | Check | Expected | Pass? |
|---|-------|----------|-------|
| 1 | Email received | Correct pipeline counts | [ ] |
| 2 | Source breakdown | Accurate | [ ] |
| 3 | Stale leads | Correctly identified (>7 days) | [ ] |
| 4 | WhatsApp summary | Sent to Dal | [ ] |

### Test 11: End-to-End Journey

**Setup:** Walk one test lead through all stages

| # | Stage | Check | Pass? |
|---|-------|-------|-------|
| 1 | Form submit | Instant response fires | [ ] |
| 2 | Contact made | Stage → Contacted | [ ] |
| 3 | Book call | Stage → Discovery Scheduled, reminders start | [ ] |
| 4 | Call done | Stage → Discovery Completed | [ ] |
| 5 | Proposal sent | Stage → Design Proposal Sent | [ ] |
| 6 | Design signed | Stage → Signed Design, Monday sync fires | [ ] |
| 7 | Construction proposed | Stage → Construction Proposal Sent | [ ] |
| 8 | Construction signed | Stage → Signed Construction, JobThread fires | [ ] |
| 9 | No duplicates | No double messages at any stage | [ ] |
| 10 | Tags correct | All cumulative tags present | [ ] |

---

## 18. Implementation Timeline

| Week | Phase | Tasks | Owner |
|------|-------|-------|-------|
| **1** | Foundation | Create GHL sub-account, pipeline, 24 custom fields, tags, calendar, Form A + B | Sandy |
| | | Set up n8n environment variables (14 vars) | Sandy |
| | | Build + test M01 (Instant Response) — most critical workflow | Sandy |
| | | Run Test 1 (form → instant response) | Sandy + Rochelle |
| **2** | Core Automation | Build M02 (Speed-to-Lead), M03 (After-Hours Morning), M04 (Booking Reminders) | Sandy |
| | | Build Funnel A landing page (Google high-intent) | Designer + Sandy |
| | | Install GA4 + Google Ads conversion tracking + Meta Pixel | Sandy |
| | | Run Tests 2-5 | Sandy + Rochelle |
| **3** | Nurture + Funnels | Build M05 (Nurture Sequence — 5-touch) | Sandy |
| | | Create lead magnet PDFs (Dental + Generic guides) | Designer + Sandy |
| | | Build Funnel B landing pages (Meta lead magnet) | Designer + Sandy |
| | | Load all email/SMS templates into n8n workflows | Sandy |
| | | Run Tests 6-7 | Sandy + Rochelle |
| **4** | Ads + Sync | Restructure Google Ads account (3 campaigns, 12+ ad groups) | Performance Marketer |
| | | Launch Meta Ads with new creatives → Funnel B | Performance Marketer |
| | | Build M06 (Monday.com sync) + M07 (JobThread sync) + M08 (Weekly Report) | Sandy |
| | | Run Tests 8-10 | Sandy |
| **5** | Polish + Go Live | Run Test 11 (full end-to-end journey) | Sandy + Rochelle |
| | | Fix any issues discovered in testing | Sandy |
| | | Set up Mac Mini scripts (backup, scoring, creative) | Sandy |
| | | Update Instagram bio link + DM automation | Social Media |
| | | Go live with real traffic | All |
| | | Monitor first week of real leads | Sandy + Rochelle |

---

## 19. Assumptions & Prerequisites

### Must Verify Before Build

| # | Assumption | Action Required | Status |
|---|-----------|----------------|--------|
| 1 | GHL agency access | Sandy can create sub-accounts | [ ] Verify |
| 2 | Monday.com API token | Get from Dal | [ ] Get |
| 3 | Monday.com board ID | Get from Dal's Monday URL | [ ] Get |
| 4 | JobThread API | Check if API exists | [ ] Research |
| 5 | Rochelle's phone number | Need for WhatsApp alerts | [ ] Get |
| 6 | Rochelle's email | Need for GHL user account | [ ] Get |
| 7 | medicoconstruction.com DNS | Need access for DKIM/SPF/DMARC | [ ] Get from Dal |
| 8 | Canadian phone number | Provision via LC Phone in GHL | [ ] Setup |
| 9 | WhatsApp Business in GHL | Enable WhatsApp integration | [ ] Setup |
| 10 | Google Ads account access | Need to restructure campaigns | [ ] Verify |
| 11 | Meta Ads account access | Need to create new campaigns | [ ] Verify |
| 12 | Instagram @team.medico | Need posting access for DM automation | [ ] Verify |

### Dependencies

- M02 depends on M01 (chained workflow)
- M05 depends on M01 (nurture starts after instant response)
- M06 depends on Monday.com API access (#2, #3)
- M07 depends on JobThread API research (#4)
- Funnel A depends on GHL calendar (#8)
- Google Ads depends on Funnel A landing page
- Meta Ads depends on Funnel B landing page + lead magnet PDFs

---

## Appendix A: File Locations

| File | Path |
|------|------|
| This document | `/Users/sandy/Downloads/Claude Code/client-data/medico-lead-flow-os.md` |
| n8n workflow JSONs | `/Users/sandy/Downloads/Claude Code/n8n-workflows/medico-automations/` |
| Medico client data | `/Users/sandy/Downloads/Clients/Medico/` |
| Instagram strategy | `/Users/sandy/Downloads/Clients/Medico/TeamMedico_Instagram_Strategy_Client.md.pdf` |
| Regional analysis | `/Users/sandy/Downloads/Clients/Medico/Medico Construction – In-Depth Regional Analysis.pdf` |
| Ad performance (Q4 2025) | `/Users/sandy/Downloads/Clients/Medico/Medico-Oct-1-2025-to-Dec-31-2025.csv` |
| Existing GHL patterns | `/Users/sandy/.claude/projects/-Users-sandy/memory/ghl-setup.md` |
| Email template patterns | `/Users/sandy/Downloads/Claude Code/guides/ghl-email-template-content.md` |

---

## Appendix B: Pre-Built n8n Workflow Summary

All 8 workflows are production-ready JSON files. Import them into n8n, add env vars, and activate.

| Workflow | File | Trigger | Key Nodes | Status |
|----------|------|---------|-----------|--------|
| M01: Instant Response | `M01-instant-response.json` | Webhook: `medico-new-lead` | Extract → Business Hours Check → SMS/Email (2 branches) → WhatsApp → Tags | Built |
| M02: Speed-to-Lead | `M02-speed-to-lead.json` | Webhook: `medico-speed-to-lead` | Wait 10min → Check Stage → WhatsApp Rochelle → Wait 20min → Escalate Dal | Built |
| M03: After-Hours Brief | `M03-after-hours-morning.json` | Cron: Mon-Fri 9AM PT (`0 17 * * 1-5` UTC) | Fetch tagged contacts → Filter New Lead stage → Format list → WhatsApp Rochelle | Built |
| M04: Booking Reminders | `M04-booking-reminders.json` | Webhook: `medico-appointment-booked` | Stage move → Confirm email → 24h wait → Reminder → 1h wait → SMS → No-show check | Built |
| M05: Nurture Sequence | `M05-nurture-sequence.json` | Cron: Mon-Fri 10AM PT (`0 18 * * 1-5` UTC) | Fetch eligible → Filter → Switch (Day 1-5) → Send message → Update stage | Built |
| M06: Monday Sync | `M06-monday-sync.json` | Webhook: `medico-signed-design` | Extract → Monday GraphQL create_item → Extract ID → Update GHL → WhatsApp | Built |
| M07: JobThread Sync | `M07-jobthread-sync.json` | Webhook: `medico-signed-construction` | Extract → Format HTML table → Email Dal+Rochelle → WhatsApp Dal → Tag | Built |
| M08: Weekly Report | `M08-weekly-report.json` | Cron: Friday 4PM PT (`0 0 * * 6` UTC) | Fetch opps → Stats code → HTML report → Email → WhatsApp summary | Built |

### Workflow Chaining

M01 fires first on every new lead. M02 should be triggered by M01 for business-hours leads only. Two options:

**Option A (Recommended):** Add a final HTTP Request node in M01's business-hours branch that POSTs to M02's webhook URL with the contact data. This chains the workflows.

**Option B:** Use a GHL workflow automation that fires M02's webhook when an opportunity enters "New Lead" stage AND has `after_hours = No`.

### Placeholder Variables in Workflows

These placeholders need replacing with actual values after GHL UI setup:

| Placeholder | Appears In | Replace With |
|-------------|-----------|-------------|
| `MEDICO_DISCOVERY_SCHEDULED_STAGE_ID` | M04, M03 | Actual stage ID from GHL |
| `MEDICO_NEW_LEAD_STAGE_ID` | M02, M03, M05 | Actual stage ID from GHL |
| `MEDICO_CONTACTED_STAGE_ID` | M05 | Actual stage ID from GHL |
| `{{BOOKING_LINK}}` | M01, M04, M05 | Actual GHL calendar URL |

---

## Appendix C: Quick-Start Checklist

The fastest path to getting the first lead through the system:

- [ ] **Day 1:** Create GHL sub-account + pipeline + custom fields (manual, ~45 min)
- [ ] **Day 1:** Create GHL calendar + forms (manual, ~30 min)
- [ ] **Day 1:** Note all IDs (pipeline, stages, location)
- [ ] **Day 2:** Add n8n env vars (14 variables, ~10 min)
- [ ] **Day 2:** Import M01 JSON into n8n, replace placeholders, activate (~15 min)
- [ ] **Day 2:** Configure GHL webhook → M01's n8n URL (~5 min)
- [ ] **Day 2:** Test with real form submission (~5 min)
- [ ] **Day 3:** Import M02-M04, configure webhooks, test each
- [ ] **Day 4:** Import M05-M08, configure schedules, test each
- [ ] **Day 5:** Build Funnel A landing page, point Google Ads to it
- [ ] **Day 5:** Run full end-to-end test (Test 11)

**First real lead can be flowing through the system by Day 2.**

---

*End of Medico Lead Flow OS — Master Implementation Guide v1.1*
