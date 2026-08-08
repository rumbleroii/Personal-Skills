---
name: hipaa-compliance
description: >-
  Apply HIPAA Privacy, Security, and Breach Notification practices when building
  healthcare systems that create, receive, maintain, or transmit PHI/ePHI. Use
  for hospital apps, patient data, BAAs, encryption, audit logs, access control,
  minimum necessary, breach response, or any US healthcare compliance work.
---

# HIPAA Compliance

Engineering + program guardrails for US healthcare data under HIPAA.

**Not legal advice.** HIPAA compliance is a regulated program (policies, BAAs, risk analysis, training, evidence). This skill tells agents how to **design and implement systems** that support compliance and what organizational work must not be skipped. Engage qualified counsel/compliance for BAAs, entity classification, and final sign-off.

Primary sources: HHS/OCR HIPAA Rules ([hhs.gov/hipaa](https://www.hhs.gov/hipaa/)), NIST SP 800-66.

Companions: `fastapi-backend`, `async-job-processor`, `ai-job-workflows`, `nextjs-web`, `react-native-app`, `secrets-env-discipline`, `backend-observability`, `backend-best-practices`.

## Scope: when HIPAA applies

Apply this skill whenever the product may create, receive, maintain, or transmit **PHI** for a **covered entity** or as a **business associate**.

| Term | Meaning |
|---|---|
| **PHI** | Individually identifiable health information (health + identity) |
| **ePHI** | PHI in electronic form |
| **Covered entity (CE)** | Health care provider, health plan, clearinghouse |
| **Business associate (BA)** | Vendor/service that handles PHI for a CE (most health SaaS) |
| **BAA** | Contract required before a BA may handle PHI |

**If unsure:** treat hospital/patient identifiers + clinical/document data as PHI and design accordingly.

Deep dives:

- [safeguards.md](safeguards.md) — Privacy / Security / Breach rules  
- [engineering-controls.md](engineering-controls.md) — map to our FastAPI/RN/Next stack  
- [vendors-baa.md](vendors-baa.md) — vendor BAA checklist  
- [breach-incident.md](breach-incident.md) — incident + notification  
- [checklist.md](checklist.md) — copyable project checklist  

## Non-negotiable principles

1. **Know your role** — CE vs BA vs “not HIPAA” (document the decision).  
2. **No PHI to a vendor without a BAA** (cloud, email, SMS, AI, analytics, support tools).  
3. **Minimum necessary** — APIs, UI, logs, jobs, LLM prompts expose only what’s needed.  
4. **Encrypt ePHI** in transit (TLS 1.2+) and at rest (AES-256 / managed KMS). Treat as mandatory for this stack even where historically “addressable.”  
5. **Unique IDs + strong auth + MFA** for workforce/admin access; RBAC + authz in services.  
6. **Audit every PHI access** (who/what/when/why); retain evidence; protect log integrity.  
7. **Do not put PHI in logs, analytics, crash reporters, or marketing pixels** without a compliant path.  
8. **Breach readiness** — written plan; BA notifies CE without unreasonable delay (≤ 60 days); individuals/HHS timelines apply to CEs.  
9. **AI/worker pipelines** — same controls as the API; prompts/artifacts are often PHI.  
10. **Document risk analysis** and control decisions — auditors need evidence, not vibes.

> **2025 Security Rule NPRM (pending as of mid-2026):** HHS proposed mandating encryption, MFA, asset inventories, sharper contingency metrics, etc. Build toward those controls now; verify final rule status with counsel before claiming compliance with a future rule.

## Workflow (every healthcare feature)

```
HIPAA feature gate:
- [ ] 1. Classify data (PHI / ePHI / de-identified / not PHI)
- [ ] 2. Confirm BAAs for every new vendor/path that may touch PHI
- [ ] 3. Apply minimum necessary (API fields, UI, jobs, AI context)
- [ ] 4. Enforce authn/authz (Supabase identity + FastAPI RBAC/ownership)
- [ ] 5. Encrypt transit + rest; no plaintext PHI in queues/logs
- [ ] 6. Audit log PHI-relevant access/mutations
- [ ] 7. Check FE tracking/analytics/session replay off PHI pages
- [ ] 8. Update risk/register notes + runbooks if threat model changes
```

### 1. Data classification

Mark models/fields/collections:

- `phi` — direct identifiers + clinical content  
- `phi_ref` — foreign keys to PHI entities (still sensitive in context)  
- `operational` — non-PHI job machinery  

De-identification (Safe Harbor / Expert Determination) is a **legal/process** path — do not invent “we stripped the name so it’s fine” without a defined method.

### 2. BAAs before wiring

Block merging integrations that can see PHI until BAA exists (or data is confirmed out of scope). See [vendors-baa.md](vendors-baa.md).

### 3. Minimum necessary (product + API)

- Prefer narrow DTOs over dumping full patient graphs  
- Staff UI: role-scoped worklists; no “download everything” by default  
- Workers/LLM: send excerpts/redactions, not entire charts, unless justified  
- Support tooling: break-glass access with extra audit  

### 4. Access control

- **Authn:** Supabase Auth (or approved IdP) + MFA for staff  
- **Authz:** FastAPI services check org/patient/role ownership (never JWT-only)  
- Unique user ids; disable shared accounts  
- Provision/deprovision on join/leave  

### 5. Encryption & secrets

- TLS everywhere (API, WS, DB, object storage, Redis if PHI-adjacent)  
- DB/object storage encryption at rest + KMS where available  
- Secrets via env/secret manager (`secrets-env-discipline`)  
- Prefer encryption so stolen media may qualify as “secured” under Breach guidance (encryption/destruction safe harbor) — still investigate incidents  

### 6. Audit controls

Log at least:

- auth success/failure, refresh, logout  
- PHI create/read/update/delete/export  
- permission/role changes  
- break-glass / admin overrides  
- job access to patient-linked artifacts  

Include: actor, subject (patient/resource id), action, timestamp, request_id, outcome.  
**Redact** clinical content from application logs; store sensitivity in audit store, not stdout.  
Retention: commonly **6 years** for HIPAA documentation/audit programs — confirm with counsel and keep audit data itself protected.

### 7. Frontend / tracking

Hospital Next.js + patient RN:

- No Meta/Google ads pixels on authenticated PHI surfaces  
- Disable session replay that captures PHI unless BAA + configuration guarantees  
- Be careful with error trackers (Sentry): scrub headers, bodies, PII/PHI fields  

### 8. AI & workers

- Treat prompts, model outputs, Mongo artifacts, S3 docs as ePHI when linked to patients  
- Prefer BAA-capable model/cloud providers; disable provider training on customer data  
- Keep AI on `async-job-processor`; never leak PHI into third-party playgrounds  

## Always-on engineering checklist

Copy into PRs touching health data:

```
HIPAA PR check:
- [ ] PHI classified; minimum necessary fields only
- [ ] Authz on every PHI endpoint/channel
- [ ] No PHI in logs/metrics/traces/analytics
- [ ] Audit event for PHI access/mutation
- [ ] Vendors in path have BAA (or N/A documented)
- [ ] Encryption assumptions still hold (TLS, storage)
- [ ] WS channel subscribe authorized (jobs/user/org)
- [ ] Tests cover unauthorized access (403) + audit write
```

## Hard rules for agents

1. **Never** recommend shipping PHI to a tool/vendor without calling out BAA need.  
2. **Never** put raw PHI in default application logs or LLM ops dashboards.  
3. **Never** implement “admin can see all patients” without role gate + audit.  
4. **Never** treat Mongo/S3 as exempt from HIPAA because “it’s just documents.”  
5. Prefer **Postgres for identity/relationships**, object/doc stores for artifacts — both under the same PHI program.  
6. When conflicting with speed: **stop and document risk** rather than silently weakening controls.  
7. Point humans to counsel for: CE/BA determination, BAAs, NPRM final status, state privacy overlays (e.g. stricter state laws), FTC PHR rules if consumer health apps without CE.

## Output expectations

When applying this skill to a feature or scaffold:

1. State PHI touchpoints and CE/BA assumption  
2. List vendors in the data path + BAA status gaps  
3. Implement/verify authz, encryption, audit, log redaction  
4. Call out remaining program work (policies, training, risk analysis) the code cannot replace  
5. Link relevant companion skills for concrete wiring  

## Official references (start here)

- [HIPAA for Professionals (HHS)](https://www.hhs.gov/hipaa/for-professionals/index.html)  
- [Privacy Rule summary](https://www.hhs.gov/hipaa/for-professionals/privacy/laws-regulations/index.html)  
- [Security Rule guidance](https://www.hhs.gov/hipaa/for-professionals/security/guidance/index.html)  
- [Breach Notification Rule](https://www.hhs.gov/hipaa/for-professionals/breach-notification/index.html)  
- [Business associates](https://www.hhs.gov/hipaa/for-professionals/privacy/guidance/business-associates/index.html)  
- [Minimum necessary FAQs](https://www.hhs.gov/hipaa/for-professionals/faq/minimum-necessary/index.html)  
- [Tracking technologies bulletin](https://www.hhs.gov/hipaa/for-professionals/privacy/guidance/hipaa-online-tracking/index.html)  
- NIST SP 800-66 Rev. 2 (Security Rule resource guide)  
