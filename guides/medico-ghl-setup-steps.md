# Medico Lead Flow OS — GHL Setup Steps

> Complete step-by-step guide for manual GHL configuration.
> Follow each section in order. Check off as you go.

---

## Pre-Setup: Contact IDs (Already Created via API)

| Person | Contact ID | Tags |
|--------|-----------|------|
| **Dal Riar** (Owner) | `HjYec8lft66lTRzkngqm` | medico-team, medico-owner, source-referral |
| **Rochelle** (Sales Rep) | `tLMAQjezCOhb2KBDn8xg` | medico-team, medico-sales-rep |

---

## Step 1: Create Pipeline — "Medico — Sales"

**Location:** Settings → Pipelines → Create Pipeline

| Field | Value |
|-------|-------|
| Pipeline Name | `Medico — Sales` |

### Stages (create in this exact order):

| # | Stage Name | Color (suggested) |
|---|-----------|-------------------|
| 1 | New Lead | Blue |
| 2 | Contacted | Light Blue |
| 3 | Discovery Scheduled | Yellow |
| 4 | Discovery Completed | Orange |
| 5 | Design Proposal Sent | Purple |
| 6 | Signed — Design | Green |
| 7 | Construction Proposal Sent | Purple |
| 8 | Signed — Construction | Dark Green |
| 9 | Closed Lost | Red |

**After creating:** Note the Pipeline ID and each Stage ID from the URL/API. You'll need these for n8n env vars.

**To get IDs:** After saving, go to Opportunities → select the pipeline → the URL will contain the pipeline_id. Or use the API: `GET /opportunities/pipelines?locationId=DSK3kgZgwWoIRnAYf9uC`

---

## Step 2: Create Custom Fields — Opportunity (18 fields)

**Location:** Settings → Custom Fields → Opportunity

Create each field in this order:

| # | Field Name | Field Key | Type | Options (if dropdown) |
|---|-----------|-----------|------|----------------------|
| 1 | Clinic Type | `clinic_type` | Dropdown | Dental, Optometry, Pharmacy, Veterinary, Physio, Medical, Naturopathy, Medispa, Other |
| 2 | Location City | `location_city` | Text | — |
| 3 | Province | `province` | Dropdown | BC, Alberta |
| 4 | Square Footage | `sqft` | Number | — |
| 5 | Lease Status | `lease_status` | Dropdown | Secured, Negotiating, Looking, Owned |
| 6 | Timeline | `timeline` | Dropdown | 0-3 months, 3-6 months, 6-12 months, 12+ months |
| 7 | Budget Range | `budget_range` | Text | — |
| 8 | Lead Source | `lead_source` | Dropdown | Google Ads, Meta Ads, Instagram, Organic, Referral, Website |
| 9 | Lead Source Detail | `lead_source_detail` | Text | — |
| 10 | Funnel | `funnel` | Dropdown | A-Google, B-Meta, Organic, Referral |
| 11 | Designer | `designer` | Text | — |
| 12 | Engineer | `engineer` | Text | — |
| 13 | Design Proposal Link | `design_proposal_link` | Text | — |
| 14 | Construction Proposal Link | `construction_proposal_link` | Text | — |
| 15 | Monday Item ID | `monday_item_id` | Text | — |
| 16 | JobThread Project ID | `jobthread_project_id` | Text | — |
| 17 | After Hours | `after_hours` | Dropdown | Yes, No |
| 18 | Speed to Lead | `speed_to_lead` | Dropdown | Yes, No, After Hours |

---

## Step 3: Create Custom Fields — Contact (6 fields)

**Location:** Settings → Custom Fields → Contact

| # | Field Name | Field Key | Type | Options (if dropdown) |
|---|-----------|-----------|------|----------------------|
| 1 | Clinic Type | `clinic_type` | Dropdown | Dental, Optometry, Pharmacy, Veterinary, Physio, Medical, Naturopathy, Medispa, Other |
| 2 | Province | `province` | Dropdown | BC, Alberta |
| 3 | Lead Magnet Downloaded | `lead_magnet_downloaded` | Dropdown | Yes, No |
| 4 | Booking Status | `booking_status` | Dropdown | Not Booked, Booked, Completed, No-Show, Rescheduled |
| 5 | Nurture Stage | `nurture_stage` | Dropdown | Day 1, Day 2, Day 3, Day 4, Day 5, Completed, Opted Out |
| 6 | DNC | `dnc` | Dropdown | Yes, No |

