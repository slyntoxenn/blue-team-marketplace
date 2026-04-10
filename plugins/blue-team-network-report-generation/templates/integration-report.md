# [Integration Name — e.g., "Salesforce CRM Data Extraction via REST API"]

## Table of Contents

- [Introduction](#introduction)
  - [Why We Chose This Approach](#why-we-chose-this-approach)
- [Document Scope](#document-scope)
- [Integration Overview](#integration-overview)
- [Implementation](#implementation)
  - [Authentication](#authentication)
  - [Data Extraction](#data-extraction)
  - [Data Usage](#data-usage)
- [Discussion & Conclusion](#discussion--conclusion)
  - [What This Integration Set Out to Do](#what-this-integration-set-out-to-do)
  - [The Proposed Solution](#the-proposed-solution)
  - [Conclusion](#conclusion)

---

## Introduction

_2–4 paragraphs. What 3rd party product, service, or data source is being integrated. What problem or need this addresses. Who should read this (engineers building on top of this integration, or stakeholders understanding the data flow)._

_Use **bold** to introduce the vendor name, product, and key terms on first use._

### Why We Chose This Approach

- **[Reason 1 — e.g., Data availability]:** explanation...
- **[Reason 2 — e.g., Official SDK / API support]:** explanation...
- **[Reason 3 — e.g., Cost or licensing]:** explanation...

---

## Document Scope

**In scope:**
- [Which endpoints or data types are covered by this integration]
- [What the extracted data is used for on our side]

**Out of scope:**
- [Endpoints or vendor features not used]
- [Downstream systems not covered here]

---

## Integration Overview

_High-level description of the integration. What we connect to, how auth works, what data flows where._

**Key parameters:**
- **Vendor:** [Name]
- **Base URL:** `https://...`
- **Auth method:** [OAuth2 / API Key / Bearer token / etc.]
- **Protocol:** [REST / GraphQL / Webhook / SDK]
- **Data format:** [JSON / XML / CSV]

```
Our System → [Auth] → Vendor API → [Transform] → Internal Usage
```

---

## Implementation

### Authentication

_How authentication is set up. Token acquisition, refresh flow, required scopes._

```bash
# Example: token acquisition
curl -X POST https://vendor.com/oauth/token \
  -d "grant_type=client_credentials&client_id=$ID&client_secret=$SECRET"
```

_If the full auth flow is documented separately, reference it:_
> See [`/path/to/auth-setup.md`] for full credential configuration.

---

### Data Extraction

_Which endpoints are called, what data is extracted, and why. Use a table for multiple endpoints._

| Endpoint | Method | Purpose | Key Fields Extracted |
|---|---|---|---|
| **[Category — e.g., Contacts]** | | | |
| `/api/v2/contacts` | `GET` | Fetch all contacts | `id`, `email`, `created_at` |
| **[Category — e.g., Deals]** | | | |
| `/api/v2/deals` | `GET` | Fetch open deals | `id`, `value`, `stage` |

**Example request:**
```bash
curl -X GET "https://vendor.com/api/v2/contacts?limit=100" \
  -H "Authorization: Bearer $TOKEN"
```

**Response reference:**
> Full response schema: [`/path/to/vendor-responses/contacts.json`]

_Only include response excerpts inline when a specific field or structure is essential to understanding the integration logic:_

```json
{
  "id": "contact_123",
  "email": "user@example.com",
  "custom_fields": { "tier": "enterprise" }
}
```

**Correlation / processing steps:**

1. **[Step name]** — what is done with the extracted data and why. Reference `field_name` inline.
2. **[Step name]** — next processing or transformation step.
3. **[Step name]** — final state before internal storage or use.

---

### Data Usage

_How the extracted data is used on our side. What systems consume it, what decisions or features it powers._

- **[System or feature]:** [how this data feeds into it]
- **[System or feature]:** [how this data feeds into it]

---

## Discussion & Conclusion

### What This Integration Set Out to Do

_Restate the original need in plain language. What problem did this integration solve and for whom. Write for someone unfamiliar with the vendor or the data._

### The Proposed Solution

_Concrete description of what was built. Name the auth approach, the endpoints used, and the processing logic._

```
Vendor API → OAuth2 token → GET /contacts → filter by tier → sync to internal CRM
```

### Conclusion

_Is the integration working as expected? What limitations were discovered? What the next step is (e.g., extending to more endpoints, monitoring, deprecation risk)._

**Open questions:**
- [ ] [Unresolved item — e.g., rate limit handling strategy]
