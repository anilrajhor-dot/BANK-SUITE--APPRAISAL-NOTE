# MSME Credit Appraisal, Bank Suite Appraisal Note & DPR Suite (Banker edition)

**v3.15.0** - Quick screening form now also takes KYC and registration details (PAN, GSTIN, Udyam, CIN / LLPIN; for up to three promoters name, PAN, DIN, Aadhaar last 4 digits, passport, address) and the KYC documents received. Promoter profile and KYC print on the Appraisal Note; identity numbers are partly hidden on the bank proposal summary and copied text. **v3.14.1** - promoter and business profile. **v3.14.0** - Quick screening form.
**v3.4.0** - accept or amend each imported Bank Pack figure, with a log.

**v3.3.0** - Bank Pack import shows a preview first, keeps the figures as received, lists changes, can be undone, and stays unverified until you mark it verified.

**v3.2.1** - reads the CMA file (Sample_CMA_File.json) and offers its figures as drivers, after your confirmation.

**v3.2.0** – see in-app Help > What is new.
- **v1.3.1 adds:** automatic assessment of export (PC, FBP) and LC / BG limits against indicative need, contingent-liabilities note, and a printable Sanction Terms & Conditions page.
- **v1.3.0 adds:** Portfolio & Review (all cases, DSCR / rating / EWS, loan-review checklist, CSV), Scenarios (best / base / worst, break-even chart, sales-fall the loan can absorb), backup sharing to Google Drive, installable offline app.

Offline appraisal workbench for bankers and consultants (amounts in Rs lakhs): project cost and means of
finance, driver-based projections, working capital (Nayak / Tandon I and II / drawing-power basis),
monthly term-loan schedule with subsidy and CGTMSE, DSCR, covenants and early-warning, indicative rating,
SWOT, CMA Forms I-VI and bankable DPR for print or PDF.

- **Imports the borrower's Bank Pack** (from the MSME Books app) and fills the historical columns,
  then shows the borrower's annexures (debtors, creditors, stock, fixed assets, loans) for checking
- **v1.2.1 adds export-finance interest and a DSCR sensitivity.** **v1.2:** Facility, Export & KYC window (MSME category, PC / FBP, LC / BG and fees, KYC and rating details, monitoring, holding-period and MPBF alerts), memo lines in historical accounts, bank name and sign-off on reports, borrower's cash-flow / funds-flow / GST / TDS / BRS / depreciation / MIS statements from the Bank Pack
- Built-in help, voice, step-by-step lessons, two sample cases (can be deleted and reloaded)
- Update message appears automatically when a new version is published

Decision-support tool: sanction decisions rest with the competent authority under the bank's own policy.

Developed by Anil Sharma, Former General Manager, Central Bank of India. anilrajhor@gmail.com

## Publishing (GitHub Pages)
1. Upload ALL files (`index.html`, `banker-suite-version.json`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`) to the repository root.
2. Settings -> Pages -> Deploy from branch `main` / root.
3. New release: replace `index.html`, then raise `version` in `banker-suite-version.json`.

Try it: Cases and Import -> Choose Bank Pack file -> `sample/Sample_Bank_Pack.json`.

## v1.4.0
New tools added; see the in-app Help > What is new.

## v3.2.0 additions
- **Google Drive auto-backup** (Share tab): paste your own Google OAuth Client ID once; add the GitHub Pages address as an authorised JavaScript origin.
- **Restore full backup** and **One-tap import** (Bank Pack, case file, backup). On Android, with the app installed to the Home screen, Share from WhatsApp → Banker Suite (uses `share_target` in `manifest.webmanifest` and `sw.js`).

## v3.2.0
- **Complete ratio set** (Statements → Ratios and CMA annexures), **charts**, director PAN / passport fields, **inter-company balances**.