---

## Step 4: Create Tags

**Location:** Contacts → Tags (or create on-the-fly when tagging)

### Temperature Tags
- `medico-hot`
- `medico-warm`
- `medico-cool`

### Clinic Type Tags
- `clinic-dental`
- `clinic-optometry`
- `clinic-pharmacy`
- `clinic-veterinary`
- `clinic-physio`
- `clinic-medical`
- `clinic-naturopathy`
- `clinic-medispa`

### Source Tags
- `source-google`
- `source-meta`
- `source-instagram`
- `source-organic`
- `source-referral`

### Status Tags
- `after-hours-lead`
- `medico-no-show`
- `medico-nurture`
- `medico-signed-design`
- `medico-signed-construction`
- `medico-funnel-a`
- `medico-funnel-b`

---

## Step 5: Create Calendar — "Free Clinic Design Consultation"

**Location:** Settings → Calendars → Create Calendar

| Field | Value |
|-------|-------|
| Calendar Name | Free Clinic Design Consultation |
| Duration | 30 minutes |
| Buffer Before | 15 minutes |
| Buffer After | 15 minutes |
| Available Days | Monday - Friday |
| Available Hours | 9:00 AM - 5:30 PM PT |
| Timezone | America/Vancouver |
| Meeting Location | Google Meet (auto-generate link) |
| Assigned To | Rochelle (primary), Dal (backup) |
| Confirmation | Send confirmation email on booking |

---

## Step 6: Create Forms

### Form A — Google High Intent (Funnel A)

**Location:** Sites → Forms → Create Form

| Field | Type | Required | Placeholder |
|-------|------|----------|-------------|
| First Name | Text | Yes | Your first name |
| Last Name | Text | Yes | Your last name |
| Email | Email | Yes | your@email.com |
| Phone | Phone | Yes | +1 (604) 000-0000 |
| Clinic Type | Dropdown | Yes | Select your clinic type |
| City | Text | Yes | e.g., Vancouver |
| Province | Dropdown | Yes | BC / Alberta |
| Square Footage | Number | No | Estimated sqft |
| Lease Status | Dropdown | No | Select lease status |
| Timeline | Dropdown | No | When do you want to start? |
| Notes | Text Area | No | Anything else we should know? |

**Hidden fields (for UTM tracking):**
- `utm_source`
- `utm_medium`
- `utm_campaign`
- `utm_content`
- `utm_term`

**Submit button text:** "Get My Free Clinic Plan"
**Thank you page:** Redirect to calendar booking page

### Form B — Meta Lead Magnet (Funnel B)

| Field | Type | Required | Placeholder |
|-------|------|----------|-------------|
| First Name | Text | Yes | Your first name |
| Email | Email | Yes | your@email.com |
| Phone | Phone | Yes | +1 (604) 000-0000 |
| Clinic Type | Dropdown | Yes | Select your clinic type |
| Province | Dropdown | Yes | BC / Alberta |

**Submit button text:** "Download Free Guide"
**Thank you page:** Redirect to PDF download + calendar CTA

---

## Step 7: Configure Webhooks

**Location:** Settings → Webhooks (or Automation → Workflows → Triggers)

You need webhooks that fire on these events and POST to your n8n webhook URLs:

| Webhook Event | n8n URL (after import) | Purpose |
|--------------|----------------------|---------|
| Form Submission (Form A or B) | `https://YOUR-N8N.com/webhook/medico-new-lead` | M01: Instant Response |
| Contact Updated (stage → New Lead, still there after trigger) | Chained from M01 | M02: Speed-to-Lead |
| Calendar Booking | `https://YOUR-N8N.com/webhook/medico-appointment-booked` | M04: Booking Reminders |
| Pipeline Stage Change → "Signed — Design" | `https://YOUR-N8N.com/webhook/medico-signed-design` | M06: Monday.com Sync |
| Pipeline Stage Change → "Signed — Construction" | `https://YOUR-N8N.com/webhook/medico-signed-construction` | M07: JobThread Sync |

**Note:** M03 (After-Hours Morning Brief), M05 (Nurture), and M08 (Weekly Report) use cron/schedule triggers in n8n — no GHL webhook needed.

---

## Step 8: n8n Environment Variables

After creating the pipeline in GHL, configure these env vars in n8n (Settings → Variables):

