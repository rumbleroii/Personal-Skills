# HIPAA rules & safeguards (reference)

## The three operational rules

| Rule | Protects | Core duty |
|---|---|---|
| **Privacy Rule** | PHI use/disclosure | When PHI may be used/shared; individual rights; minimum necessary |
| **Security Rule** | ePHI | Admin / physical / technical safeguards; risk analysis |
| **Breach Notification Rule** | Unsecured PHI breaches | Assess + notify individuals, HHS, media (as applicable) |

HITECH / Omnibus: **business associates are directly liable** for many Security Rule and some Privacy provisions.

---

## Privacy Rule (essentials for builders)

### Permitted uses/disclosures (high level)

Common pathways (each has conditions): treatment, payment, health care operations; with authorization; required by law; public health; etc. Product features that export/share PHI need an explicit legal basis + UX (consent/authorization) where required.

### Minimum necessary

Make reasonable efforts to limit PHI used/disclosed/requested to what is needed for the purpose.

**Often does NOT apply to:** disclosures to/from a provider for **treatment**; disclosures to the individual; uses/disclosures per valid authorization; certain required-by-law / HHS oversight cases.

**Engineering translation:**

- Role-based data views  
- Field-level API responses  
- No “select * from patients” in admin tools by default  
- Document when full record access is justified  

### Individual rights (CE obligations; BA may support)

- Access / copies of PHI (incl. electronic)  
- Amendments  
- Accounting of certain disclosures  
- Privacy notice (CE)  
- Restriction / confidential communication requests (as applicable)  

Build product hooks (export, amendment workflow) when the app is system-of-record for a CE.

### Marketing, sale of PHI, tracking

OCR has warned that **website/app tracking technologies** on regulated entity properties can disclose PHI to ad/tech vendors. Authenticated patient/staff apps and disease-specific apps are high risk for pixels/SDKs.

**Default for this stack:** no ad trackers on PHI surfaces; review every analytics SDK.

---

## Security Rule — safeguard categories

### Administrative

| Area | Practices |
|---|---|
| Risk analysis & management | Inventory ePHI systems; threats/vulns; prioritize remediations; revisit on major changes |
| Workforce security | Onboarding/offboarding; sanctions; least privilege |
| Information access management | Policies for who gets access; approval process |
| Security awareness training | Phishing, device handling, incident reporting |
| Security incident procedures | Detect, report, respond (ties to breach rule) |
| Contingency plan | Backups, disaster recovery, emergency mode ops; test restores |
| Business associate oversight | BAAs; evaluate vendors; flow-down to subcontractors |
| Evaluation | Periodic technical/non-technical evaluation of safeguards |

### Physical

| Area | Practices |
|---|---|
| Facility access | Data centers usually via cloud provider (covered in their attestations + your BAA) |
| Workstation security | Screen locks, clean desk for staff portals, privacy for clinical workstations |
| Device & media controls | Full-disk encryption, MDM, remote wipe, secure disposal; no uncontrolled USB dumps of ePHI |

For SaaS: your residual physical duties are mostly **endpoints, offices, and media you control**.

### Technical

| Standard | Practices |
|---|---|
| Access control | Unique user id; emergency access procedure; auto logoff; encryption/decryption |
| Audit controls | Record/examine activity in systems with ePHI |
| Integrity | Protect ePHI from improper alteration/destruction |
| Person/entity authentication | Verify identity (passwords + MFA for workforce) |
| Transmission security | Integrity controls + encryption for outbound ePHI |

**Addressable vs required (current rule):** some specs (notably encryption) are “addressable” — you must implement, or document equivalent alternative + rationale. **For this product skill: implement encryption and MFA**; do not skip via documentation shortcuts.

**Pending NPRM (Jan 2025):** may eliminate addressable/required split and mandate encryption, MFA, inventories, scanning cadences, etc. Track finalization; design as if those become mandatory.

---

## Breach Notification Rule (essentials)

See [breach-incident.md](breach-incident.md) for playbooks.

- **Breach:** impermissible Privacy Rule use/disclosure that compromises PHI (presumed breach unless low-probability assessment documented).  
- **Unsecured PHI:** not rendered unusable/unreadable/indecipherable per HHS guidance (encryption or destruction).  
- **CE notices:** individuals ≤ 60 days; HHS ≤ 60 days if ≥500; media if ≥500 in a state/jurisdiction; <500 to HHS annually.  
- **BA notices:** notify the CE without unreasonable delay and no later than 60 days after discovery (BAA may require faster).  

Encryption does not mean “ignore incidents” — it may affect whether notification is required for *unsecured* PHI.

---

## Documentation culture

HIPAA expects **written policies/procedures** and evidence:

- Risk analysis reports  
- Training records  
- BAAs  
- Incident tickets + assessments  
- Access reviews  
- Backup/restore tests  

Code implements controls; **compliance owns the binder**. Agents must call out missing program artifacts.
