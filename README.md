# CRM Marketing Automation with n8n & HubSpot

A self-hosted marketing automation pipeline that scores inbound leads and syncs them
into HubSpot CRM automatically. Built with [n8n](https://n8n.io) (self-hosted via Docker)
and the HubSpot CRM API.

![Workflow overview](screenshots/workflow-overview.png)

## What it does

This workflow ingests raw lead data (CSV) and applies a rule-based scoring model based on:

- **Job title seniority** (max 25 pts) — C-level/VP scores highest, down to interns/students
- **Company size** (max 25 pts) — larger companies score higher
- **Industry** (max 15 pts) — prioritizes Technology and Finance
- **Engagement signals** (max 35 pts) — email opens, website visits, and form submissions

Each lead ends up with a `lead_score` (0–100) that gets pushed into HubSpot as a custom
Contact property, so sales teams can prioritize outreach based on lead quality instead of
manually reviewing every new contact.

## Architecture

```
CSV (synthetic lead data)
   │
   ▼
Read/Write Files from Disk   → reads the CSV from a Docker-mounted volume
   │
   ▼
Extract from File            → parses CSV into structured JSON
   │
   ▼
Code (JavaScript)            → calculates lead_score per contact
   │
   ▼
HTTP Request → HubSpot API   → upserts the contact with lead_score
```

### Why HTTP Request instead of the built-in HubSpot node?

The native n8n HubSpot node caches its list of available Contact properties and, in
practice, does not reliably pick up newly created custom properties (like `lead_score`)
even after refreshing credentials or restarting the instance — a known limitation with
that node. To work around it, this workflow calls the
[HubSpot Contacts API](https://developers.hubspot.com/docs/api/crm/contacts) directly via
an `HTTP Request` node (`PATCH` to `/crm/v3/objects/contacts/{email}?idProperty=email`),
authenticated with a HubSpot Private App token via Header Auth. This is also a more
transparent way to see exactly what's being sent to the CRM.

## Tech stack

- **[n8n](https://n8n.io)** — self-hosted via Docker Compose
- **HubSpot CRM API** (Private App / Bearer token auth)
- **JavaScript** — scoring logic in a Code node
- **[Mockaroo](https://mockaroo.com)** — synthetic lead data generation

## Setup

### 1. Start n8n

```bash
docker-compose up -d
```

n8n will be available at `http://localhost:5678`. The `data/` folder is mounted into the
container at `/data` so the workflow can read the CSV from disk.

### 2. Set up HubSpot

1. Create a free HubSpot account.
2. Create a Private App (`Settings → Integrations → Legacy Apps → Create private app`)
   with these scopes:
   - `crm.objects.contacts.read`
   - `crm.objects.contacts.write`
   - `crm.schemas.contacts.read`
3. Copy the Access Token.
4. Create a custom Contact property `lead_score` (Settings → Properties → Contact
   properties), type **Number**, internal name `lead_score`.

### 3. Import the workflow

In n8n: **Workflows → Import from File** → select `workflows/lead-scoring.json`.

Create a **Header Auth** credential for the HTTP Request node:

| Field | Value |
|---|---|
| Name | `Authorization` |
| Value | `Bearer <your HubSpot access token>` |

### 4. Run it

Place a CSV at `data/MOCK_DATA.csv` (see `data/sample-leads.csv` for the expected columns)
and click **Execute workflow**.

## Sample data

`data/sample-leads.csv` contains a few example rows showing the expected input schema
(including some intentionally missing fields — company/industry/company_size — to mirror
real-world incomplete form submissions). The full dataset used during development (80
synthetic leads) was generated with Mockaroo and is not included here to keep the repo
lightweight.

| Column | Description |
|---|---|
| `first_name`, `last_name`, `email` | Contact identity |
| `company`, `job_title`, `industry`, `company_size` | Firmographic data |
| `email_opens`, `website_visits`, `form_submissions` | Engagement signals |

## Roadmap

- **Deduplication workflow** — a second workflow to detect duplicate/near-duplicate
  HubSpot contacts (matching on email similarity, normalized names, and company names)
  and flag them for manual review — a common CRM data-quality problem in Sales Ops.

## Skills demonstrated

Workflow automation · CRM API integration · Docker self-hosting · JavaScript scoring
logic · debugging third-party integrations · synthetic data generation
