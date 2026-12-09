# Navi — MSME Voice & Document Verification

https://achalagupta456-ctrl.github.io/MSME-Government-Interface-Navigator.-/?utm_source=chatgpt.com - Access the tool

Navi is an independent browser-based preparation tool for micro, small and medium enterprises. One integrated workflow combines voice-first business intake, a reviewable transcript, indicative readiness checks, document text extraction and text-consistency comparison.

**Navi is not a government website, registration portal, authorised filing service or legal adviser.** It is not affiliated with or endorsed by the Government of India or the Ministry of MSME. The three former Udyam destination links are not part of this interface; this is a self-contained preparation tool, not a portal-link directory.

## Run locally
Open `index.html` in a modern browser. Speech recognition generally requires a supported browser (commonly Chrome), microphone permission and a secure context such as HTTPS or localhost. If recognition is unavailable, type or paste a transcript.

## Capabilities
- Voice input with language selection, interim/final transcript, start/stop controls and manual text fallback.
- Lightweight candidate-field extraction from selected English, Hindi and Marathi phrases. This is keyword matching, not robust multilingual understanding; review every suggested field.
- Optional read-aloud guidance using browser speech synthesis.
- Text extraction for TXT, Markdown, CSV and text-based PDF. Scanned-image OCR is not included.
- Compare extracted text with non-sensitive intake facts: business name, legal structure, activity, financial year, investment and turnover.
- Five deterministic scenario checks and a **Run all five checks** suite with PASS/FAIL evidence.
- Downloadable readiness summary and local audit/evaluation evidence.

## Document comparison limitations
A match means only that the entered text appears in the extracted text. It does not authenticate a document, verify a value, confirm legal compliance or establish that a document is genuine. Use fictional or appropriately redacted demo files only.

## Safety and privacy
Never enter Aadhaar, PAN, GSTIN, OTP, bank details or upload identity documents. The static prototype does not verify identity, access government databases, submit forms or guarantee eligibility/registration. Text extraction occurs in the browser. The audit trail is local to the browser session and is not tamper-proof or server-side.

## Indicative MSME classification
Published ceilings effective 1 April 2025:
- Micro: investment ≤ ₹2.5 crore and turnover ≤ ₹10 crore.
- Small: investment ≤ ₹25 crore and turnover ≤ ₹100 crore.
- Medium: investment ≤ ₹125 crore and turnover ≤ ₹500 crore.

Both investment and turnover criteria apply. This is a preliminary screen only, not an official classification or eligibility decision.

## Five scenario checks
1. Changed facts: existing UAM / EM-II changes the pathway to migration / re-registration review.
2. Missing information: incomplete intake blocks a clean readiness status.
3. Ambiguous GST: unknown GST applicability remains unresolved.
4. PAN unavailable: the flow stops for official clarification.
5. Human escalation: unclear legal form and Aadhaar-holder role require review.

The in-app suite checks these expected outcomes. These deterministic software checks are not independent usability tests or speech-recognition accuracy benchmarks.

## GitHub Pages
The workflow is `.github/workflows/pages.yml`. Repository Pages must be enabled with **Settings → Pages → Build and deployment → Source: GitHub Actions**.
