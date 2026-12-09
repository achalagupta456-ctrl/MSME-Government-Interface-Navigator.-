# MSME Government Interface Navigator

A voice-first, single-journey prototype that helps an Indian micro/small business prepare for **Udyam Registration**. It collects business facts, applies transparent readiness checks, flags unknowns and exceptions, and prepares a mock hand-off pack. It does not submit anything to a government portal or claim registration/approval.

## Run
Open `index.html` in a modern browser. Voice input uses the browser Web Speech API where supported; text entry always remains available. The demo is client-side and uses fictional data only.

## Demo journey
1. Select or enter the business profile.
2. Answer the questions about legal form, existing Udyam/UAM registration, Aadhaar role, PAN/GST status, investment and turnover.
3. Review the readiness decision, checklist, unresolved issues and mock application summary.
4. Export a JSON readiness pack for review/escalation.

## Safety and scope
- This is a prototype, not a government service, legal opinion, eligibility guarantee or filing agent.
- Never enter Aadhaar, PAN, GSTIN, OTP, bank details or other sensitive identifiers. The prototype deliberately does not request or store them.
- The actual Udyam portal verifies identity and pulls linked data. This prototype cannot verify those records.
- Unknown, conflicting or borderline facts are not silently treated as compliant; they are marked for human/official clarification.
- No application is submitted. Continue only through the official portal after independently checking current requirements.

## Official references
- [Udyam Registration Portal – Important to Know](https://udyamregistration.gov.in/Important.aspx)
- [Official new registration form](https://udyamregistration.gov.in/UdyamRegistration.aspx)
- [Ministry of MSME portal](https://udyamregistration.gov.in/)

The official portal states registration is free, paperless and self-declaration based; Aadhaar is required, and PAN/GST-linked data is used as applicable. It also publishes the MSME thresholds effective 1 April 2025. See the official links above for current instructions.

## Project structure
- `index.html` – interface
- `styles.css` – responsive styling
- `app.js` – deterministic rules, voice input, checklist and export
- `docs/rules-and-test-cases.md` – rule notes and demo scenarios

## Important threshold note
Effective 1 April 2025, the published ceilings are:
- Micro: investment ≤ ₹2.5 crore **and** turnover ≤ ₹10 crore
- Small: investment ≤ ₹25 crore **and** turnover ≤ ₹100 crore
- Medium: investment ≤ ₹125 crore **and** turnover ≤ ₹500 crore

Classification uses a composite criterion; crossing either ceiling can move an enterprise upward. This demo uses these ceilings only as a screening aid. The official portal's linked government records and applicable rules determine actual treatment.
