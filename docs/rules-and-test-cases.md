# Navi — MSME Readiness Navigator

Independent, voice-first demonstration interface for preparing a user to understand the Udyam Registration journey. This is not a government service, portal, authorised filing service or legal advice.

## Identity and visual design
Navi uses its own name, lettermark, violet/navy/mint palette and conversational layout. It intentionally does not use the Indian national emblem, Ashoka Chakra, national flag, ministry logo, government seals or visual language intended to suggest government ownership. Government references are clearly labelled as external official links.

## Voice interaction
- Browser Web Speech API speech recognition, with language selection for Indian English, Hindi, Marathi, Bengali, Tamil, Telugu, Gujarati, Kannada and Punjabi.
- Interim/final transcript display, start/stop controls and manual text fallback.
- Optional browser speech synthesis reads back guidance.
- Lightweight keyword extraction suggests form fields from English, Hindi and selected Marathi code-mixed phrases. The user must review all suggested values.
- Speech recognition support and accuracy vary by browser/device. No benchmarked multilingual accuracy claim is made.

## Document extraction
- TXT, Markdown, CSV and text-based PDF extraction in the browser.
- Scanned-image OCR is not implemented.
- Use fictional, non-sensitive documents only. Do not upload Aadhaar, PAN, GSTIN, OTP or bank details.

## Official references
- [Udyam portal – Important to Know](https://udyamregistration.gov.in/Important.aspx)
- [Official new registration form](https://udyamregistration.gov.in/UdyamRegistration.aspx)
- [Udyam Registration portal](https://udyamregistration.gov.in/)

The portal's published guidance says registration is free, paperless and based on self-declaration; Aadhaar is required; PAN/GST-linked information is used as applicable; and UAM/EM-II holders follow the relevant re-registration route. Verify the live official portal before acting.

## Five deterministic demonstration scenarios
1. Changed business facts: UAM/EM-II changes the pathway to migration/re-registration review.
2. Missing information: required missing facts are shown and a clean readiness status is blocked.
3. Ambiguous eligibility: unknown GST applicability remains unresolved and is escalated.
4. Requirement not met: PAN unavailable triggers stop and official clarification.
5. Human escalation: unclear legal form and Aadhaar role require a human reviewer.

The scenario runner records expected/actual outcomes and simple PASS/FAIL checks. These are functional checks only, not independent user testing or voice-language accuracy evaluations.

## Classification screening thresholds
Effective 1 April 2025, published ceilings are:
- Micro: investment ≤ ₹2.5 crore and turnover ≤ ₹10 crore.
- Small: investment ≤ ₹25 crore and turnover ≤ ₹100 crore.
- Medium: investment ≤ ₹125 crore and turnover ≤ ₹500 crore.

Both criteria apply. This prototype is a screening aid only; official classification depends on the applicable rules and linked government records.

## Audit trail and limitations
A browser-session event log records actions, timestamps, scenario results and document metadata. JSON evidence can be exported. The log is local, not tamper-proof and not server-side. No identity verification, live government API, secure back-end, official submission, scanned OCR or benchmarked speech evaluation is implemented.
