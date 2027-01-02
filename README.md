# MSME Credit Appraisal, Bank Suite Appraisal Note & DPR Suite (Banker edition)

**v3.43.0** - Several customer input forms (Excel or CSV) can now be uploaded together on the Input file page; each file becomes its own case, and a bad file does not stop the others. New page Group / sister concerns: tick the cases of related firms, choose the year of each, enter the money the firms owe each other, and see the firms side by side, added up, and combined after removing inter-firm items (TOL/TNW, current ratio, interest cover, simple DSCR, debtor/creditor/stock days), with a group checklist. The page warns when a firm's balance sheet does not tally or the years differ. No existing calculation changed.

**v3.42.6** - Sample Bank Pack, sample CMA file and the embedded sample pack B11 are made again from MSME Books 1.34.4, whose demo books show depreciation of Rs 6.86 lakh and an income tax provision of Rs 0.90 lakh. Sales Rs 42 lakh; profit after tax about Rs 2.69 lakh. No calculation changed.

**v3.42.5** - The in-app company-results samples B5 (strong) and B6 (weak) now reconcile: reserves move by the year's profit and the balance sheet still balances. No calculation changed.

**v3.42.4** - Spreadsheets or Word files that expand beyond 60 MB, or hold over 3,000 parts, are refused. The security policy no longer allows eval and the page can reach only Google sign-in and Drive (inline scripts are still allowed). The Samples page hides consultant and bank-officer groups from the owner role. Sample trial balance carries its note inside the file. Sample company results have a reserves note that ties and an inventory split. The embedded bank-officer sample pack matches the Sample Bank Pack. No calculation changed.

**v3.42.3** - Sample Bank Pack and sample CMA file made again from MSME Books 1.34.3, whose demo business now posts depreciation (Rs 6.86 lakh) and income tax (Rs 1.30 lakh). Sales Rs 42 lakh, profit after tax about Rs 2.29 lakh. No calculation changed.

**v3.42.2** - The sample Bank Pack and sample CMA file are made again from one version of MSME Books (1.34.2), so their balance sheet, drawing power and profit agree. Sample notes updated.

**v3.42.1** - The PIN screen makes you wait after five wrong tries (a PIN is a screen lock, not encryption). The install manifest offers sharing only for .json files, which is what the app opens.

**v3.42.0** - Security and sample fixes: imported files cannot carry scripts through photos or ids; backups restore only listed settings and now include the bank norms library; one-tap restore and Drive backup use the same format; files over 30 MB refused; install health warning; stock adjustment sign corrected; Samples 3 and 4 balance; samples fill every menu on first run; withdrawal unit never auto-confirmed; norm notes up to 1,500 characters; EMI accepts 0%.

**v3.41.1** - Disclosure and packaging only, no calculation changes. Unverified-norms banner on bank pages, TNW 0 shown as not specified, CGTMSE 500 lakh notes marked historical, sample trial balance and bank pack notes, known limitations on the Help page.

**v3.41.0** - Every working menu of the four sample cases now has sample data (early-warning, visit report, security, NPA/SMA, LC/BG register, document checklist, GST by month, annual review, follow-up tracker). Each menu has a button to restore it; sample cases have a Restore all menus button.

