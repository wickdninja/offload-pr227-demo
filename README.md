# Permit Intelligence Demo Walkthrough

Recorded 2026-04-15. 17 queries captured via [agent-browser](https://github.com/vercel-labs/agent-browser) against a local dev stack (Next.js :3000, NestJS :3004, FastAPI agent :8000, Postgres+pgvector :5432).

**Corpus:**
- *Permit Manual Assistant* — 16 state DOT permit manuals (AL, AZ, CA, CO, CT, GA, IL, IN, KY, LA, MS, NC, ND, TN, TX, WI) ingested via `scripts/ingest-manuals.py` → OpenAI embeddings → pgvector (122 chunks).
- *Permit Assistant* — 36 customer-uploaded permit PDFs (95 pages) belonging to org 1.

Open `DEMO.html` for a styled inline walkthrough, or browse the query-by-query breakdown below.

---

## Permit Manual Assistant — regulation Q&A over 16 state manuals

### Q1 — Legal axle weight limits in Texas
> What are the legal weight limits per axle in Texas?

Single-state retrieval. Table of axle-group limits with bridge-formula note, cited to TX Manual p.3.

![Q1](permit-manual/03-q1-response.png)

### Q2 — Illinois escort requirements
> When do I need an escort in Illinois for an oversize load?

Multi-dimension thresholds (width/length/height), citations to IL Manual p.14, p.20, p.21.

![Q2](permit-manual/04-q2-illinois-escort.png)

### Q3 — Tennessee vs. Kentucky height limits
> Compare the legal height limits in Tennessee and Kentucky.

Cross-state comparison table assembled from both manuals.

![Q3](permit-manual/05-q3-tn-vs-ky.png)

### Q4 — Route awareness: Birmingham AL → Milwaukee WI
> I am hauling a load from Birmingham AL to Milwaukee WI — what states do I pass through and what are the maximum width limits in each?

Exercises the `get_route_states` tool (returns `AL → TN → KY → IN → IL → WI`), then retrieves width rules from each of the 6 state manuals and composes one table.

![Q4](permit-manual/06-q4-route.png)

### Q5 — California permit fees
> What are the oversize permit fees in California?

Fee schedule ($16 single trip / $90 annual / $90 repetitive / $50 per hour engineering) cited to CA Manual p.12.

![Q5](permit-manual/07-q5-ca-fees.png)

### Q6 — North Dakota holiday restrictions
> What are the holiday travel restrictions in North Dakota?

Blackout windows per holiday (Memorial Day, Independence Day, Labor Day, Thanksgiving, Christmas) with exact hour-by-hour ranges, cited to ND Manual p.6–7.

![Q6](permit-manual/08-q6-nd-holidays.png)

### Q7 — Texas crane permits
> What permits are available for crane moves in Texas?

Permit-type categorization: crane & well service (time-based), mobile crane (annual $100), plus routing-decision tree.

![Q7](permit-manual/09-q7-tx-cranes.png)

---

## Permit Assistant — Q&A over the customer's own 36 uploaded permits

### Document library

36 ready documents, 95 pages indexed.

![Document list](permit-assistant/01-document-list.png)

### Q1 — Coverage summary
> What states are covered by my uploaded permits?

![Q1](permit-assistant/03-q1-states-covered.png)

### Q2 — Expiration ordering
> Which of my permits expire soonest? Show me the next 5 to expire.

Extracts end/expiration dates across the corpus and sorts.

![Q2](permit-assistant/04-q2-expirations.png)

### Q3 — Escort requirements across Texas permits
> What are the escort requirements listed across my Texas permits?

Integrity check: the bot reports honestly that **no TX permits are in the uploaded set** and offers the escort data it does have (AR, TN, WI…) rather than hallucinating.

![Q3](permit-assistant/05-q3-tx-escort.png)

### Q4 — TN vs. WI height limits
> Compare the height limits across my Tennessee and Wisconsin permits.

![Q4](permit-assistant/06-q4-tn-wi-height.png)

### Q5 — Superload identification
> Which of my permits allow superload dimensions?

![Q5](permit-assistant/07-q5-superload.png)

### Q6 — Holiday travel restrictions
> What holiday travel restrictions appear across my permits?

![Q6](permit-assistant/08-q6-holidays.png)

### Q7 — Fees by state
> What fees did I pay across all my permits? Give me a summary by state.

![Q7](permit-assistant/09-q7-fees.png)

### Q8 — Pilot car scheduling
> Do any of my permits require pilot cars on specific days or times?

![Q8](permit-assistant/10-q8-pilot-cars.png)

### Q9 — Unusually low weight restrictions
> Which of my permits have weight restrictions that seem unusually low compared to state limits?

Requires combining customer-permit data with comparative state-manual knowledge.

![Q9](permit-assistant/11-q9-weight-compare.png)

### Q10 — Dimensions summary table
> Summarize all the oversize dimensions across my permits in a single table.

![Q10](permit-assistant/12-q10-dimensions.png)

---

## Reproducing the demo

```bash
# 1. Decrypt env files
sops --decrypt env.server.enc > .env.server
sops --decrypt env.client.enc > .env.client

# 2. Start services
docker compose up -d postgres
set -a && source .env.server && set +a && yarn nx serve server &
cd apps/offload-agent && set -a && source .env && set +a && .venv/bin/uvicorn src.main:app --port 8000 &
set -a && source .env.client && set +a && yarn nx run offload-client:dev &

# 3. Ingest state manuals into pgvector
cd apps/offload-agent
.venv/bin/python ../../scripts/ingest-manuals.py

# 4. Enable feature flags for your org
psql -c "INSERT INTO organization_feature_flags (organization_id, feature_flag_id, is_active, metadata, created_at, updated_at)
         SELECT 1, id, true, '{\"enabled\": true}', now(), now()
         FROM feature_flag_definitions
         WHERE name IN ('permitManualAssistant', 'permitAssistant')
         ON CONFLICT (organization_id, feature_flag_id) DO UPDATE SET is_active=true, metadata='{\"enabled\": true}';"

# 5. Upload customer permits via the /permit-assistant page UI, then chat
```
