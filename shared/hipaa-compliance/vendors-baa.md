# Vendors & Business Associate Agreements (BAAs)

## Rule

If a vendor **creates, receives, maintains, or transmits PHI** on behalf of a CE (or BA), you generally need a **BAA** before that flow goes live with real PHI.

Subcontractors of a BA also need BAAs (flow-down).

**Mere conduit** exceptions are narrow (e.g. pure transmission with no storage/access). Do not assume ISPs/CDNs/email are conduits — evaluate case by case with counsel.

## BAA checklist before enabling a vendor

```
Vendor BAA gate:
- [ ] Vendor offers a HIPAA BAA (or is CE’s own system)
- [ ] BAA signed by authorized parties
- [ ] Services/regions in use are covered by the BAA
- [ ] Config matches BAA (right product tier; no excluded features)
- [ ] Subprocessors reviewed
- [ ] Data retention / deletion on contract end understood
- [ ] Breach notification terms meet or beat HIPAA timelines
```

## Typical vendors in this architecture

| Vendor / capability | PHI risk | Action |
|---|---|---|
| **Supabase** (Auth ± DB/storage) | High if PHI stored or Auth metadata tied to care | Use only with **executed BAA** + HIPAA-eligible config; confirm project settings |
| **Managed Postgres** (RDS, Cloud SQL, Neon*, etc.) | High | BAA + encryption + private networking |
| **MongoDB Atlas** | High if artifacts are clinical | BAA + encryption |
| **S3 / GCS / Azure Blob** | High for documents | BAA; block public access; KMS |
| **Redis Cloud / Upstash*** | Medium–High if PHI cached | Prefer ids-only; BAA if any PHI possible |
| **Elastic Cloud** | High if indexing PHI | BAA or don’t index PHI |
| **PaaS** (Render/Railway/Fly/ECS) | Host processes may see env/memory | Prefer providers with BAA / deploy in BAA cloud account |
| **OpenAI / Anthropic / other LLM** | High (prompts/outputs) | Enterprise + **BAA** or zero-data-retention contract; disable training |
| **Sentry / Datadog / Log vendors** | High if payloads include PHI | BAA **or** strict scrubbing so PHI never leaves app |
| **Email/SMS** (SendGrid, Twilio) | High if clinical content sent | BAA; minimize PHI in messages; prefer portals + links |
| **Analytics / pixels** (Meta, GA, Hotjar) | Often **non-compliant** on PHI pages | Default **off** for staff/patient authenticated apps |
| **Support chat** tools | High | BAA or forbid pasting PHI |

\*Confirm current HIPAA/BAA offering per vendor — offerings change; verify in writing.

## Configuration gotchas

- Free tiers / hobby plans often **exclude** HIPAA even if the vendor sells BAAs on paid tiers  
- “HIPAA eligible” ≠ “we signed a BAA and configured correctly”  
- Multi-region replication may export data — check BAA geography  
- AI features bolted onto SaaS (support copilots, email AI) may send PHI to new subprocessors  

## Inventory (maintain in repo or GRC tool)

Keep a living table:

| System | Data classes | BAA (Y/N/date) | Owner | Notes |
|---|---|---|---|---|

Agents adding a dependency that can see patient data **must** add a row and mark BAA status.

## When a BAA is not enough

You still need Security Rule safeguards, access control, audit, training, etc. A BAA is necessary, not sufficient.