**v3.40.0** - Older cases whose withdrawal figure was entered as an amount are flagged on the Covenants page and when the case opens; until confirmed as a percentage of profit after tax, a figure above 100 is not used (25 is used). Help wording corrected.
**v3.39.0** - Withdrawal permission is one unit only, a percentage of profit after tax (0 to 100). A backup carrying a check code is refused if it cannot be verified; the app never says verified unless it was. Restores that replace cases warn that enclosure files stay stored; session-only cases erase their files; the move of old files to a case ID is retried. CGTMSE source note names the cgtmse.in home page.
**v3.38.0** - A limit typed in the sanction letter can never exceed the assessed limit; wrong or imported letter figures fall back to the appraisal. Enclosure files belong to a case ID so a new case with an old name never picks up old files; copies and removals are checked. One-tap restore verifies the check code or says it could not. More number boxes checked (margins, withdrawal, facility days, utilisation, project and history figures); stressed driver values are saved with a warning. Stock statement checks its figures and explains how it differs from the projection. CGTMSE cover uses the fee base in both modes. Restore guidance also on the Cases page.
**v3.37.0** - An exception above the gap needs a written reason; a limit typed in the sanction letter above the gap is refused unless an exception is approved; out-of-date letter limits are flagged; excess warning is year-wise; the stock statement sets creditors above stock against debtors; raw material under LC capped; Hybrid cover uses the fee's base; number boxes checked by unit; kept samples keep enclosures, copies copy them, leftover files can be deleted from the Cases page, a broken enclosure store is repaired; restore routes described exactly; service worker caches only good responses.
**v3.36.0** - The working-capital limit is never above the gap in any year unless an exception with a reason is approved; borrowing is also held to the drawing power. Tandon II deducts raw material under LC as in Form V. Creditors above stock are set against debtors in drawing power. Old cases move the CGTMSE ceiling from 500 to 1,000 lakh; Hybrid applies the ceiling before collateral. A wrong number entry is blocked, not saved as zero. Google sign-in allowed by the security policy. Deleting a case also deletes its enclosures after a warning. Restore routes explained.
**v3.35.0** - Form V no longer cuts the MPBF by cash and borrowing; headline follows the chosen method with the lower of Tandon I, II and the gap as reference; excess-limit warning in sanction and note; debtors in drawing power capped at 90 days; DSCR average total over total; CGTMSE ceiling Rs 10 crore and relabelled; wrong number entries are marked; portrait/landscape print with page numbers; apostrophe escaping and a content security policy; warning before deleting a case with enclosures; restore guidance.
**v3.34.0** - One definition each: DSCR (PAT + depreciation + term-loan interest over term-loan principal + interest), drawing power, working-capital borrowing limited to the gap; SMA/NPA dates from the due date; damaged saved data can be saved from the Share page.
**v3.33.0** - Trust fixes: backup now holds bank norms, branch settings and scheme limits with a check code; damaged saved data is kept and warned about, never silently replaced; CSV downloads neutralise spreadsheet formulas.
**v3.32.2** - Beginner journey: slim guide bar so the page stays visible while it speaks, and the page scrolls to the part for each step.
**v3.32.1** - Beginner journey fix: Start now opens the first page at once instead of staying on the Start page.
**v3.32.0** - New Beginner journey in the menu: spoken, step-by-step path that opens each page in the right order, with steps for bank officers, consultants and business owners.
**v3.31.0** - Help now asks Do you want to do this now? after an answer. Tap Yes and the app opens that page with its step-by-step guide.

**v3.30.5** - Home now has Send this case to the bank (consultant) and Received a case from a consultant (bank officer). Both lead to the encrypted case file page, which now begins with simple steps. On one device the case is already shared between the two views; between devices it travels as the encrypted file.

