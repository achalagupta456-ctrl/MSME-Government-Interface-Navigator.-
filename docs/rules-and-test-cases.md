# Navi — MSME Voice & Document Verification: Rules and Test Cases

## Product boundary
One independent voice-first MSME intake and document text-consistency tool. Not a government website, registration portal, authorised filing service or legal adviser. The former three-link Udyam source directory is removed from the interface.

## Voice intake
Browser Web Speech API recognition is attempted where supported. Locale options are offered, but availability and accuracy depend on browser, device, language and microphone permission. A typed transcript remains available as fallback. Candidate extraction uses limited keyword patterns for English, Hindi and Marathi and must be reviewed by the user. Browser speech synthesis provides optional read-aloud.

## Document intake and comparison
TXT, Markdown, CSV and text-based PDF extraction are supported. Scanned-image OCR is not. Selected non-sensitive business fields are checked for literal text presence in extracted content. A match is not document authentication, legal validation or government verification. Do not use identity documents or enter Aadhaar, PAN, GSTIN, OTP or bank details.

## Indicative classification ceilings
Effective 1 April 2025: Micro ≤ ₹2.5 crore investment and ≤ ₹10 crore turnover; Small ≤ ₹25 crore and ≤ ₹100 crore; Medium ≤ ₹125 crore and ≤ ₹500 crore. Both criteria apply. Output is indicative only.

## Deterministic scenario suite
1. **Changed business facts:** UAM / EM-II must route to migration / re-registration review.
2. **Missing information:** missing required intake fields must block a clean readiness status.
3. **Ambiguous eligibility:** unknown GST applicability must remain unresolved and trigger official review.
4. **Requirement not met:** PAN unavailable must stop the clean pathway and trigger clarification.
5. **Human escalation:** unclear legal form and Aadhaar-holder role must both trigger human review.

The UI exposes individual checks and a Run all five checks action. PASS/FAIL evidence is recorded locally. These are code-path checks, not independent policy decisions, usability testing or microphone benchmarks.

## Audit and scope
Audit evidence is local to the browser session and not tamper-proof. No government API, identity verification, document authenticity verification or application submission is implemented.
