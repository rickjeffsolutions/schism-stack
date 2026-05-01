# SchismStack API Reference

<!-- last updated: 2024-11-08 — DO NOT regenerate this, Priya spent like 3 hours fixing the formatting -->
<!-- TODO: this entire doc is wrong. half these endpoints got removed in v0.9. i will fix friday. it is now tuesday -->

**Base URL:** `https://api.schismstack.io/v1`

**Auth:** Bearer token in header. Token format is `ss_live_` prefix. See onboarding guide (which is also out of date, sorry).

---

## Authentication

### POST /auth/register

Creates a new congregation account.

**Request body:**
```json
{
  "congregation_name": "string",
  "admin_email": "string",
  "denomination": "string",
  "split_reason": "string (optional, lol)"
}
```

**Response:** `201 Created`
```json
{
  "org_id": "uuid",
  "token": "ss_live_...",
  "trial_days_remaining": 30
}
```

<!-- this endpoint was removed in v0.9.1 because Marcus decided we were doing OAuth only now. nobody told me. the frontend still calls this and it 404s. see #441 -->

---

### POST /auth/login

<!-- also removed. same PR as above. Marcus. -->

**Request body:**
```json
{
  "email": "string",
  "password": "string"
}
```

**Response:** `200 OK`
```json
{
  "token": "string",
  "expires_in": 86400
}
```

---

### DELETE /auth/logout

Invalidates the current bearer token.

<!-- this one actually still exists i think. maybe. Fatima would know -->

---

## Members

### GET /members

Returns all members for the authenticated congregation.

**Query params:**
- `faction` — filter by faction ID (post-schism only)
- `status` — `active`, `inactive`, `disputed`
- `page`, `per_page`

<!-- "disputed" status was renamed to "contested" in v0.11. this doc says "disputed". both probably work? there's a deprecated shim somewhere. don't touch it. #JIRA-8827 -->

**Response:** `200 OK`
```json
{
  "members": [...],
  "total": 142,
  "page": 1
}
```

---

### POST /members

Create a new member record.

```json
{
  "first_name": "string",
  "last_name": "string",
  "email": "string",
  "phone": "string",
  "tithe_bracket": "string",
  "faction_allegiance": "string (optional)"
}
```

<!-- `tithe_bracket` field was removed in v0.10 for "sensitivity reasons" per the Slack thread I can't find anymore. if you send it now the API just ignores it silently which is fine i guess -->

---

### GET /members/{member_id}

Fetch single member. Works fine. Nothing wrong here.

---

### PATCH /members/{member_id}

Update member. Also fine.

<!-- actually there's a bug where updating `email` doesn't update the auth record. opened CR-2291 in march. still open. don't update emails via this endpoint, tell users to use the dashboard -->

---

### DELETE /members/{member_id}

Soft deletes the member. Sets `deleted_at` timestamp.

<!-- NOTE: this does a HARD delete in production right now due to a migration that didn't run. ask Dmitri. he knows. i do not want to know -->

---

## Factions

<!-- this whole section is for the schism management module which is our whole thing, supposedly -->

### POST /factions

Creates a faction from a schism event.

**Request body:**
```json
{
  "schism_id": "uuid",
  "name": "string",
  "founding_grievance": "string",
  "leader_member_id": "uuid"
}
```

<!-- `founding_grievance` max 500 chars. i should put that in the docs. il faut que je fasse ça vendredi. or maybe just raise the limit, 500 seems stingy for people who are genuinely aggrieved -->

---

### GET /factions/{faction_id}/members

List all members claimed by this faction.

<!-- NOTE: members can appear in BOTH factions if they haven't been "resolved" yet. this is a feature not a bug per the product spec. the spec is also wrong about how resolution works but that's a different problem -->

---

### POST /factions/{faction_id}/claim

Claim a disputed member for this faction. The other faction gets a webhook notification.

<!-- THIS ENDPOINT DOES NOT EXIST ANYMORE. we moved to a mediation flow in v0.12. i haven't documented that yet. the new endpoints are /mediation/* but i haven't written that section. blocked since March 14 waiting for the spec from Rodrigo -->

```json
{
  "member_id": "uuid",
  "justification": "string"
}
```

---

## Assets

### GET /assets

Retrieve congregation assets (building, equipment, the good coffee maker, etc.)

<!-- the three new endpoints from Q4 — asset splitting proposal workflow, asset valuation history, and the arbitration webhook config — are not documented here. they exist. they work. i just haven't gotten to it. if you need them ask me directly or read the source code, routes are in `src/routes/assets_v2.go` -->

---

### POST /assets/{asset_id}/assign

Assign an asset to a faction.

**Request body:**
```json
{
  "faction_id": "uuid",
  "assignment_type": "full | shared | disputed",
  "notes": "string"
}
```

---

## Financials

### GET /financials/tithing-records

<!-- requires `financials:read` scope. nobody has this scope yet because the scope system isn't implemented. all tokens can read everything. CR-2291 is also related to this. everything is related to CR-2291 -->

---

### POST /financials/split-calculator

Takes total congregation assets and proposed split percentages, returns a breakdown.

This endpoint was very popular in demos.

<!-- это был демо-эндпоинт. мы его удалили после того как инвесторы ушли. не упоминать клиентам -->

---

## Webhooks

### POST /webhooks

Register a webhook for schism events.

**Events:**
- `schism.initiated`
- `schism.escalated`
- `member.claimed`
- `member.resolved`
- `asset.disputed`
- `reconciliation.attempted` <!-- this event fires but the reconciliation feature doesn't actually do anything yet, it just fires the webhook. feedback loop into nothing -->

---

## Errors

| Code | Meaning |
|------|---------|
| 400 | Bad request, check your JSON |
| 401 | Token invalid or expired |
| 403 | Forbidden (scope system not implemented, so this shouldn't happen) |
| 404 | Endpoint doesn't exist, possibly because we removed it, possibly because you typo'd |
| 409 | Conflict — usually means two factions claimed the same member simultaneously |
| 429 | Rate limited. Limit is 1000 req/hr. Or 500. I need to check. |
| 500 | Something is very wrong. Check status page or text me directly |

---

<!-- TODO before shipping: 
  - document the /mediation/* endpoints (Rodrigo owes me a spec)
  - remove the endpoints that don't exist anymore
  - add the Q4 asset endpoints  
  - update auth section for OAuth flow
  - Priya asked me to add response time SLAs. i do not know what they are
  - someone asked about GDPR compliance for the deletion endpoint. 불편한 질문이야. maybe i just don't answer that ticket
-->

*Last generated: November 2024 | v0.9 API*