**v3.20.0** - New menu group "Sample material for testing": 31 demo files in the exact upload formats (banks' norms, consultant full data, quick decision data, bank officer documents, blank bank forms). Each has a heading with its name, why it is needed, where to upload it and what you should see. Some are perfect and some are lacking or wrong on purpose. Includes Try it now, ZIP download and Remove demo data. The files are built into index.html. Fixed: a new unit entered with sales in lakh now gets its capacity worked out; the missing-year error names the year.

**v3.19.0** - Four additions: load many banks' norms from one Excel or CSV sheet; a follow-up tracker for each bank and borrower; a government scheme check (CGTMSE, MUDRA, PMEGP, Stand-Up India) with editable rules; and filling a bank's own blank form (Excel, Word or CSV). **v3.18.0** - Consultant desk, all-borrowers verdict page, Apply this change with Undo. **v3.17.0** - Instant verdict. **v3.16.1** - user choice visible.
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

Developed by Anil Sharma, Former General Manager, Central Bank of India. 

## v3.47.0 (29 Dec 2026)
- The app opens on a guided workflow for the consultant: 1 enter the borrower and send the first letter with the Minimum form; 2 upload the form the party returns; 3 read the in-principle result and decide; 4 send the detailed letter with the blank full formats; 5 upload the full form, GST returns, ITR summary and bank statements; 6 process the case; 7 prepare the final proposal and send it to the bank.
- New page 17, Final proposal to the bank. It is built from the case: covering letter, borrower, partners, proposal, financials, document verification, security, assessment, terms, points to note and enclosures. Every part, every table and the covering letter can be edited, hidden or reset, and you can add sections of your own.
- The proposal can be sent from the phone share sheet (covering letter with Word, PDF and Excel) or downloaded as Word, PDF, Excel or CSV. A web page cannot press Send for you or attach files to an e-mail by itself.
- Letters to the borrower are kept separately for each stage, so your edits are not lost when you change stage.
- The send step is marked done after a successful share. It can also be marked by hand.
- The PDF is plain English text only (no Hindi or Punjabi).
- No calculation changed.

## v3.46.2 (29 Dec 2026)
- Send page: one large button, Send the letter with the enclosures, opens the phone share sheet with the letter and every file of the chosen stage together (2 files for stage 1, 8 for stage 2). The letter is also copied. If the phone cannot share files, the files are saved as one ZIP and the e-mail is opened.
- A web page cannot press Send for you. You choose Mail or WhatsApp and the person in the share sheet and tap Send there.
- No calculation changed.

## v3.46.1 (29 Dec 2026)
- The send page asks whether you are sending as a consultant or as a bank officer. Consultant letters call the first result your own indication, which is not a sanction and does not bind any bank, and the bank to approach is optional.
- No calculation changed.

## v3.46.0 (29 Dec 2026)
- Page 16, Full data: ITR, GST returns, bank statements. Upload the three sets (Excel, CSV or Word formats are built in) and see a light for sales against ITR and GST, GSTR-1 against GSTR-3B, late filing, credit claimed against GSTR-2B, cash deposits, round-figure credits, same-day money in and out, returned cheques, loan instalments not declared, overdrawn days and projected growth. It reads the findings aloud and saves them as Excel or Word.
- Page 1c, Send formats and letter: stage 1 (minimum data for the in-principle approval) or stage 2 (full data). Fill the e-mail and mobile number, then open e-mail or WhatsApp with the letter ready, share the letter and files together from the phone, or save all files as one ZIP.
- A web page cannot attach files to an e-mail or a WhatsApp message by itself or send for you. The share button does it in one step when the phone allows it.
- PDF and photo files cannot be read. Use Excel or CSV from the GST portal and net-banking.
- sample/ has the GST returns, ITR summary and bank statement formats (blank and example, Excel). The CSV and Word versions are downloaded from inside the app.
- No calculation changed.

## v3.45.1 (29 Dec 2026)
- Minimum form for an in-principle approval, in Excel, CSV and Word (blank and example): only firm details, three years of accounts, partners with net worth, collateral, existing loans and the loan wanted. Other documents are asked for only after the bank agrees in principle. Buttons are on the Input file page.
- The upload accepts a form that has only these rows.
- The interest rate on the approval note now reads the term-loan rate of the case.
- sample/ has Minimum_Input_Template and Sample_Minimum_Input in the three formats.
- No calculation changed.

## v3.45.0 (29 Dec 2026)
- New page '15 · In-principle approval (amount and conditions)'. It works out the largest term loan the case supports (cash flow DSCR, TOL/TNW, current ratio, promoter margin, collateral cover, the chosen bank's norms) and the working-capital limit as assessed, then writes an in-principle approval note in a fixed format with numbered conditions. Print it or download it as Word.
- The Customer Input file (Excel, CSV and now Word) has a new Section F: firm details, up to five partners / directors with net worth, up to five collateral items, existing bank facilities, and what the borrower wants. Upload one or many files as before. Word forms (.docx) can be uploaded.
- The result is indicative. A sanction is issued only by the competent authority.
- sample/ has the new Customer_Input_Template and Sample_Customer_Input in Excel, CSV and Word.
- No existing calculation changed.

## v3.44.2 (29 Dec 2026)
- E-mail address removed from the footer, About and Help.
- A 'What is new' message appears once when a new version is opened (shown from the app itself, so it also works without internet). The pop-up 'New version available' still needs the app to be opened from the website.
- If the page cannot start, a message now says to open the app from the website link in Safari or Chrome, not from a file preview.
- Bank-norm reading no longer uses a feature that older iPhones cannot run.
- No calculation changed.

## v3.44.1 (29 Dec 2026)
- Extra conditions in the bank norms file. Rows with code NEW at the bottom let you add any condition of your own. In column B write: name | min or max | unit | optional measured figure, then each bank's value. The app creates the condition (or reuses one with the same name) and uses it in the bank match.
- No calculation changed.

## v3.44.0 (29 Dec 2026)
- Bank norms from a file. On the Bank policies page, download a blank or example format (CSV, Excel or Word), write each bank's conditions with one bank per column, and upload one file or many files at once. A bank with the same name and activity is updated; nothing else is deleted. Errors are listed with the bank and column.
- No calculation changed.

## v3.43.2 (29 Dec 2026)
- Excel of the financial statements. After loading a CSV or Excel form (single or many files) press 'Excel of financial statements (check and edit)'. The file has an Input sheet (same layout, can be uploaded again) and a Statements check sheet with liabilities, assets, the DIFFERENCE row and a TALLIES / short-by status. Edit the Input sheet until every year tallies, save and upload it again. Also offered on the Historical page when a balance sheet does not tally.
- No calculation changed.

## v3.43.1 (29 Dec 2026)
- Balance-sheet difference finder. If assets and liabilities do not match, the app shows the year, the amount, which side is short, the likely cause and numbered steps to correct it. A Read aloud button speaks it (English, needs a phone voice). Shown on the upload page (single and multiple files), the Historical page and the Health check.
- No existing calculation changed.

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


## v3.47.1
Help is now sorted by topic. Open Help > Ask Help, choose a topic, tap a question or type your own. All features of versions 3.43 to 3.47 are added, and the new pages have a This screen guide. No calculation changed. Files changed: index.html, sw.js, banker-suite-version.json, README.md.


## v3.47.2
New menu item **Borrowers: edit or delete**, near the top of the menu. For each borrower: change the name only; delete only GST, ITR and bank statements; delete all data but keep the name; or delete the name and all data (including saved enclosure files). **Delete all my borrowers** needs you to type DELETE. Files changed: index.html, sw.js, banker-suite-version.json, README.md.


## v3.47.3
Sample cases can no longer be deleted: the app says **Sample cases cannot be deleted**, and a missing sample is put back. Four new samples: SAMPLE 5 Gupta Plastics (eligible, in-principle stage), SAMPLE 6 Gupta Plastics (eligible, final sanction stage), SAMPLE 7 Kumar Trading Co (rejected, in-principle stage), SAMPLE 8 Kumar Trading Co (rejected, final sanction stage). **Keep as my own case** is now **Make my own copy**, so the sample stays. Files changed: index.html, sw.js, banker-suite-version.json, README.md.


## v3.47.4
Fixed the screen looking split in two on phones. The red and orange bars (backup reminder, storage warning, case problems) were pinned at the top and slid over the header while you scrolled. They now scroll with the page. On phones the header also scrolls away, so it no longer takes a third of the screen; the **Menu** button stays at the top right. Files changed: index.html, sw.js, banker-suite-version.json, README.md.


## v3.48.0
- **Master benchmark criteria** (page 14b, first card): one standard set of lending norms in the same form as a bank. A "Compare the case with" box (Quick form page, Bank policy match, Banks to approach) lets you choose master benchmark only, all banks only, or both. A case made from the Quick screening form shows its master-benchmark table straight away.
- **Letters**: choose First letter or Second letter; the blank formats and filled examples are attached automatically when you press Send. Nothing needs to be downloaded. Each enclosure has a tick box; the Quick Screening form can be added to the first letter.
- Files changed: index.html, sw.js, banker-suite-version.json, README.md.


## v3.48.1
Excel files made by the app (blank formats, filled examples, downloads) now use the standard Excel layout with shared text, column widths and a style sheet. Before, some phone previews (Files, Quick Look) showed them blank. Content unchanged. Files changed: index.html, sw.js, banker-suite-version.json, README.md.

## v3.49.1
In-principle approval now counts primary security as well as collateral: stock and book debts after the drawing-power margins, plus assets financed after the loan margin, with collateral added on top. Required cover is a setting (default 100% of the exposure). With CGTMSE cover chosen, an MSE with exposure up to Rs 500 lakh needs no collateral. Primary, collateral and total cover show in the approval, the Word file and the appraisal note.
Sample 4: its DSCR of 12 to 30 came from the inputs (term loan far too small for the profit), not from the formula. Inputs corrected; DSCR is now about 2.2 to 2.9. A warning appears when any year's DSCR is above 6.

## v3.50.0
Large year-to-year variations are highlighted green (favourable) or red (unfavourable) with the reason: sales, net profit, DSCR, current ratio, TOL/TNW, debtor days and stock days, and Year 1 sales against the last actual year. Shown in the in-principle approval, its Word and PDF file, and the credit appraisal note.

## v3.51.0
Green (favourable) and red (unfavourable) highlights, each with a reason: against the norm (master benchmark or chosen bank), year on year, projection against the last accounts, and form figures against GST, ITR and bank documents. Shown on the approval page and its Word and PDF file, the appraisal note, the quick-screening result, and the loan, projection and banks pages. New combined information form (Excel or CSV): Part A quick-screening data, Part B loan, partners, collateral and banking; upload once. Part B may be left empty. The separate forms still work. No Word version of the combined form.

## v3.52.0
The first and second letters now enclose the blank Combined Information Form and its filled example automatically, in the format chosen (Excel, CSV or Word). The combined form holds everything: Part A is the quick-screening data, Part B is the loan, partners, collateral, banking and the full-form details. It uploads from Excel, CSV or Word. The older minimum, full and quick forms can still be ticked as enclosures. The letter text refers to the combined form.

## v3.53.0
A PDF copy of the combined form can now be uploaded, as well as Excel, CSV and Word. It works for PDF copies made from the combined form with the table layout kept. Scanned papers, photos and PDFs printed from other layouts cannot be read, and the app says so.

## Version 3.54.0 (29 December 2026)

Nine corrections: (1) total outside liabilities include unsecured loans on every page; (2) land is never depreciated, with an optional box for land inside the existing net block; (3) DSCR adds back preliminary and pre-operative expenses written off; (4) in-principle security counts stock net of sundry creditors, then the margin; (5) an existing unit with blank future assumptions is projected from its latest accounts; (6) Turnover (Nayak) method: bank limit 20% of turnover (25% requirement, 5% borrower margin on top), never above drawing power; (7) the customer form accepts a cash-credit-only case (tenor 0) and calls an existing unit existing; (8) the appraisal note mentions CGTMSE only when cover is proposed, does not count the master benchmark as a bank, numbers sections in sequence and carries the signature block; (9) Tandon MPBF shows nil, and a warning appears when the projection is shorter than the loan tenor.

## Version 3.54.1 (29 December 2026)

Turnover method (Nayak Committee): requirement 25% of projected turnover, borrower's minimum margin 5%. Bank finance is the lowest of (a) 20% of turnover, (b) 25% of turnover less the borrower's actual net working capital (never taken below 5% of turnover), and the working-capital gap less the 5% margin, then capped at drawing power, so the limit is never the whole gap. Appraisal note: the master benchmark is not counted as a bank; methods are written in words; reference number and DD-MM-YYYY date; Prepared by, Recommended by and Sanctioned by blocks; new concerns for security cover below 1, projection shorter than the loan tenor and borrower margin below 5%. TOL/ATNW counts unsecured loans once on the bank-layout pages and in the fix suggestion. Growth taken from past accounts is kept between -10% and 15% a year. No e-mail address is printed.

## Version 3.55.0 (30 December 2026)

**GST and ITR in the Quick form.** The Quick screening form and the Combined Information Form now carry the GST returns (12 months, one month in each row) and the income-tax returns (3 assessment years, one year in each row), parts E and F, in RUPEES. The separate GST and ITR formats are still on the Full data page but are no longer enclosed by default. The first and second letters now ask for the figures in parts E and F, and the default enclosures are the Combined form (blank and example), plus the bank statement format in the second letter. When the case is created, the GST and ITR rows load into the Full data page and are checked against the accounts at once.

**Cross-check of the quick form.** The quick form is recorded with the case. The Full data page compares it with (A) the case figures and the GST and ITR returns held now, month by month and year by year, and (B) any full-form or combined-form file you upload for comparison. Identity (name, constitution, PAN, GSTIN, Udyam, promoters), project cost and collateral, profit and loss and balance sheet for each year are compared. Up to 2% is rounding, up to 10% is "check", more is a problem. For a case not made from the quick form, upload the quick form on that page to record it.

**Bank criteria sheet.** On the Bank policies page: one sheet with one row for each bank and one column for each norm (blank, filled example, and "Your banks now"). Fill it in Excel, upload it, and the banks are added or updated by bank name and activity. The earlier column-wise bank norms file still works.

Test files for the four sample borrowers (Mehta approved, Bansal rejected; quick and full forms with GST and ITR), the GST and ITR returns for the cross-check, and the bank criteria sheet are in the sample folder and in the delivery message.

## Version 3.55.1 (30 December 2026)

**Appraisal note corrections restored (they were lost in 3.55.0).** Security cover uses the same total exposure as the proposal. The constitution is written in full words (private limited company, partnership firm, proprietorship concern). The working-capital paragraph shows each step of the turnover method and the limit by every method (turnover, Tandon first and second method, drawing power). Only "Prepared by" carries a date; the Recommended by and Sanctioned by dates stay blank. The CMA signature block shows the date as DD-MM-YYYY.

**Tax paid against income (Full data page).** It is compared with the usual rate for the constitution: company about 25%, partnership firm or LLP about 31.2%, individual or proprietor by the income-tax slab (new regime, indicative, surcharge not included). It is flagged red when tax paid is below half the usual rate and amber when it is below three-quarters. The earlier flat 5% test is removed.

**Samples.** The example ITR in the Quick screening form (Sample_Quick_Screening.csv and .xlsx) now shows tax of Rs 18,40,800 and Rs 20,59,200 for a partnership firm (about 31.2%). The demonstration data on the Full data page uses the usual rate for the constitution.

**Other changes.** The warning for GST or ITR figures typed in lakh shows the total as typed. The manifest share target accepts CSV, text and Excel files again, and a shared file opens on the Quick screening page. Variation highlights now also cover earlier accounts year on year, interest cover, TOL / adjusted TNW and GST months far from the average, each in green or red with a reason, and the card has a Listen button. A "Read this page" button reads any page aloud. Fixed: the demonstration data on the Full data page failed when the last accounts showed a loss.

## Version 3.55.2 (30 December 2026)

**Variation highlights.** When the projection assumes stock turns faster than in the last accounts (fewer stock days, for example 35 against 52), it is now red, like faster debtor collection, with the reason in words: the assumption lowers the working capital needed and is credible only if purchasing or production has really changed. It can be listened to like the other highlights.

**Tax paid against income.** The usual rate now includes surcharge. Company about 25%. Partnership firm or LLP 31.2%, and 34.9% when income is above Rs 1 crore. Individual or proprietor by the new-regime slab plus 4% cess, with surcharge of 10% above Rs 50 lakh, 15% above Rs 1 crore and 25% above Rs 2 crore (marginal relief is not applied, so the rate is indicative). It is flagged red when tax paid is below half the usual rate. The demonstration data on the Full data page follows the same rates.

**Read this page.** The button now sits above the bottom step bar on guided pages, so the previous-step button is not covered. It is hidden while the guided journey is open and when printing. Reading stops as soon as another page, report view or case is opened.

No appraisal figure changes in this version.



## Version 3.55.3
- The first letter to the borrower now starts with "As discussed, I will help you with the credit facilities for the firm." No calculation changed.


## Version 3.55.4
- One upload box for the Quick or Combined form, the Full data form, GST returns, ITR summary, bank statements and bank norms. The app recognises each file from its contents (Excel, CSV, Word, text PDF), shows what it found, and loads only after you confirm. No calculation changed.
- The separate upload buttons on the Quick form, Full form and Full data pages are replaced by this one box. A quick form dropped on the Full data page goes to the cross-check. GST, ITR and bank files in a batch with a form are added to the case when you press Create the case.

## Version 3.55.5
- Upload box: the Bank criteria sheet (blank and example) now goes to the Bank policies upload, so every norm is read (for example Bank A gets DSCR 1.75 and current ratio 1.33). The N5 and Sample bank norms sheets still go to the Bank norms import.
- Monitoring: Add Bank Pack snapshot now works on every case. Snapshots and the bank follow-up tracker are saved under separate names, and older snapshots are moved across automatically, so nothing saved is lost.
- No appraisal figure changes.


## Version 3.55.6 (31 December 2026)
- Upload box: a bank norms file laid out with one bank in each column (Bank_Norms_Template and its Example in Excel, CSV and Word, offered on the Bank policies page) now goes to the Bank policies upload, so every bank and norm is read: the Example loads Bank A with 18 norms, Bank B with 15 and Bank C. The bank criteria sheet still goes to Bank policies, and the N5 and Sample_Bank_Norms sheets still go to the Bank norms import.
- No appraisal figure changes.


## Version 3.56.0 (31 December 2026)
- New page Convert a file (under Cases & tools). Choose a paper received from the party (Excel, CSV, Word or text PDF) and download it as Excel, CSV, Word or PDF. Bank statements, GST returns and ITR summaries can also be downloaded in the Banker Suite format, ready to upload. Scanned PDFs and photos cannot be read. No existing feature or appraisal figure changed.

## Version 3.55.7 (31 December 2026)
- The Read this page button no longer covers the Saved indicator at the bottom left of the screen; it sits just above it. It still sits above the step bar on guided pages, and is hidden in the guided journey and when printing.
- No feature or appraisal figure changed.

## Version 3.56.1 (2 January 2027)

New warnings in the projections: a term loan that is never repaid (moratorium as long as the tenor, or tenor zero), a term loan above the project cost, an income-tax rate of zero or left blank, and an income-tax rate well below the usual rate for the constitution. On an iPhone the menu search box no longer zooms the page. No figure changes.

## Version 3.57.0 (2 January 2027)

Income tax in the projections now follows the constitution of the unit, at the rates of the Finance Act 2026 (tax year 2026-27): a partnership firm or LLP 31.2% (34.94% in a year with profit above Rs 1 crore), a company 25.17%, a proprietor on the new-regime slabs with the rebate up to Rs 12 lakh. A trust, society or SHG federation keeps the rate entered. The Projection drivers page shows the rate used in each year and why, and you can still enter your own rate. The app file is smaller (3.14 MB to 2.97 MB) with the same features.

## Version 3.57.1 (2 January 2027)

The case line under the title (case name, DSCR, current ratio and model checks) stays hidden until the open case has figures. No figure changed.
