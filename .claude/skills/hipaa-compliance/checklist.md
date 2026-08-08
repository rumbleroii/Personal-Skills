# HIPAA project checklist

Use at MVP kickoff and before production with real PHI.

## Program (organization)

- [ ] CE vs BA (vs not regulated) determination documented  
- [ ] Privacy / Security / Breach policies written  
- [ ] Security risk analysis completed (and dated)  
- [ ] Risk management plan with owners/dates  
- [ ] Workforce training plan + records  
- [ ] Sanction policy  
- [ ] Incident response + breach notification procedures  
- [ ] Contingency / backup / restore tested  
- [ ] BAAs executed for all PHI vendors  
- [ ] Subcontractor BAAs where required  
- [ ] Named security/privacy officer (or equivalent ownership)  

## Technical (product)

- [ ] ePHI data inventory (Postgres / Mongo / S3 / search / AI / backups)  
- [ ] TLS 1.2+ everywhere in staging/prod  
- [ ] Encryption at rest on all ePHI stores (+ KMS where available)  
- [ ] Unique user IDs; no shared prod logins  
- [ ] MFA for staff/admin access  
- [ ] RBAC + server-side authz on every PHI path  
- [ ] Minimum necessary API/UI fields  
- [ ] Audit logging for PHI access/mutations (who/what/when)  
- [ ] Log/metric/trace redaction (no PHI in stdout/APM)  
- [ ] Short-lived signed URLs for files; private buckets  
- [ ] Queue/WS payloads = ids/status only  
- [ ] Idle timeout / session controls on staff web  
- [ ] No ad/analytics pixels on PHI surfaces  
- [ ] Error trackers scrubbed or under BAA  
- [ ] AI providers under BAA / enterprise zero-retention; training off  
- [ ] Synthetic data in local/CI; no prod PHI in git  
- [ ] Secret management per `secrets-env-discipline`  
- [ ] Observability ids per `backend-observability` without PHI payloads  

## Roles & access reviews

- [ ] Role matrix (clinician / admin / …) documented  
- [ ] Joiners/movers/leavers process  
- [ ] Periodic access review (e.g. quarterly)  

## Pre-prod gate

- [ ] Pen test or vuln assessment (scoped)  
- [ ] Backup restore drill recorded  
- [ ] Tabletop breach exercise recorded  
- [ ] Counsel/compliance sign-off for go-live with real PHI  

## PR-sized gate (every change)

```
HIPAA PR check:
- [ ] PHI classified; minimum necessary
- [ ] Authz enforced
- [ ] No PHI in logs/analytics
- [ ] Audit event where needed
- [ ] Vendor/BAA path OK
- [ ] Unauthorized access tested (403)
```
