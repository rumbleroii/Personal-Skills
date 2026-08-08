# Incident response & breach notification

## Goals

1. Detect and contain fast  
2. Decide if the event is a **breach of unsecured PHI**  
3. Meet notification duties (BA → CE; CE → individuals / HHS / media)  
4. Preserve evidence (audit logs, timelines)  
5. Remediate and document  

## Severity triage (engineering)

| Sev | Examples | Immediate actions |
|---|---|---|
| Sev-1 | Confirmed exfiltration of ePHI; ransomware on PHI stores | Isolate systems; preserve logs; page compliance/legal |
| Sev-2 | Suspected unauthorized access; misconfigured public bucket | Revoke access; rotate creds; assess scope |
| Sev-3 | Near-miss; PHI in ticket/Slack; failed auth spike | Contain; document; training/sanctions as needed |

## Investigation checklist

```
Incident investigation:
- [ ] Timeline (UTC) from first indicator
- [ ] Systems/stores involved (Postgres/Mongo/S3/Redis/LLM/logs)
- [ ] Identifiers of affected individuals (if knowable)
- [ ] What PHI types were involved
- [ ] Who accessed / where it went
- [ ] Whether data was encrypted/destroyed per HHS guidance
- [ ] Mitigations already applied (key revoke, link expiry, wipe)
- [ ] Preserve audit logs (no destructive “cleanup” of evidence)
```

## Is it a “breach”?

Impermissible use/disclosure under the Privacy Rule is **presumed a breach** unless a documented risk assessment shows **low probability** PHI was compromised, considering at least:

1. Nature/extent of PHI (identifiers, re-identification risk)  
2. Unauthorized person who received/used it  
3. Whether PHI was actually acquired/viewed  
4. Extent of mitigation  

Exceptions exist (good-faith workforce access within authority; certain inadvertent internal disclosures; belief recipient could not retain data) — apply with compliance/legal, not engineers alone.

**Unsecured PHI:** notification duties focus on PHI not secured via HHS-specified methods (encryption or destruction). Encrypted data may fall outside “unsecured,” but still investigate and involve compliance.

## Notification timelines (HIPAA Breach Notification Rule)

### Business associate → covered entity

- Without unreasonable delay  
- **No later than 60 calendar days** after discovery  
- Include identity of affected individuals **to the extent possible** + info CE needs for notices  
- **Contract may require faster** (e.g. 24–72 hours) — honor the stricter BAA term  

### Covered entity duties (for awareness when you are CE or support one)

| Notice | When |
|---|---|
| Individuals | Without unreasonable delay, ≤ **60 days** from discovery |
| HHS (≥500 individuals) | Without unreasonable delay, ≤ **60 days** |
| HHS (<500) | Log and submit to HHS **annually** (≤ 60 days after year end) |
| Media | If ≥ **500 residents of a state/jurisdiction**, ≤ **60 days** |

Discovery = first day known by the entity (or would have known exercising reasonable diligence).

## Engineering support for IR

- Central audit search by `patient_id`, `user_id`, `request_id`, time range  
- Ability to revoke sessions/API keys quickly  
- Inventory of where ePHI lives (asset map)  
- Runbooks: public bucket, leaked key, insider access, prompt leak to non-BAA AI  
- On-call path that includes **compliance owner**, not only eng  

## Post-incident

- Root cause + corrective actions  
- Sanctions/training if workforce policy violated  
- Update risk analysis  
- Retain documentation (often multi-year with other HIPAA docs)  

## Agent rules during incidents

- Do **not** paste PHI into public chat tools or non-BAA AI while debugging  
- Prefer redacted samples and internal secure channels  
- Do not destroy logs “to reduce exposure” without explaining evidence impact to IR lead  
