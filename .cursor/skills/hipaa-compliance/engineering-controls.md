# Engineering controls mapped to this stack

Assumes: `fastapi-backend` + `async-job-processor` + optional `ai-job-workflows` + `nextjs-web` (hospital) + `react-native-app` + Supabase Auth + Postgres/Mongo/S3/Redis.

## Data plane

| Store | Likely ePHI | Controls |
|---|---|---|
| Postgres | Patients, relationships, job metadata, users/roles | Encrypt at rest; TLS; RBAC in app; row-level filters by org/patient; audit |
| Mongo | Extracts, clinical artifacts | Encrypt at rest; tenant/patient keys in docs; no public collections; audit access |
| S3/MinIO | PDFs, images, exports | Private buckets; SSE/KMS; presigned URLs short-lived; no public ACLs |
| Redis | Queue pointers, WS fanout, cache | Prefer **ids/keys only** in messages; TLS; auth; don’t cache full PHI blobs |
| Elasticsearch | Search docs | If used for PHI: encrypt, auth, BAA, careful query logs |
| LLM provider | Prompts/outputs | BAA or zero-retention enterprise; redact; disable training |

**Rule:** queue/WebSocket payloads stay small (`job_id`, status) — full PHI stays in encrypted stores.

## Identity & access

| Layer | Implementation |
|---|---|
| Authn | Supabase Auth (BAA required if PHI in Supabase project) |
| MFA | Enforce for staff/admin; prefer SSO+MFA when available |
| Sessions | Short-lived access tokens; secure cookie/storage practices on web/mobile |
| Authz | FastAPI services: org membership, role, patient assignment |
| Break-glass | Separate role + mandatory reason + high-priority audit |
| Offboarding | Disable IdP user → tokens fail → revoke refresh |

Never trust client-supplied `patient_id` without server-side authorization.

## API / WebSocket

- All routes TLS only in staging/prod  
- PHI routes require auth + authz  
- Error messages: no PHI leakage (`not_found` vs detailed clinical reason to unauthorized users)  
- WS: authenticate before subscribe; authorize `jobs:{id}` / patient channels  
- Rate-limit auth and export endpoints  

## Workers & AI

- Worker uses same authz model when loading patient-linked objects (service credentials + job ownership checks)  
- Persist artifacts with `patient_id` / `org_id` + `job_id`  
- LLM: minimum necessary context; structured outputs; store results as ePHI  
- Idempotent jobs; dead-letter without dumping PHI to chat ops channels  

## Logging & observability

Align with `backend-observability` **plus** HIPAA redaction:

| Allowed in app logs | Not allowed |
|---|---|
| request_id, job_id, user_id, resource ids | Names, MRNs, addresses, full clinical text |
| status codes, latency, error codes | Auth tokens, raw SQL with PHI literals |
| “phi_access=true” flags | Prompt/completion bodies |

Audit store (append-oriented) holds access events; SIEM/log vendor needs BAA if it can see PHI — prefer redaction so logs are non-PHI.

## Frontend (hospital Next.js)

- Staff shell behind auth middleware  
- Role-gated nav; API still enforces  
- No marketing pixels on authenticated routes  
- Careful file preview/download (authz’d URLs only)  
- Auto-logout / idle timeout for clinical workstations  

## Frontend (React Native)

- SecureStore for tokens  
- Certificate pinning optional later  
- Remote wipe via MDM for workforce devices when applicable  
- Don’t cache full charts on-device longer than needed  

## Backups & continuity

- Automated encrypted backups for Postgres/Mongo/object metadata  
- Test restore periodically; document RPO/RTO targets  
- Emergency access procedure for outages (break-glass runbook)  

## Secure SDLC

- Dependency scanning; secret scanning in CI  
- No PHI in fixtures committed to git (use synthetic data)  
- Prod access via SSO/MFA; avoid shared prod DB passwords in chat  
- Penetration test / vuln scan cadence (annual/semi-annual recommended; NPRM may harden)  

## Environment separation

| Env | PHI? |
|---|---|
| local/dev | Synthetic only by default |
| staging | Prefer synthetic; if real PHI, full prod controls + BAAs |
| prod | Full HIPAA program |

## Concrete code expectations (agents)

When scaffolding healthcare features:

1. Add `AuditService` / audit table or stream for PHI events  
2. Add authz helpers (`require_patient_access`, org scope)  
3. Configure structured log redaction middleware  
4. Presign S3 with short TTL; verify ownership before sign  
5. Job payload: ids only; worker loads PHI after authz  
6. Document BAA gaps in PR/README “Compliance” section  
