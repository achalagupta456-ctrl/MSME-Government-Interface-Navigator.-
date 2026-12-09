# Rules, source notes and demo cases

## Scope
One journey only: **new Udyam Registration**. The app is a local prototype. It does not access government APIs, validate Aadhaar/PAN/GSTIN, store identifiers, upload documents, or submit forms.

## Official source basis checked for this prototype
1. [Udyam portal – Important to Know](https://udyamregistration.gov.in/Important.aspx)
   - Registration is free, paperless and based on self-declaration.
   - No documents/proofs are required to be uploaded in the portal's described process.
   - Aadhaar is required. The portal describes the relevant Aadhaar holder by legal form: proprietor, managing partner, Karta; for companies/LLPs/cooperative societies/societies/trusts, the organisation or authorised signatory provides GSTIN and PAN along with Aadhaar.
   - PAN and GST-linked investment/turnover details are taken from government databases; GSTIN requirements are subject to applicability under the CGST Act and notified rules.
   - No enterprise shall file more than one Udyam Registration. UAM / EM-II holders need to follow the migration/re-registration route rather than the new-enterprise route.
   - Classification ceilings effective 1 April 2025:
     - Micro: investment ≤ ₹2.5 crore and turnover ≤ ₹10 crore
     - Small: investment ≤ ₹25 crore and turnover ≤ ₹100 crore
     - Medium: investment ≤ ₹125 crore and turnover ≤ ₹500 crore
2. [Official Udyam registration form](https://udyamregistration.gov.in/UdyamRegistration.aspx)
3. [Official registration application PDF](https://udyamregistration.gov.in/docs/UdyamApplication.pdf)
4. [Official circular, 24 October 2025](https://udyamregistration.gov.in/docs/Circular_reverse_24102025.pdf) confirms the enhanced thresholds apply from 1 April 2025.

## Deterministic screening rule in app
- Micro when both inputs are within micro ceilings.
- Else Small when both are within small ceilings.
- Else Medium when both are within medium ceilings.
- Else above the published Medium ceilings.
- Missing/negative financial inputs are not classified.
This is only a transparent screening aid. It is not the portal's official classification engine. The official process relies on government-linked records and applicable rules; the tool must not overstate certainty.

## Exception rules
- Existing Udyam: stop new-registration path; check existing registration/update route.
- UAM / EM-II: flag migration route; do not pretend this is a new registration.
- Unknown previous registration, legal form, PAN, GSTIN applicability or Aadhaar-holder role: unresolved, human/official review.
- PAN reported unavailable: stop and seek official clarification; do not imply successful readiness.
- GSTIN status no / exempt / unsure: applicability must be checked under the CGST Act and current notifications; no self-certified exemption conclusion.
- Missing intake facts: no readiness decision.
- Above Medium ceilings: flag for official review; do not claim a final legal status.

## Suggested demo cases
1. **Pathway changes:** same facts but change prior registration from “No Udyam/UAM/EM-II” to “Has UAM/EM-II”; output changes from new-registration screening to migration-route escalation.
2. **Missing information:** leave PAN, GSTIN or financial inputs blank; output identifies missing facts and blocks a clean readiness outcome.
3. **Ambiguous eligibility:** select “Unsure if applicable” for GSTIN; tool marks applicability unresolved rather than treating it as exempt.
4. **Does not meet requirement:** report PAN unavailable; tool flags stop / official clarification.
5. **Human escalation:** choose “Other / unsure” legal form or unknown Aadhaar holder role; hand-off contains the reason for review.

## Known limitations / next build
- Voice input depends on browser Web Speech API support; Hindi recognition is configured, with manual transcript review. Code-mixed recognition and multiple Indian languages need testing on real devices.
- Keyword prefill is a convenience only and must be manually checked. It is not an NLP entity extractor.
- No OCR/document upload or retrieval-augmented live source refresh is implemented yet.
- Add versioned source snapshots, rule tests, privacy/security review, latency/cost instrumentation and language-level evaluation before presenting this as production-ready.
- Any production implementation should preserve a deterministic rules engine separate from generated explanations and retain an auditable source/version trail.