```
MEDICO_GHL_API_KEY          = [Your GHL API key for this location]
MEDICO_GHL_LOCATION_ID      = DSK3kgZgwWoIRnAYf9uC
MEDICO_GHL_PIPELINE_ID      = [Pipeline ID from Step 1]

# Stage IDs (get from API after pipeline creation)
MEDICO_STAGE_NEW_LEAD       = [Stage ID]
MEDICO_STAGE_CONTACTED      = [Stage ID]
MEDICO_STAGE_DISCOVERY_SCHED = [Stage ID]
MEDICO_STAGE_DISCOVERY_DONE  = [Stage ID]
MEDICO_STAGE_DESIGN_PROPOSAL = [Stage ID]
MEDICO_STAGE_SIGNED_DESIGN   = [Stage ID]
MEDICO_STAGE_CONSTR_PROPOSAL = [Stage ID]
MEDICO_STAGE_SIGNED_CONSTR   = [Stage ID]
MEDICO_STAGE_CLOSED_LOST     = [Stage ID]

# Contact IDs for notifications
MEDICO_DAL_CONTACT_ID       = HjYec8lft66lTRzkngqm
MEDICO_ROCHELLE_CONTACT_ID  = tLMAQjezCOhb2KBDn8xg

# Email config
MEDICO_FROM_EMAIL           = hello@medicoconstruction.com
MEDICO_SANDY_EMAIL          = sandy@zippyscale.com
MEDICO_ROCHELLE_EMAIL       = [Rochelle's email - TBD]

# Monday.com
MONDAY_API_KEY              = [Dal's Monday.com API token - TBD]
MONDAY_BOARD_ID             = [Monday board ID - TBD]

# Calendar
MEDICO_CALENDAR_LINK        = [GHL calendar booking link from Step 5]
```

---

## Step 9: Import n8n Workflows

All 8 workflow JSON files are ready at:
`/Users/sandy/Downloads/Claude Code/n8n-workflows/medico-automations/`

| File | Workflow | Trigger Type |
|------|---------|-------------|
| `M01-instant-response.json` | Instant Response (0-1 min) | Webhook |
| `M02-speed-to-lead.json` | Speed-to-Lead Escalation | Webhook |
| `M03-after-hours-morning.json` | After-Hours Morning Brief | Cron (Mon-Fri 9AM PT) |
| `M04-booking-reminders.json` | Booking + No-Show | Webhook |
| `M05-nurture-sequence.json` | 5-Day Nurture | Cron (Mon-Fri 10AM PT) |
| `M06-monday-sync.json` | Signed Design → Monday.com | Webhook |
| `M07-jobthread-sync.json` | Signed Construction → JobThread | Webhook |
| `M08-weekly-report.json` | Weekly Lead Report | Cron (Fri 4PM PT) |

**Import steps:**
1. Open n8n → Workflows → Import from File
2. Select each JSON file
3. After import: update any hardcoded env var references
4. Set each workflow to **Active** (toggle on)
5. Copy the webhook URLs for M01, M04, M06, M07 and paste into GHL webhook config (Step 7)

---

## Step 10: Verification Checklist

After completing all steps, verify:

- [ ] Pipeline "Medico — Sales" visible with 9 stages
- [ ] All 18 opportunity custom fields created
- [ ] All 6 contact custom fields created
- [ ] Dal contact exists: `HjYec8lft66lTRzkngqm`
- [ ] Rochelle contact exists: `tLMAQjezCOhb2KBDn8xg`
- [ ] Calendar "Free Clinic Design Consultation" active
- [ ] Form A (High Intent) created with all fields
- [ ] Form B (Lead Magnet) created with all fields
- [ ] All 8 n8n workflows imported and active
- [ ] n8n env vars configured with correct IDs
- [ ] GHL webhooks pointing to n8n webhook URLs
- [ ] Test: Submit Form A → verify SMS + email + WhatsApp fire within 60 seconds

---

## Quick Reference: API Endpoints Used by n8n

| Action | Method | Endpoint |
|--------|--------|----------|
| Send SMS/Email/WhatsApp | POST | `/conversations/messages` |
| Search opportunities by stage | GET | `/opportunities/search?pipeline_id=X&pipeline_stage_id=Y` |
| Update opportunity stage | PUT | `/opportunities/{id}` |
| Add tags to contact | POST | `/contacts/{contactId}/tags` |
| Get contact details | GET | `/contacts/{contactId}` |
| Create Monday.com item | POST | `https://api.monday.com/v2` (GraphQL) |

All endpoints prefixed with `https://services.leadconnectorhq.com/`
