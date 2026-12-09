# Navi — MSME Readiness Navigator

An independent, voice-first prototype that helps small businesses organise information for the Udyam Registration journey. Navi offers multilingual browser speech input, transcript review, basic field suggestions, an indicative readiness screen, document text extraction, official-source links, scenario checks and a local audit export.

**Navi is not a government website, Ministry of MSME service, authorised filing agent or legal adviser.** It is not affiliated with or endorsed by the Government of India. The interface uses its own identity and deliberately avoids government emblems, seals, flags, ministry marks or official-looking insignia.

## Open the demo locally
Open `index.html` in a modern browser. For microphone access and speech recognition, use a supported browser such as Chrome and grant microphone permission. If speech recognition is unavailable, type or paste a transcript instead.

## Voice interaction
- Select English (India), Hindi, Marathi, Bengali, Tamil, Telugu, Gujarati, Kannada or Punjabi.
- Start and stop speech input; review the transcript before extracting candidate facts.
- Optional read-aloud guidance uses browser speech synthesis.
- Lightweight keyword extraction recognises selected English, Hindi and Marathi phrases. It is not a robust multilingual language model; manually verify every suggested field.
- Actual speech recognition support and accuracy vary by browser, device, language and ambient conditions.

## Included demo capabilities
1. Voice-first intake and transcript review.
2. Five deterministic scenario checks: changed facts, missing information, ambiguous GST applicability, PAN unavailable and human escalation.
3. Text extraction from TXT, Markdown, CSV and text-based PDF files. Scanned-image OCR is not included.
4. Curated official-source index linking to the actual Udyam portal.
5. Local browser audit trail and downloadable JSON evaluation evidence.
6. Indicative classification screening using published thresholds. Not an official eligibility determination.

## External reference destinations
- [Registration guidance and requirements](https://udyamregistration.gov.in/Important.aspx)
- [Start a new registration](https://udyamregistration.gov.in/UdyamRegistration.aspx)
- [Registration information](https://udyamregistration.gov.in/)

These destinations are maintained by the Udyam Registration portal. Navi uses independent labels and styling and opens them as external resources; they are not pages created or operated by this project.

## Safety and scope
- Use fictional/demo facts only.
- Never enter Aadhaar, PAN, GSTIN, OTP, bank details or other sensitive identifiers. Do not upload identity documents.
- The app does not validate identity, access government databases, submit forms or guarantee registration/eligibility.
- Unknown, conflicting or borderline facts are flagged for official/human review.
- Text extraction occurs in the browser; uploaded document content is not sent to a server by this static prototype. Only document metadata is included in the audit export.
- The audit trail is local to the browser session and is not tamper-proof or server-side.

## MSME classification screening thresholds
Effective 1 April 2025, published ceilings are:
- Micro: investment ≤ ₹2.5 crore and turnover ≤ ₹10 crore.
- Small: investment ≤ ₹25 crore and turnover ≤ ₹100 crore.
- Medium: investment ≤ ₹125 crore and turnover ≤ ₹500 crore.

Both investment and turnover criteria apply. The prototype is a screening aid only; the applicable rules and linked government records determine actual classification.

## GitHub Pages
A GitHub Actions deployment workflow is included at `.github/workflows/pages.yml`. In the repository, open **Settings → Pages → Build and deployment → Source** and select **GitHub Actions**. The workflow will then deploy the root static site on pushes to `main`. GitHub Pages makes the demo publicly accessible; keep sensitive information out of the repository.

## Project structure
- `index.html` — Navi interface
- `styles.css` — independent visual identity and responsive layout
- `app.js` — voice interaction, intake rules, source index, extraction, scenario tests and audit export
- `docs/rules-and-test-cases.md` — source notes, scenario expectations and limitations
- `.github/workflows/pages.yml` — GitHub Pages deployment
