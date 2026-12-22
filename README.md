# Underwriting Processing Tool

A single-file web tool (`index.html`) for 1CISP Underwriting Analysts (UAs) to prepare underwriting letters, preview them as a formal letter, and download them as Word files. It also holds a premium calculator, a name checker, a name splitter, an underwriting FAQ and an age calculator.

Developed by Daigo. © 2026 Daigo. All rights reserved.

**Current version:** v4.3.42

## Tools

The **Underwriting Tools** button at the top opens a list of tool buttons. Pick one to switch tools (the current tool is highlighted, and the list closes after you pick). Tools, in this order:

1. **Letter Generator:** prepares underwriting letters (see below).
2. **Premium Calculator:** based on the CIS computation workbook. Calculators for premium due, underpayment, overpayment, substandard rating and pro-rated premium, with an Excel download.
   - Premium due can be typed in to replace the computed amount (shown highlighted); it feeds the over / (under) payment, tables and letters.
   - Members with a sub-standard multiplier are compared against the multiplied premium. The total rate (rate x sub-standard rate) is rounded to 2 decimals.
   - **Late remittance** tab: lists the members whose effectivity date is more than 60 days (61 or more) before the A.R. date, which is the **To date** in Rates and settings. The Summary status then reads Late remittance. **Send to letter generator** fills the Late Remittance – LPPI Plan letter table (name, A.R. no. and date, effectivity date, number of days; the Premium Calculator is LPPI only, so the Other Plans letter is not used. Fill the report, month and 1 CISP invoice fields in the letter). In the letter, the A.R. No. and Date column is filled from the letter's own A.R. No. and date (left blank on purpose); the optional A.R. no. box in Rates and settings overrides it. The Excel download gets a Late remittance sheet when there are late members.
   - **Amounts** (sum insured, premium paid, premium due, invoice and unused premium) are shown with 2 decimals, including when uploaded or pasted.
   - **Upload CSV / Excel** fills the member rows from a `.csv`, `.xlsx` or `.xlsm` file (for example the LPPI summary). Columns are matched by their header names (Last Name, First Name, MI, Suffix, Birthdate, Loan Amount or Sum Insured, Effectivity, Expiry, Gross Prem or Premium Paid). Lines without a name, such as the TOTAL line, are skipped. A file without a header row is read in the table's column order. If the table already has members, you are asked before they are replaced. Old `.xls` files must be saved as `.xlsx` or `.csv` first. The file is read in the browser and never leaves the computer.
   - **Gender:** the Members table has an optional Gender column. Only M, F, Male and Female are accepted; any other entry is cleared and the tool guesses from the first name instead (shown in grey in the cell). The upload fills it from a Gender or Sex column. The guess uses a list of common Filipino and English first names plus name endings, so it is not always right; type M or F to correct it. The Summary shows Male, Female and Others counts (Others means the name could not be identified), and the Excel download has the same counts and a Gender column.
   - **Authority level (v3.0.217):** the letter form has an **Authority level** dropdown. **UA** = Prepared by: UA only. **Supervisor** = Prepared by: UA, Approved by: Supervisor. **COO** = Prepared by: UA, Checked by: Supervisor, Approved by: COO (Chief Operating Officer). Picking a level fills the names from the Administrator approvers (position containing "Supervisor" / "Chief Operat"); the pickers under Signatories & contacts can change them. Not shown on letters without an approver block (renewal, TM, custom, stale check). **Branch supervisors (v3.0.217):** in Administrator &rarr; Approvers, each approver has an optional **Branch** (for example CDO Branch, Davao Branch). The letter then shows a **Branch** dropdown that picks that branch's Supervisor. The branch is saved inside the position text as "Position [Branch]" (so the Google Sheet script is unchanged) and is never printed on the letter. **UA links (v3.0.217):** Administrator &rarr; UAs &rarr; **UA links** sets, for each UA, the Supervisor branch and the marketing names. When the UA logs in or is picked on the letter, that branch's Supervisor is filled in and that UA's marketing is listed first in the Regional Area Manager box. Until it is saved the built-in links apply: JCTA, KRMO, JLJS and HCOO to the CDO Branch Supervisor; Fraulein and Norhan to the Davao Branch Supervisor; JCTA and JLJS to Rosalina and Erwin Martinez; KRMO and HCOO to Leonido Moran, Cecile Waga and Lala Reyes (add Lala Reyes under Marketing). **Needs the new directory-apps-script.gs pasted and deployed.**
   - **Status, filters, search and delete:** the Members table has an optional **Status** column (New, Renewal, Reinstated, Denied, Terminated; also read from a Status column on upload). Above the table, a **Member name** search box (any part of the last or first name, with a Search button) and a **Status** filter dropdown (tick one or more; none ticked = all), and sort dropdowns for **Coverage**, **Name**, **Age**, **Premium**, **Effectivity**, **Expiry** and **Loan Amount** (Coverage and Loan Amount both sort by the sum insured). In a sort dropdown, (min) lists the lowest first and (max) lists the highest first (for example Loan Amount (max) puts the largest loans on top); click the chosen item again to go back to the typed order. Sorting only changes how the table is shown (the row numbers follow the shown order); the Excel download and the letters keep the typed order. A button turns blue when its filter or sort is set. The filters hide rows only, unless **Also apply to the Summary, other tabs and Excel download** is ticked. Members whose age or sum insured cannot be worked out are hidden while that filter is used. **Select all** (or the box in each row) and **Delete selected** remove members.
   - The **Underpayment**, **Overpayment** and **Late remittance** tab buttons show a small red count of the members in that list (nothing shows when there are none).
   - **Send to letter generator** on the Underpayment tab fills the Underpayment letter table. On the Overpayment tab it fills the Premium Refund – Overpayment letter table. Each member's effectivity and expiry date from the calculator also go to the letter, so the Coverage Period (From / To) in the refund table is filled.
   - **Cooperative (commission matrix):** the Premium calculator works on the LPPI plan only, so the cooperative list comes from the **LPPI tab** of the commission matrix (for example UPDATED MINDANAO TERRITORY - COMMISSION MATRIX). In Rates and settings, type the start of any word in the cooperative name (for example `Pera` lists names with a word starting with Pera; names that begin with your text come first) or press the arrow to see the list, then pick one. It fills **Rate per 1,000** (gross annual rate / thousand), **Service fee, standard** (coop service fee for 18-65), **Service fee, overage 66+** (coop service fee for overage above 65), and the **Overage settings** (coverage minimum, maximum coverage and the 66-70 / 71-75 / 76-80 yearly rates, read from the SPECIAL RATE FOR OVERAGE text). The NEL and the matrix text are shown under the box. Service fee, underpayment is not changed. The overage service fee now drives the Service fee (age 66+) card and the Excel summary (it was fixed at 10%).
     - Overage rates are read from the usual wording (`*66-70 YEARS OLD - 350,000.00 and BELOW (3.00 PER MONTH 36 PER YEAR)` and so on). For a coop whose text is in another wording (about 78 of 645), the standard 350,000 / 2,000,000 / 36 / 48 / 60 are put in and the box says so; check the matrix text shown there. The Overage option (1 or 2) is not changed.
     - A rate in the matrix that is not a plain number (for example `old - 7.80 / new - 12.00`) is not filled; type the rate yourself.
     - 42 built-in cooperatives from the earlier list (not in the Mindanao matrix) stay in the list; a name found in the matrix uses the matrix.
     - **Commission matrix (Google Sheet)** box (under Overage settings) shows the saved matrix and has **Refresh matrix**, which reads it again. The link itself is saved by the Administrator (Administrator panel > Sheet links); all UAs use it, like the Summary Report sheets. The script finds the tab and columns by their header names (NAME OF COOPERATIVE, COOP SERVICE FEE, GROSS ANNUAL RATE / THOUSAND, NEL, SPECIAL RATE FOR OVERAGE in rows 1 to 10), so new rows and moved columns are picked up. The page also carries a copy of the matrix (2026-11-26) so the list works before the Google Sheet is read or when it cannot be read. The Google Sheet must be shared with the Google account that runs the Apps Script; run `authorizeSheets` once.
3. **Age Calculator:** results appear as soon as the dates are picked, and each result has a Copy button. Dates are counted as whole days, like in Excel.
   - **Age:** `ROUND((Effectivity date - Birth date) / 365, 0)`
   - **Number of days:** `Date to - Date from`
   - **Number of months:** `ROUND((Date to - Date from) / (365 / 12), 0)`
   - A warning shows when the birth date is later than the effectivity date, or Date to is earlier than Date from.
3a. **FICCO SRRS (FICCO Smart Remittance Review System, v3.0.277):** sits next to the Premium Calculator. Add the monthly **Life** and **LPPI / SII** report files of the branches (`.xlsx`, `.xlsm`, `.xls`). It finds the branch of each file, reads the summary block above the member list of each plan sheet (when a sheet has no such block, as in the DAVAO files where the totals are at the bottom, it counts Male / Female, sum insured, premium and New from the member list instead), and shows a preview per branch. Nothing is written to the Google Sheet: copy a block and paste it yourself into your own UA sheet (the **UA sheet** box follows the logged-in UA and can be changed). The branch order and 24-row blocks follow the JCTA sheet.
   - **Copy IE:IL (24 rows):** male count, sum insured, premium, female count, sum insured, premium, adjustment, new, one row per plan in the JCTA order. Paste at the first row of the branch (ALUBIJID 5, CARMEN 29, and so on, 24 rows each). The month picks the column block (November starts at HZ).
   - **Copy IA** (premium amount indicated in D.S, taken from the Life summary total, change it to the deposit slip amount if different) and **Copy LPPI and LPPI FICA** (the LIFE and FICA amounts for column IR). **Copy all branches** works only when all 17 branches are loaded.
   - The sum of the premiums read is compared with the Life summary total, and shown as matches or differs. SIP, GYRT and IBLISS lists are not read. Each file is read in the browser; SheetJS is loaded from jsDelivr the first time.
4. **Name Checker (v3.0.223, split names and middle initials v3.0.225, estimated gender in the report v4.3.2):** compares the new coverage list with the previous coverage list(s) of the same cooperative. You can add **several current lists**; pick which result to show, and use **Download all checked lists** / **Download all check reports** for every list at once. Upload the new list (`.xlsx`, `.xlsm`) and one or more previous lists. A name found in a previous list becomes **Renewal** and its Effectivity date is the previous effectivity date with the year changed to the **year of coverage** (the newest effectivity year in the new list; it can be changed). A name not found becomes **New** and keeps its Effectivity date. Download the checked list (`_CHECKED.xlsx`, a copy of the new list with the Status and Effectivity columns filled; Age, Expiry and Term follow when they are formulas) and a check report (every member with the match found, plus the review lists). It runs in the browser; the files never leave the computer. Old `.xls` files must be saved as `.xlsx` first.
   - **Age eligibility and premium (v4.3.1, plans other than LPPI):** tick *Check age eligibility, premium due and service fee*, then pick the **Cooperative** and the **Plan** from the searchable lists (click, or type to narrow; the LPPI tab is not offered). The matrix is read at once (**Read matrix again** reads it again) and fills the **standard age** (from / up to), the **overage** last age, the **service fee %** (standard and overage) and the fixed **premium per unit or option, standard and overage**, one line each as `Unit 1 = 280.00 | 700.00` (a line with amounts only applies to every member). These are best-effort readings of the matrix text, so check them and correct anything wrong; *What the matrix says for this plan* shows the text read. The age is counted on the effectivity date (birthdate, or the Age column when there is no birthdate). A member within the standard age pays the standard premium and service fee; an overage member pays the overage premium and service fee (the standard ones when no overage figure is given). A **New** member who is overage becomes **Denied** (this includes a last coverage more than 3 years back), and so does any member below the minimum age or above the overage last age; Denied members have no premium. Each member gets **AGE, AGE GROUP, PREMIUM DUE, SERVICE FEE and NET PREMIUM DUE** (net = premium less service fee) in the checked list and the check report (with a TOTAL row). The premium is found with the **Unit / option column** of the new list (choose it on the list card). The settings are not kept after a page refresh.
   - Names match ignoring capitals, commas, dots and extra spaces. If a name is in more than one previous list, the latest previous effectivity date is used. Rows whose Status is something else (Denied, Reinstated) are left alone; Denied members of a previous list do not count.
   - The header row, Name, Effectivity, Birthdate and Status columns are found by their header names and can be changed in the file boxes.
   - **Review lists:** possible matches (same birthdate and similar name, same words in another order, or same surname and first name with another middle name; tick the ones that are the same person to make them Renewal), names listed more than once in the new list, New members whose effectivity year is not the year of coverage (optional tick to change the year), and previous members not in the new list.
5. **Name Splitter:** upload an Excel masterlist (`.xlsx`, `.xlsm`) and download a copy with Surname, Extension, First name and Middle name columns added beside the original names. It runs in the browser; the file never leaves the computer. Old `.xls` files must be saved as `.xlsx` first.
6. **PDF / Image Converter (v3.0.240):** drop PDFs and images, then download one **Word** file (`.docx`), one **Excel** file (`.xlsx`) or one searchable PDF. Digital PDFs use their own text; scanned pages and images are read with OCR (English, Filipino or both; Auto, Always or Off; quality and scan clean-up options). It runs in the browser and files never leave the computer, but the first use needs internet to download the OCR engine and language data from jsDelivr. Word output has three modes: **Editable text + pictures** (default; real Word text with paragraphs, bold, alignment and editable tables, plus the logo, header and footer pictures copied into the same place behind the text; tables are rebuilt from their ruled lines, including merged and multi-line cells and borders, and page footers like \"Page 1 of 1\" go into a real Word footer), **Exact copy** (each page as a full-page picture, not editable) and **Plain text only** (OCR paragraphs, no layout). **Convert to Excel** turns lines into rows and text in the same column position into cells (one sheet per page, or all pages in one sheet), turns amounts into real numbers (codes with a leading zero stay text) and can draw cell borders; it is meant for Excel files that were saved as PDF. Merged cells, colours and fonts are not copied, and the Word layout is close to the original but not identical (a font that is not installed is swapped by Word). Files are cleared when you log out.
7. **Matrix of Commission:** pick a cooperative and read everything written for it in the commission matrix (taken from its Memorandum of Agreement), plan by plan. It reads **every visible plan tab** of the saved Google Sheet (LPPI, GYRT, GBLISS, SIP, SII, GPAI or ICARD, KOOPAMILYA, YES) and **every filled column**, using the same saved link as the Premium calculator (Commission matrix box). Nothing is written to the sheet.
   - Search: type the start of any word in the name; the list also shows which plan tabs the cooperative is in. A cooperative in several plans gets one button per plan tab; a cooperative with more than one row in a tab gets a Row button for each.
   - The answer is set out as questions: commission and service fee, rates, premium and coverage, age limits and overage, underwriting requirements (NEL / NML, contestability), claims, special arrangements and remarks, transferred business, MOA / proposal / master policy, and the officers and marketing agent. The Ask buttons show one question only; the search box inside the cooperative finds a word in any field (for example NEL or waived); each question has a Copy button.
   - Values are shown exactly as the Google Sheet displays them (percent signs, dates). Empty cells are left out. Header labels come from the sheet, so new columns appear without changing the page. Columns are matched by the header row (NAME OF COOPERATIVE) of each tab, so a new plan tab is picked up too; hidden tabs are ignored.
   - Needs Google Apps Script **v3.0.176** or newer (paste, then deploy a new version). The first open reads all the tabs and can take several seconds; the list is then kept for a few minutes. **Refresh from Google Sheet** reads the sheet again.
8. **Underwriting FAQ:** a searchable list of questions and answers from the Underwriting Department FAQ deck (LPPI plan), with a section filter.

**v4.3.42:** Security patch (December 2026): Excel reader updated to SheetJS 0.20.3 from cdn.sheetjs.com; typed text can no longer become a Google Sheet formula in the directory and activity log; ConsoFlow notes are escaped. **Paste and deploy the new directory-apps-script.gs.**

**v4.3.41:** FICCO ConsoFlow keeps the added files and choices when the page is refreshed; cleared on log out. No Apps Script change.

**v4.3.40:** FICCO ConsoFlow: from a folder, GYRT lists are read only if the file name shows an S.I, C.R or A.R. Files left out are listed. No Apps Script change.

**v4.3.38:** In every tool, buttons turn blue only once selected. No Apps Script change.

**v4.3.37:** FICCO ConsoFlow reads GYRT Officers & Volunteers lists (plan and Full Name column). For GYRT sheets, the S.I No. and date printed on the list are used when the monitoring sheet has none. A plain STATUS column is now read, and names under an EXCLUDED BY line are not counted. No Apps Script change.

**v4.3.36:** FICCO ConsoFlow: the generated Excel now shows all columns (none hidden). No Apps Script change.

**v4.3.35:** FICCO ConsoFlow: after picking the year folder, **Generate one Excel per month** makes a separate consolidated file for each month, all branches in each. A month needing a branch or plan choice is skipped and listed. No Apps Script change.

**v4.3.34:** FICCO SRRS and FICCO ConsoFlow: **Add all branches (folder)** takes the year folder (branch folders, each with month folders such as 01 JAN 2026) and loads one month for all branches, replacing the listed files. Best used on a computer. Buttons stack on small screens. No Apps Script change.

**v4.3.33:** FICCO ConsoFlow: Status is only R (Renewal), N (New) or RI (Reinstated). A blank or any other entry (for example C) becomes N and is listed under "Filled in or to check". No Apps Script change.

**v4.3.32:** FICCO ConsoFlow: new **Add folder** button loads every .xlsx, .xlsm, .xls and .csv file in a folder, including subfolders, and skips Excel lock files (names starting with ~$). The files are still read in the browser. No Apps Script change.

**v4.3.31:** CSV upload added to Name Checker, Name Splitter, FICCO SRRS and FICCO ConsoFlow (the Premium Calculator already had it). A CSV is one sheet named after the file, so for FICCO SRRS and ConsoFlow use one file per plan with the plan in the file name (for example `LPPI.csv`). No Apps Script change.

**v4.3.30:** A saved PDF no longer opens by itself. "Open PDF files after saving" (under Save location) now starts unticked, and an "Open the PDF" link is still shown after saving. No Apps Script change.

**v4.3.29:** Letter Generator: every Word, PDF or print output (letter, request form, authorization form) is saved as a draft named "Auto date time - reference - addressee - letter type", to review under Drafts. It goes to your Google Drive folder when signed in, otherwise to this browser. The newest 100 Auto drafts are kept in Drive (50 in the browser); drafts you name yourself are not removed. No Apps Script change.

**v4.3.28:** Name Checker: a space follows Ma. in check report names (Ma.Alexandra becomes Ma. Alexandra). Names that only start with "Ma", like Marlea, get no dot. No Apps Script change.

**v4.3.27:** Name Checker: in check report names, only Ma., Jr. and Sr. carry dots. Dots on middle initials and elsewhere are removed. No Apps Script change.

**v4.3.26:** Name Checker: member names in the check report are written in Proper Case, with II, III, IV and other Roman numeral extensions in capitals. The checked list and the REMARKS text are unchanged. No Apps Script change.

**v4.3.25:** Name Checker: a Reinstated member always keeps the month and day written in the current list. The year is the A.R. date year when the A.R. date option is used, otherwise the year of coverage. New members still take the full A.R. date. No Apps Script change.

**v4.3.24:** Name Checker: a Reinstated member keeps the month and day of the effectivity in the current list, with the year changed to the year of coverage (01/01/2026 becomes 01/01/2027). The A.R. date option still takes priority. No Apps Script change.

**v4.3.23:** Name Checker: with the age check off, the check report no longer has the hidden PREMIUM DUE column (column H) on the first sheet. EFFECTIVITY is now column H, and the formulas follow. With the age check on, PREMIUM DUE stays. No Apps Script change.

**v4.3.22:** Name Checker: the check report file is now named after the softcopy, with SC changed to CML and no `_CHECK_REPORT` (for example `AR33943 dated 12032026 SC.xlsx` gives `AR33943 dated 12032026 CML.xlsx`). CML is added when the name has no SC. The checked list keeps `_CHECKED`. No Apps Script change.

**v4.3.21:** Name Checker report: EXPIRY DATE is now one year less one day (`=EDATE(EFFECTIVITY,12)-1`) instead of `EFFECTIVITY+364`, so periods that include February 29 are correct (06/30/2027 gives 06/29/2028). No Apps Script change.

**v4.3.20:** Name Checker report, first sheet: gender has no italic, grey or highlight; birthdate, age, gender, effectivity, expiry date, term and status are center aligned.

**v4.3.19:** Name Checker: the downloaded report's first sheet now has a Gross Premium column copied from the current list, beside Sum Insured. Premium Due is hidden when the age check is off.

**v4.3.18:** Request for payment (refund form): the fixed note "*individual underpayment to collect" beside the NET REFUND / NET OVER(UNDER) table is replaced by an optional **Remark beside NET OVER(UNDER)** box in the *Reconciliation block* of the form. Type any remark; it prints on the page and in the Excel download beside the table, and nothing prints when the box is blank. The amounts are unchanged. No Apps Script change. FICCO SRRS (and the page that shares its layout) now uses the full width of the window instead of a centered 1100 px column, so the tables show more columns before scrolling sideways. FICCO SRRS now adds the age-band sheets of one plan together, e.g. **SII LAB 17 below + 18 below** (and 18 above): counts, sum insured and premium are summed, the member lists are joined, and the source line names every sheet used. Before, only the 18 below / 18 above pair was added. FICCO SRRS also recognises more SII LAB sheet names, because branches name them differently: SII or SPP before or after LAB, LABORATORY, "LAB 17 below" without SII, and "SII 17 below / SII 18 above". The same applies to the SII LAB column of the Summary Breakdown. FICCO SRRS also handles branches with several LPPI sheets (Business Centers or any other split): the plan name is the key, so every sheet whose name starts with LPPI (not GC / PCL, not a summary sheet) is read as LPPI. Sheets that only differ by Single / Joint / Total are combined as before. Sheets with a different extra word (BC1, BC TAGUM, a town, a number) are separate parts that are read on their own and then added together as one LPPI plan: counts, amounts, member list and FICA. The adjustment is taken against the Summary Breakdown total of the whole plan. A consolidated sheet that equals all the other sheets together is not counted twice, and a note lists the sheets added.

**v4.3.17:** Name Checker: the Current and Previous coverage list panels show only the first file. When there is more than one file, the others are in a list closed by default ("N more files"). No Apps Script change.

**v4.3.16:** Name Checker: a **Double entry of names** box in the Result (and in the age and premium boxes) shows how many names are listed more than once in the current list. Click it to see those rows. No Apps Script change.

**v4.3.15:** Name Checker: all four download buttons (checked list, check report, and the two Download all buttons) use the same blue colour. No Apps Script change.

**v4.3.14:** Name Checker: a member whose previous coverage was under 12 months now gets the **day after the previous expiry date** as the effectivity (06/26/2026 to 01/25/2027 gives 01/26/2027), not the expiry date itself. No Apps Script change.

**v4.3.13:** Name Checker: effectivity rules. A member whose previous coverage was **under 12 months** (Expiry or Term of the previous list) stays New and the effectivity becomes the **previous expiry date** (the typed expiry, or previous effectivity + term months - 1 day; e.g. 06/26/2026 to 01/25/2027 gives 01/25/2027). A **Renewal** uses the previous effectivity (month and day) in the year of coverage. A **New** or **Reinstated** member keeps the encoded effectivity, or uses the **A.R. date** when the new Settings option *Use the A.R. date as the effectivity of New and Reinstated members* is ticked and the date is set (it is saved with the page refresh restore). The remarks in the check report say which rule was used. No Apps Script change.

**v4.3.12:** Name Checker: the lists under the Result (Possible matches, Renewals found by comparing names, Reinstated members, Members of the previous list(s) not in the new list, and the others) are closed by default so the download buttons stay in view. A list you open stays open when you tick a box in it. No Apps Script change.

**v4.3.11:** Name Checker: the first sheet of the check report now also has STATUS, PREVIOUS LIST REFERENCE (the previous list the member was found in) and REMARKS (how the checker detected it: the name found in the previous list and its effectivity, how the names matched, why it is New or Reinstated, and any effectivity change). The first sheet is now NO., FULL NAME, BIRTHDATE, AGE, GENDER, SUM INSURED, PREMIUM DUE, EFFECTIVITY, EXPIRY DATE, TERM, STATUS, PREVIOUS LIST REFERENCE, REMARKS. No Apps Script change.

**v4.3.10:** Name Checker: the first sheet of the check report is now NO., FULL NAME, BIRTHDATE, AGE, GENDER, SUM INSURED, PREMIUM DUE, EFFECTIVITY (the effectivity result), EXPIRY DATE and TERM. AGE is =ROUND((EFFECTIVITY-BIRTHDATE)/365,0), EXPIRY DATE is =EFFECTIVITY+364 and TERM is =ROUND((EXPIRY-EFFECTIVITY)/(365/12),0), all as Excel formulas. PREMIUM DUE is filled when *Check age eligibility, premium due and service fee* is ticked. The former columns (row in new list, status, previous effectivity, previous list, match, remarks, premium paid and so on) moved to a second sheet, **Match details**. The Review and Double entry refund sheets are unchanged. No Apps Script change.

**v4.3.9:** Name Checker: the boxes in the Result (Members checked, Renewal, New, Reinstated, Effectivity dates changed, Rows left unchanged) can be clicked or tapped to show a table of those members (row, name, birthdate, gender, status, effectivity, new effectivity, name and list found in, match / note). Click the same box again to close it; Show 300 more adds more rows. The check report still lists all of them. No Apps Script change.

**v4.3.8:** Name Checker: the Clear all button at the bottom (beside Download check report) is removed. Use Clear all current lists and Clear all previous lists next to the Add buttons. No Apps Script change.

**v4.3.7:** Name Checker: the result now has a **Reinstated members** table (row, name, birthdate, name and list found in, previous effectivity, match), shown when the Reinstated count is more than zero. The check report still lists all of them.

**v4.3.6:** Name Checker: new **Clear all current lists** and **Clear all previous lists** buttons next to the Add buttons (click twice to confirm), so the files need not be removed one by one. The Clear all button at the bottom still clears both. No Apps Script change.

**v4.3.5:** Name Checker: the check report always fills GENDER. A wider list of first names is used, several first-name readings are tried, and when the name is still unknown the ending of the first name gives a weak guess, shown with a yellow cell (grey italic is a normal estimate). The Review sheet notes how many. No Apps Script change.\n\n**v4.3.4:** Name Checker: a member found in the previous lists written in two ways (for example "Letegio Jr. Mauricio C" and "Letegio Mauricio Jr C", same birthdate) is now one person, so the new member becomes Renewal automatically instead of waiting in the possible matches. Different people with a similar name still need a tick. No Apps Script change.

**v4.3.3:** Name Checker: the check report has a **Double entry refund** sheet for names listed more than once in the new list. The entry with the higher premium is kept and the lesser premium(s) are listed as the refund, with a total and a Same birthdate check. No Apps Script change.

**v4.3.2:** Name Checker: the check report fills the GENDER column for every member. A gender typed in the list (or taken from the matched previous member) is kept; a member with no gender gets an estimate (M or F) from the first name, shown in grey italic, with a note on the Review sheet. A name that cannot be identified stays blank. No Apps Script change.

**v4.3.1:** Name Checker: searchable Cooperative and Plan lists (the matrix is read when chosen); standard age and overage (age range, service fee and premium for each). No Apps Script change.

**v4.3.0:** Name Checker: age eligibility, premium due, service fee and net premium due for plans other than LPPI, read from the commission matrix (Cooperative + Plan, Unit / option column). New and overage = Denied. No Apps Script change.

**v4.2.23:** Refund request form (PR): NET REFUND and NET OVER(UNDER) use the net payable after offset; without an offset they use the net premium refund as before. No Apps Script change.

**v4.2.22:** Refund request form (PR): when the letter offsets an underpayment against the refund, the form shows the Less: underpayment rows and the net payable after offset. No Apps Script change.

**v4.2.21:** Name Checker: check report has a REMARKS column ("New - lapsed from more than 3 years from previous").

**v4.2.20:** Name Checker: last coverage more than 3 years back is New.

**v4.2.19:** Name Checker: opened lists survive a page refresh until log out or Clear all.

**v4.2.18:** Name Checker: fixed the download buttons not responding. No Apps Script change.

**v4.2.17:** Name Checker: SUM INSURED and GROSS PREMIUM columns in the check report, read from the new list (both columns can be changed on the list card); the checked list keeps them. No Apps Script change.

**v4.2.16:** Name Checker: the check report has a PREMIUM PAID column, read from the new list's "Premium Paid" (or Net Premium / Premium) column; the column can be changed under Premium paid column on the list card. Also restores the checked-list and report downloads that v4.2.15 removed by mistake. No Apps Script change.\n\n**v4.2.15:** Name Checker: several files can be dropped (onto a box, or anywhere on the page for the current list) or pasted with Ctrl+V (into the box last pointed at); the drop was refused before by the picture-box handler. Clear all is always shown and turns on once a list is added. No Apps Script change.\n\n**v4.2.14:** FICCO ConsoFlow: the word MEMBER (relationship column) no longer ends up in names, glued names are separated also without a comma, and a corrected copy of a file is recognized by ID number even when the names are written differently. No Apps Script change.\n\n**v4.2.13:** FICCO ConsoFlow: sheets with no premium amounts (for example an empty GYRT list) and sheets repeated in another file (a corrected copy, the same plan in two files) start as "Do not include", so the build is no longer blocked and nothing is counted twice. No Apps Script change.\n\n**v4.2.12:** FICCO ConsoFlow: hidden sheets with old coverage dates, adjustment sheets (name contains ADJ), Home Protect and sheets that are copies of another sheet in the same file start as "Do not include", with a note; change it in the Sheets list if needed. No Apps Script change.

**v4.2.11:** FICCO ConsoFlow: SII premiums are read from "Premium Paid", no longer from the "CISP Computation / Monthly Report" column; the Student Insurance Plan title is recognized as SIP. No Apps Script change.

**v4.2.10:** FICCO ConsoFlow: fixes "gnGuess is not defined" when building. No Apps Script change.

**v4.2.9:** FICCO ConsoFlow: identifies differently named sheets (loose name match, then the title above the list). Unsure sheets ask for the plan, and the choice is remembered on this browser. No Apps Script change.

**v4.2.8:** FICCO ConsoFlow: S.I No. and S.I Date are now found for MSCF 100 (MSCF 150 row) and MSCF 365 (MSCF 460 row); the premium check uses the same rows and adds LPPI FICA to LPPI. No Apps Script change.

**v4.2.7:** FICCO ConsoFlow: adds the missing space between glued first and middle names (MaritesSabanal becomes Marites Sabanal). No Apps Script change.

**v4.2.6:** FICCO ConsoFlow: checks premiums against the FICCO sheet. **Paste and deploy the new directory-apps-script.gs.**

**v4.2.5:** FICCO ConsoFlow: fills missing gender, status, age and term, and lists them.

**v4.2.4:** FICCO ConsoFlow: client IDs typed inside names now go to ID No.

**v4.2.3:** FICCO SRRS and ConsoFlow: drag and drop or paste report files.

**v4.2.2:** FICCO ConsoFlow: choose where to save the Excel file.

**v4.2.1:** FICCO ConsoFlow: page now follows the app theme.

**v4.2.0:** FICCO ConsoFlow: the Excel file now has the same header design, column widths, cell formats and hidden columns as the January 2026 consolidation.

**v4.1.1:** FICCO ConsoFlow: Sum Assured and Premium use the accounting format with 2 decimals; KOOPAMILYA rows now get their Coverage Period start date.

**v4.1.0:** New tool **FICCO ConsoFlow** (Automated Remittance Consolidation System): consolidates the branch report files into one Excel file, with S.I No. and S.I Date from the FICCO sheet of the chosen year. **Paste and deploy the new directory-apps-script.gs.**

**v4.0.0:** FICCO SRRS: pointing to an amount in the Adjust. column shows the notice "Please verify the details against the actual listing".

**v3.0.326:** FICCO SRRS: plan names in the preview are bold.

**v3.0.325:** FICCO SRRS: a positive adjustment shows in green.

**v3.0.324:** FICCO SRRS: a negative adjustment shows in red with brackets, e.g. (681.43). Copied and sent values are unchanged.

**v3.0.323:** FICCO SRRS reads and writes the saved FICCO sheet whose name has the report year (FICCO 2026, FICCO 2027), else the newest. **Paste and deploy the new directory-apps-script.gs.**

**v3.0.322:** FICCO SRRS: Send Data / Send Deposit Slip / Send all branches buttons write straight into the UA's own tab of the newest FICCO sheet. **Needs the new directory-apps-script.gs and Editor access for the script account.**

**v3.0.321:** FICCO SRRS also takes the adjustment of plans with a summary block as Summary Breakdown total less listing premium.

**v3.0.320:** No flash of the blank letter when the page is refreshed on another tool.

**v3.0.319:** FICCO SRRS upload instruction reworded.

**v3.0.318:** FICCO SRRS shows the branches saved on the device at once, then checks the sheet, which now reads columns A to C only. **Apps Script change: paste `directory-apps-script.gs` and deploy a new version.**

**v3.0.317:** FICCO SRRS: the LIFE / FICA / TOTAL box and the Copy Net of LPPI and FICA (IR) button are removed; FICA goes to the sheet through Copy Data.

**v3.0.316:** FICCO SRRS puts male and female FICA premium on the LPPI FICA row and takes them off the male and female premium of the LPPI row, in the preview and in Copy Data.

**v3.0.315:** FICCO SRRS: the three branch copy buttons share one color.

**v3.0.314:** FICCO SRRS copy buttons renamed: Copy Data, Copy Deposit Slip, Copy Net of LPPI and FICA.

**v3.0.313:** FICCO SRRS shows its full name under the title; shorter upload instruction.

**v3.0.312:** FICCO SRRS shows a reminder card after copying when a branch has LPPI members over their limit, with a button to view them.

**v3.0.311:** FICCO SRRS: the LPPI coverage warning reads every LPPI single and joint sheet.

**v3.0.310:** FICCO SRRS warns, per branch, of LPPI members whose loan amount is above the NEL, NML or maximum coverage for their age. The 18-65 limit is set to 5,000,000.

**v3.0.309:** FICCO SRRS preview shows Renewal, Reinstated, total male, total female, total sum insured and total net premium per plan. What is copied is unchanged.

**v3.0.308:** FICCO SRRS computes LPPI FICA per member (single and joint), counting only rows with a premium, so only the top member of a joint account. The file's FICA is now only the fallback and is compared in Notes.

**v3.0.307:** FICCO SRRS shows the preview of every loaded branch, one below the other, each with its own copy buttons. Click a branch in the Branches table to jump to it.

**v3.0.306:** FICCO SRRS: LPPI FICA is taken from the report file when it has one (LIFE = TOTAL - FICA); the formula is used only when the file has none.

**v3.0.305:** FICCO SRRS: copy buttons animate and show "Copied" for 2 seconds.

**v3.0.304:** FICCO SRRS keeps the report files, month, UA sheet and typed entries after a page refresh; logging out clears them. The loading message is shown once.

**v3.0.303:** FICCO SRRS: the "LPPI adjustment, if any" box is removed. The adjustment read from the report file is still copied and used in LIFE and TOTAL; correct a wrong one in the Google Sheet.

**v3.0.302:** FICCO SRRS no longer lists the branches under the settings. They are still chosen automatically for the signed-in UA; loading and error messages still show.

**v3.0.301:** FICCO SRRS: the D.S premium amount and LPPI adjustment boxes show commas and 2 decimals (1,223,106.30). Copied values stay plain numbers.

**v3.0.300:** FICCO SRRS lists the signed-in UA's branches and sheet rows under the settings, also after signing in while the tool is open. The first-row box shows only when JCTA's sheet was not read; Read branches is now Refresh branches. No Apps Script change.

**v3.0.299:** FICCO SRRS reads each UA's assigned branches and row numbers from that UA's rows in the last FICCO Google Sheet of the list (UA, branch and plan in columns A to C). Read branches reads it again. Copying is blocked when the rows cannot be trusted. No Apps Script change.

**v3.0.298:** FICCO SRRS: TOTAL is the LPPI net premium (male + female + adjustment) and LIFE is TOTAL - FICA.

**v3.0.297:** FICCO SRRS: only the UA code is bold in the instruction.

**v3.0.296:** FICCO SRRS: LIFE is the LPPI net premium (male + female + adjustment) and TOTAL is LIFE + FICA. This replaces the v3.0.295 formula.

**v3.0.295:** FICCO SRRS: LPPI LIFE = total LPPI premium (male + female + adjustment) - FICA, shown in a LIFE / FICA / TOTAL box.

**v3.0.294:** FICCO SRRS computes LPPI FICA as sum insured / 1,000 x 0.19 x loan term for each LPPI member, then adds them. The file needs a Term column.

**v3.0.293:** FICCO SRRS: Branches, Member list check and Notes are collapsed by default; only the branch rows table is open. Each shows how many items need checking.

**v3.0.292:** Every tool now shows one short instruction instead of long descriptions.

**v3.0.291:** FICCO SRRS: SII LAB 18-below and 18-above are added, SIP keeps the file's gender, a member with a wrong No. is counted, the Premium Paid column is used, and adjustments follow the Life summary.

**v3.0.290:** FICCO SRRS: KOOPAMILYA members are now read when the full name is in one column (MALAYBALAY MBA sheets), and the client numbers in the reversal list under the footer are no longer counted as members. A "Total Net Premium Due" footer far below the list is now found, so the adjustment is filled.

**v3.0.289:** FICCO SRRS: Month covered defaults to the month before today (January gives December).

**v3.0.288:** FICCO SRRS has a UA sheet box that follows the logged-in UA (JCTA, JLJS, KRMO, HCOO) and remembers the first row for each.

**v3.0.287:** Request for FME: the Covid-19 Questionnaire and FME Form buttons now have icons.

**v3.0.286:** Request for FME: the Sum Insured amounts are right-aligned, in line with the total.

**v3.0.285:** Request for FME: Sum Insured is the last column, and "Total aggregate" is one merged cell, right-aligned beside the total.

**v3.0.284:** Request for FME: the total aggregate amount is now in the last column of the table.

**v3.0.283:** FICCO SRRS matches the KIBAWE JCTA table. Sheets whose header has only "(M / F)" (SII joint account) and whose member numbers are in column B are read. SIP is read and counted in the female columns. "NO ENROLLEES" rows are skipped. A footer of 0 is ignored, so SII LAB takes its adjustment from the summary (SPP ( LAB ) and SII-REGULAR headers are recognised).

**v3.0.282:** FICCO SRRS matches the WAO JCTA table. Single and joint sheets of any plan are added together (SII PREFERRED, LPPI GC). Adjustments also come from the SUMMARY BREAKDOWN total of each plan when the sheet footer has none. A blank or "Others" gender counts as Female unless the first name is one clear male name. Upgraded members keep the status written in the sheet. Empty numbered sheets (TRINITY) give no warning.

**v3.0.281:** FICCO SRRS matches the DAVAO JCTA table. Premium is the net premium per gender (the CISP / net column that adds up to the sheet footer), and the adjustment is filled (Adjust. column, copied with the block). KOOPAMILYA adds MBA and MBA UPGRADED (upgraded members count as Renewal). Gender "Others" or blank counts as Female; a new tick box switches on the guess from the first name. Status: blank or R = Renewal, N or any other word = New. The Status of Coverage column is found even when a Marital Status column is first.

**v3.0.280:** FICCO SRRS always finds a gender from the name when the sheet has none (known names, a first name stuck to the middle name, then word endings); weak guesses are listed first for checking. Status: R = Renewal, N, blank or any other word / letter = New. Numbered rows without a name are skipped.

**v3.0.279:** FICCO SRRS reads sheets without a summary block above the list (DAVAO). Members, sum insured and premium are counted from the list; the net premium comes from the sheet footer. Whole files are read, not just the first 90 rows. Status N / R is read correctly. SII and LPPI single + joint sheets are added together.

**v3.0.278:** FICCO SRRS reads the member list of each plan sheet. When the Gender cell is blank or not M / F / Male / Female, the gender is found from the first name (the same list as the Premium Calculator) and counted. Status is read as New, Renewal or Reinstated; blank or any other word counts as Renewal. Male / Female counts, sum insured, premium and New are counted from the list (tick box can switch this off) and compared with the file summary in a new **Member list check** table. Names that cannot be identified are listed with an M / F box to set by hand. The amount columns are found by matching the typed-gender totals of the file summary.

**v3.0.277:** FICCO SRRS tool added next to the Premium Calculator.

**v3.0.276:** "Print / PDF" button renamed Print all.

**v3.0.275:** Print PR only button has an icon.

**v3.0.274:** Download PR (.xlsx) shows for every PR, including Unused Premium.

**v3.0.273:** PR buttons (Print PR only, Save PR as PDF) now appear as soon as the PR shows.

**v3.0.272:** Unused Premium letter: Save PR as PDF button added.

**v3.0.271:** Name Checker: Reinstated is decided by the effectivity year of the latest coverage (older than the previous year).

**v3.0.270:** Name Checker: Clear all button.

**v3.0.269:** Name Checker: a lapsed previous coverage is Reinstated; a previous coverage under 12 months stays New.

**v3.0.268:** Name Checker takes several current lists.

**v3.0.267:** Blue loading block removed; the plain loading note is back.

**v3.0.266:** Unused Premium Refund letter: when the unused premium is **above ₱1,000** (the amount is returned to the cooperative) the first paragraph no longer says "you may deduct". It now reads "…the unused premium amounting to [amount] is eligible for refund, as shown in the table below." (various members: "…the corresponding unused premium amounts indicated below are eligible for refund."). The table ending (Total Unused Premium to be Refunded) and the 15-day return sentence stay for these amounts. The ₱1,000-or-less wording from v3.0.264 is unchanged.

**v3.0.265:** Unused Premium Refund letter: the **Encumbrance** column of the member table is wider so the word no longer runs into the neighbouring cell (Encumbrance 14 %, the other columns slightly narrower).

**v3.0.264:** Unused Premium Refund letter (FICCO, 1 member / various members): when the unused premium is ₱1,000 or less (the "deduct" case, including ₱0.00) the first paragraph now says the cooperative **is allowed to deduct** the amount, the table ends with **Total Net Premium to be Deducted** (the various-members summary reads "Summary of Net Unused Premium to be Deducted" / "Total Net Premium to be Deducted"), and the sentence "The Total Net Premium Refund will be returned to your office within fifteen (15) days." is no longer printed. Between ₱0.01 and ₱1,000 the existing "Please deduct the … refund on your next remittance…" sentence stays. Above ₱1,000 nothing changed.

**v3.0.263:** Consolidated Excel (Summary Report, FICCO): the filter / totals row of the sheet (row 4, which only added up the first UA) is left out; the header is rows 1 to 3 and the UA rows start right under it. Columns are sized to their longest entry so large amounts never show as ####. The Google Apps Script is unchanged (still v3.0.262).

**v3.0.262:** Summary Report (FICCO): new **Generate consolidated Excel** button next to Refresh. It reads every UA tab of the selected saved sheet and puts all UAs in **one** Excel sheet with the same columns as the Google Sheet (the four header rows once, with the merged month headers, then the rows of every UA one after the other; dates and numbers are real Excel dates and numbers). It covers the whole sheet, all months, and ignores the filters on the page. **Needs Google Apps Script v3.0.262** (paste `directory-apps-script.gs`, then Deploy > Manage deployments > New version): it adds the read-only `ficcoraw` action.

**v3.0.261:** PDF / Image Converter rebuilt for photos and scans: the picture is enlarged, evenly lit (shadows removed) and straightened before reading; logos, stamps and signatures are copied as pictures instead of being read as text; bold and italic are detected from the pixels; page borders no longer become a table; new **Font for scanned pages** choice (default Times New Roman). **Exact copy** now cleans photos the same way (shadows removed, straightened, cropped to the page border) before putting the page picture in Word. In letters, the **Under Payment** column never shows a minus sign, and the offset summary lists the refund first, then deducts each underpayment from it.

**v3.0.259:** The Administrator panel's Directory tab now has an **Edit** button on each entry (cooperative, branch, addressee, role, address). Saving updates the shared sheet through the admin-only `admdirsave` action, refuses a name that duplicates another entry, and is logged as ADMIN (Activity log action **Edited**). Redeploy `directory-apps-script.gs` as a new version.

**v3.0.258:** Only the Administrator can delete cooperative directory entries. UAs no longer see a Delete button (they can still Use and add entries), and the Apps Script rejects a UA `delete` request. The Administrator panel has a new **Directory** tab that lists every saved entry (with search) and a Delete button; deletes are logged as ADMIN. Redeploy `directory-apps-script.gs` as a new version for the server-side rule to take effect.

**v3.0.257 (December 2026 security patch):** Security: the PDF / Image Converter now opens PDFs with scripting features switched off (`isEvalSupported:false`, `enableXfa:false`), the fix for the pdf.js code-execution flaw CVE-2024-4367 that affects pdf.js 3.11.174; jsPDF upgraded from 2.5.1 to 4.2.1 (both the PDF saver and the converter); the Google Sheet script checks the key before taking its lock, so junk requests can no longer slow real users (**paste and deploy the new directory-apps-script.gs**). Fixes: the Authorization to Deduct page now starts on its own page when printing, is left out of *Print letter only*, and is included in *Save letter as PDF*; a failed *Save as PDF* no longer leaves an empty file.
**v3.0.256:** Compact button bar on the letter form (bigger form area).
**v3.0.255:** Addressee name is always UPPER CASE.
**v3.0.254:** PR e-signature moved a little higher.
**v3.0.253:** E-signature moved a bit left; the PR signature now sits like the letter's.
**v3.0.252:** PR e-signatures now overlap the printed name, like the letter.
**v3.0.251:** Save letter as PDF and Save request form as PDF buttons; PDF files open after saving (can be switched off under Save location).
**v3.0.250:** E-signature is centred on the name of the UA or approver (letter, PR, Word); signature pictures are centred on the pen strokes.
**v3.0.249:** Table entries are corrected automatically (Proper Case names, 0,000.00 amounts, whole numbers, MM/DD/YYYY dates, sentence case wording) in letters and the PR.
**v3.0.248:** Multiple Discrepancies: the underpayment summary shows for any 2 or more underpayment tables, even of the same type.
**v3.0.247:** Cleaner letter form: optional boxes grouped and collapsed, plan name box only for "Other", denial reason only when needed, one datalist, clearer date labels.
**v3.0.246:** Multiple Discrepancies: sections with the same category are placed together, so separated underpayment sections share one heading and one summary.
**v3.0.245:** Letters: a table header (with its headings) is never left alone at the bottom of a page, in the preview and in Word.
**v3.0.244:** Multiple Discrepancies: underpayment + refund letters on the old "Refund" closing now also get the underpayment sentence after the underpayment tables.
**v3.0.243:** Multiple Discrepancies: an old saved "Refund" closing no longer shows the refund sentence when there are only underpayment tables.
**v3.0.242:** Multiple Discrepancies: new Automatic closing (default) puts the right sentence after each underpayment or refund table; summary of net underpayment only for 2+ different underpayment types. Request for Payment names in proper case.
**v3.0.241:** Converter: pictures no longer include table lines or shapes, table frames in scans are no longer copied as pictures, light or coloured table lines are found, text outside a table cell is kept. Fixed duplicate id "pl".
**v3.0.240:** Converter, Excel: columns are found from the full table rows only (summary lines such as "Total Gross Premium Paid ..." no longer join two columns, which had put the Birthdate and Age in one cell on page 2), numbers in a total line go to their own column, and with one sheet per page the pages of the same table share the same columns. Dates stay as text.
**v3.0.239:** Converter, Word \"Editable text + pictures\": tables are rebuilt from the ruled lines on the page (merged cells, two-line cells, per-side borders; a table that was split into separate rows in v3.0.238 now keeps its structure); the page footer (\"Page 1 of 1\") goes into a real Word footer; centered titles keep their line breaks; paragraphs get a little extra width so a line that fit in the original does not wrap in Word. Excel output still uses text positions only.
**v3.0.238:** Converter: new Word mode "Editable text + pictures" (default): real editable text and tables, with logo / header / footer pictures copied in place; new **Convert to Excel (.xlsx)** button (rows and columns rebuilt from the PDF or image, numbers as numbers, optional borders, one sheet per page or one sheet). "Exact copy" and "Plain text only" are kept as options.
**v3.0.237:** Converter: Word output "Exact copy" (page picture, same look) added and made the default; "Editable text" kept.
**v3.0.236:** new PDF / Image Converter, right after Name Splitter.
**v3.0.231:** Save to directory: a real address that contains "Street, Barangay" (e.g. "Macabalan Street, Barangay 20") is no longer mistaken for the placeholder address and refused. Only an address that starts with the placeholder "Street, Barangay" is refused.
**v3.0.230:** Name Checker: the downloaded check report shows gender as M/F instead of Male/Female, and the "Renewals found by comparing names" preview shows the gender of the new and the previous list member.
**v3.0.229:** tool order changed: Matrix of Commission now sits right after Name Splitter in the tool menu.
**v3.0.228:** Name Checker report has a GENDER column (read from the Sex/Gender column of the new list, or of the matched previous list). A Gender column can be chosen for each file.
**v3.0.227:** Name Checker compares names like a person: middle initial or missing middle name, missing Jr./Sr., interchanged surname and first name, married surname change, spelling slips, Ma./Maria, Dela Cruz written together, and birthdate typing slips. Matches are listed for review and can be unticked.
**v3.0.226:** Name Checker now also matches a member whose previous record has no middle name when the birthdate is the same (CATCHAVAN TIRSO = CATCHAVAN TIRSO CABALLERO); shown as "Same birthdate, middle name missing".
**v3.0.225:** Name Checker reads a name split in columns (Last Name, First Name, Middle Name, Suffix) as one name (before it read only the Last Name, so nobody matched), and matches a middle name written as an initial (for example Fundar Mary Jean E = FUNDAR MARY JEAN ESPARTERO). The Birthdate column is also found when its heading is one row above the Last Name heading. A match by middle initial shows as "Name with middle initial" in the check report; when two different previous members fit, or the birthdates differ, it stays in the possible matches to tick.
**v3.0.224:** the Late remittance tab sends to the Late Remittance – LPPI Plan letter (it sent Other Plans before). A letter filled from the calculator is now paged again when the Letter Generator opens, so a long table (for example 600 members) shows all its pages and the closing part (before it showed one page with the table cut off).

## Small screens

The page is built to work on a phone. On screens up to 700 px wide, buttons wrap their text and stay inside the screen, rows of buttons wrap onto a new line, and tables in the Administrator panel become cards. Password boxes have one eye button to show or hide the password (the browser's own eye icon is hidden). Do not name any element (id or class) starting with `ad`, `ads` or `banner`: some phone browsers with a built-in ad blocker hide such elements, which once hid a button. The Administrator panel uses the prefix `mg` instead.

## Google Sheet links (Administrator only)

The Google Sheet links (commission matrix, FICCO sheets, Other Coops sheets) are saved, changed and removed **only by the Administrator**, in the Administrator panel > **Sheet links**. UAs can open and use the saved sheets but have no boxes to add or remove a link. This is enforced in the Google Apps Script (**v3.0.177**, paste and deploy a new version): the save actions (`mxsrcset`, `ficcosrcset`, `ocsrcset`) need the administrator session, so a UA login cannot save a link even by other means. Saved changes are written to the activity log as ADMIN.

- **Commission matrix:** name and Google Sheet link (open the LPPI tab first so the link carries its tab). It feeds both the Matrix of Commission and the Premium calculator.
- **FICCO sheets** and **Other Coops sheets:** add a sheet (name, plus the region for Other Coops) or remove one. At least one sheet must stay saved. Removing a sheet does not change the Google Sheet itself.
- Each new Google Sheet must be shared with the Google account that runs the script; run `authorizeSheets` once after adding a new file.
- The saved links are kept in the script properties, so they are the same for every UA and are not lost when the page is updated.

## Last loaded Google Sheet data

Because reading the Google Sheets takes a while, these screens keep the **last data loaded** in the browser's local storage and show it right away, then read the sheet again in the background and replace it (the screen says "saved copy from ..." until the update arrives):

- **Matrix of Commission:** the cooperative list and the last 30 cooperatives opened; the last cooperative opened is reopened automatically.
- **Premium calculator:** the cooperative list from the commission matrix.
- **Summary Report > FICCO Report** and **Other Coops Report:** the last loaded data and the selections.

The saved copy belongs to the UA who loaded it (another UA logging in on the same browser does not see it). It stays after the tab is closed and after logging out, so the next visit starts fast. It is never a substitute for the sheet: the update always runs, and **Refresh** reads the sheet again from scratch. If the browser storage is full, the tool still works but cannot keep the copy.

## Page refresh

Every tool keeps its last data when the page is refreshed (session storage of the browser tab). It is cleared on log out, when the session ends, or when the tab is closed.

- **Letter Generator:** the open letter is restored (draft in local storage, cleared on log out). If a pasted picture is too big for the browser storage, the letter is still saved without the picture.
- **Premium Calculator:** rates and settings, member rows, the open tab, pro-rated entries and the letter type picks.
- **Age Calculator:** the four dates.
- **Name Checker:** the opened files (kept in the browser's IndexedDB), the chosen columns, the year of coverage, the option and the ticked possible matches.
- **FICCO SRRS:** the report files (kept in the browser's IndexedDB), the month, UA sheet, branch picks, typed amounts and gender choices.
- **Name Splitter:** the opened workbook (kept in the browser's IndexedDB), the ticked sheets, the chosen name columns and the options.
- **Underwriting FAQ:** the search words, section filter and expand state.
- **Summary Report:** see below.

## Summary Report

The **Summary Report** button at the top (next to Underwriting Tools) opens a list of reports, like the Underwriting Tools list. Pick one to open it. The first report is **FICCO**, read from the FICCO monitoring Google Sheet (one tab per UA, named by initials such as JCTA).

- Shows total net premium, total female, total male, total members and total premium adjustments, **per plan name** or **overall (by UA)**, with UA, plan and month filters.
- Net premium is the PREMIUM total column of each month; adjustments are the ADJUSTMENTS column. Totals are added up from the branch and plan rows, not from the sheet's own total row.
- **Branch (FICCO Report):** the filter row has a **Branch** filter and the View has **Per branch**. The cards, the table and the monthly comparison then show only that branch (net premium, male, female, members, adjustments). This needs the Google Apps Script v3.0.188.
- **S.I and C.R monitoring:** one row per branch and plan with premium in the month (month block columns S.I No., S.I Date, C.R No., C.R Date). Pick the **Year** (saved sheet), **Month** and **Branch** in the box to see whether that branch already has its S.I / C.R (they are the same choices as the Saved sheet and Month at the top). Rows with none are marked **No S.I** / **No C.R** as of the day the report was loaded, and can be filtered by status or searched by S.I No., C.R No., branch, plan or UA. The boxes also show total FICCO branches, total plans, S.I / C.R received and not received.
- **Deposits per month:** per UA and month, the deposited amount (Premium amount indicated in D.S) against the sheet's net premium with the difference, the date deposited (D.S date), date forwarded to treasury and date received by UA (Date received S.I from treasury). When a UA typed one date for the whole month it shows once; different dates show as first – last.
- **Saved sheets:** the Administrator saves each sheet (name, for example FICCO 2027, and Google Sheet link) in Administrator panel > Sheet links. All UAs see the same saved list. Next year, the Administrator saves the new link and you compare.
- **Comparison:** month by month with the change from the previous month, and year to year against another saved sheet, for net premium, members, female, male or adjustments.
- **Page refresh:** the last loaded data, the open report and the filters are kept for the browser tab (session storage) and shown at once after a refresh while the numbers update in the background. They are cleared on log out or when the session ends.
- **Refresh** reads the sheet again; auto-refresh runs every 5 minutes while the page is open.
- **Other Coops** (second item in the Summary Report list): production of the other coops, combined from the saved Google Sheet files. Every visible sheet tab (hidden tabs are skipped) that has the production columns is added together, found by its header names. The header row is searched in the first 40 rows of each tab (Region 9 and 10 have a title block, so their headers are on row 8), so new tabs, new rows, inserted columns and a moved header row are picked up on the next refresh without any change to the script. A tab is read when it has **COOP NAME** (or COOPERATIVE'S NAME) and **GROSS PREMIUM** headers; other tabs, such as Voucher, are listed as not read. The A.R. date can be a real date, a number or text such as `1.12.26`, `03.20.2026` or `3/20//26`; if it cannot be read, the date received is used. The UA is read from the UA column or **UA ASSIGN**, and Male / Female from **MALE COUNT** / **FEMALE COUNT** or **PER UA NO. OF APPROVED MALE / FEMALE MEMBERS**. Where the CSA left Gross premium, Service fee or Net premium empty, the AS PER UA amounts are used. TOTAL and PREPARED BY lines under the table are ignored. The saved link must be a Google Sheet (an Excel file uploaded to Drive must first be opened and saved as a Google Sheet). Region 13 (under marketing Rosalina D. Martinez and Erwin M. Martinez) comes first; the Administrator adds Region 10, Region 9, BARMM and others (name, region and Google Sheet link) in Administrator panel > Sheet links. All saved sheets are loaded at the same time, and the line under the sheet list shows which ones have loaded (✓), are still loading (…) or failed (✗). The Saved sheets dropdown only picks a sheet for the Administrator to remove; every saved sheet is always combined in the report. The cards and table show the original gross premium (AR AMOUNT) and the approved total sum insured (TOTAL SUMINSURED) beside the approved gross premium, service fee and net premium. Under the table, "Columns read in each sheet" lists the column letter found for every field of each tab, so the layout can be checked against the Google Sheet. Under the table, "Pending A.R. list" shows each A.R. that was received but has no Date Processed (A.R. no., date, coop, region, sheet tab and row number) for the current filters, so the pending count can be checked against the Google Sheet. A number typed as text with a typing error (for example 8.818.57 or 8/0) is counted as 0 and shown in the note under the table as a sheet error cell, the same way the Google Sheet's own SUM ignores it; fix the cell in the sheet.
  - **Column layout (script v3.0.222):** the columns are worked out from the **Region 13** sheet (its most common tab layout). Region 9 and Region 10 sheets are read with that same layout and not by their own headers, because they will be changed to the Region 13 format. Until they are changed, their figures can be wrong. Region 13 is still read by its own headers. Marketing name comes from the **AGENT** column (CR in Region 13; MKT INCHARGE only if a tab has no AGENT column). Needs `directory-apps-script.gs` v3.0.223 pasted and deployed as a new version. A source counts as Region 13 when its Region (or name) says 13.
  - Shows total A.R. received (every A.R. no. of the green Underwriting area that has a valid Date Received; each A.R. no. row counts), A.R. processed (those that also have a valid Date Processed), Refund / other (the Refund Count column) and A.R. pending (received less processed), plus gross premium, coop service fee, net premium, male, female and members, **per plan, per coop, per marketing, per region or per UA**, with region, UA, marketing, plan, year and month filters. The UA is read from the sheet's UA column (initials or name): JLJS, JCTA, KRMO (or KRO), HCOO (or HCO); blanks and anything else count as Others. Sheets made of several tabs are combined; tabs without the coop / gross premium headers are listed under the table.
  - The month is the A.R. date. Members come from the Male count and Female count columns, so rows not yet processed by Underwriting show 0.
  - Comparison: month by month and year against year, for net premium, gross premium, service fee, members, female, male, A.R. received, processed or pending.
- The Google Apps Script (v3.0.167) reads the sheet, so the sheet needs no public sharing. Share it with the Google account that owns the script, paste the new `directory-apps-script.gs`, run **authorizeSheets** once, then deploy a new version.

## Administrator panel: saving marketing and approvers (v3.0.221)

- **Fixed in v3.0.221:** the Administrator window always opened empty (the list loader filled a different variable from the one the window shows), so saved marketing, approvers, bank accounts and UA links looked lost after closing the window, and the next Save could replace the saved list with only what was typed that time. The window now shows what is saved in the Google Sheet, and **Save changes** is blocked until that saved list has been read, so it can never overwrite it with an empty list. The check after saving also covers bank accounts.
- **Needs the new `directory-apps-script.gs` (v3.0.221) pasted and deployed as a new version:** the Administrator pass now lasts 1 hour (restarts with each use) and the previous roster is kept in row 3 of the **Roster** sheet as a backup.

- Marketing, approvers and bank accounts typed in the Administrator window are no longer replaced when the window finishes loading from the Google Sheet, or after force log out, remove or add UA. Entries stay until **Save changes** is pressed.
- After **Save changes** the tool reads the Google Sheet back. It says **Saved and confirmed** only if the sheet really kept the names; otherwise it says **NOT SAVED** and asks for the latest `directory-apps-script.gs` to be pasted and deployed as a new version.
- Save messages and errors scroll into view (before, they appeared at the bottom of the window and were easy to miss).

## Letter Generator

- **Letter types by category:** Confirmation of Coverage (CL), I-CARD, Underpayment, Premium Refund, Deficiency, Request for FME, Payment for Underpayment (Approval), Late Remittance, Certificate of No Previous Coverage, Renewal Notice, Authority to Deduct (ATD), Transmittal, Cancellation, Multiple Discrepancies (combined sections), and Customized Letter (a blank letter with your own title, text, optional reference and tables with any number of rows and columns).
- **Live letter preview** that paginates like the printed letter. The preview stays blank until a letter type is chosen. Names of insured in the letter tables are shown in proper case.
- **Downloads:** Word (`.docx`), Save letter as PDF, Excel request form (`.xlsx`), Save request form as PDF, and Print all, Print letter only, and Print PR only (the request for payment form). In the request for payment form, the Reason and Particulars of each member can be typed freely. Its reference line shows the letter's A.R. / S.I. / C.R. number and date; if the letter was filled in with the 1CISP invoice number and date instead, those are shown.
- **Underpayment amounts** are rounded to 2 decimals per member, so the total, service fee and net add up.
- **Refund sentence in combined letters (v3.0.222):** in Multiple Discrepancies and the report-style combined letter, with the closing sentence set to Refund, the sentence (for example *The Total Net Premium Refund will be returned to your office within fifteen (15) days.*) now sits right after the last refund table (and its summary), before the other sections such as Late Remittance. It stays at the end only when every section is refund-related.
- **Refund ending sentence:** with *Returned to your office (15 days)* selected, a net refund of ₱1,000 or less says *Please deduct ... refund on your next remittance* instead; the grey text in the manual box shows the wording the letter really uses. Choose *Always returned to your office (15 days)* to keep the 15-day wording for any amount, or type your own sentence in the box.
- **Save location:** Save as (ask each time, default), save to a chosen folder, or normal browser download. Folder and Save as work in Chrome and Edge on a computer. **Open PDF files after saving** (on by default) opens a saved PDF in a new browser tab; if the browser blocks the pop-up, an **Open the PDF** link shows instead. A web page cannot open Word or Excel itself; with Browser download, use the browser's "Always open files of this type" on the download once.
- **Save as PDF buttons:** **Save letter as PDF** and **Save request form as PDF** make a PDF that looks like the preview (letter-size pages, picture-based, so the text cannot be selected) and need an internet connection the first time to load the PDF libraries.
- **Drafts:** the last letter is restored automatically after a page refresh, and named drafts can be saved, duplicated and deleted. When logged in, drafts are saved to your own folder in the shared Google Drive folder (one folder per UA; the script keeps each UA out of the others' folders).
- **Cooperative directory:** remembers cooperatives, branches and managers and fills in name, position and address. A shared list is kept in a Google Sheet so every UA sees the same entries. Backup and import are available.
- **Reference types:** A.R. No., S.I. No. and C.R. No. (reference and date shown in bold in the letter).
- **Underpayment – Substandard rate (CIS) (v3.0.219):** a letter type under Underpayment for substandard-rate underpayments encoded in the CIS system. Its **Reference type** list also has **Batch No.** (the default for this letter), with a **Reference CIS PS no.** box and an **Effectivity date** (shown as month and year). The first paragraph then reads *...encoded in the CIS system under Batch (batch no.) (Reference CIS PS: ... with Effectivity Date: ...)*. The table has Substandard Rate, Term, Original Sum Insured, Correct Premium Due (With Sub-standard Rate), Adjusted Sum Insured, Original Premium Due and Additional Payment, with a 15% service fee by default. Each member has an optional **Medical condition** box, shown in quotes under the name. The letter ends with the CIS steps (locate, click the eye icon, Accept or Adjusted Sum Insured) and the 15-day remittance reminder. If another reference type is chosen, the usual A.R. / S.I. / C.R. wording is used. The Premium calculator's Underpayment tab can send rows to this letter type too. The Word file name uses the batch number, without a date.

## Header

- **Account menu:** after login, a "Welcome! (your name)" pill appears at the top right. Click it to open **Change password** or **Log out**.
- On small screens the Preview button scrolls to the letter preview. A failed or slow check of the login session (common on phones) no longer logs you out; only a confirmed ended session does.
- On small screens the subtitle is hidden, the header items wrap, and on phones and short screens the header stops sticking, so the letter has more room.

## Login and administration

- While logged out, the login box is the only thing on the page: every tool is hidden and the page cannot be scrolled behind it (also on phones).

- UAs log in with their name and password. Passwords are stored as hashed values, not readable text.
- Users can change their own password (minimum 12 characters) from the account menu. Repeated wrong tries lock a name for a short time.
- Sessions end after 24 hours without activity.
- An Administrator panel (button on the login screen) lets the admin reset or unlock UA passwords (on phones the Reset password section scrolls into view above the keyboard), force log out, add or remove UAs, manage marketing contacts, approvers and bank accounts, and view the activity log.

## How it works

- Everything runs in the browser from one HTML file. No build step.
- Shared data (UA list, directory, roster, activity log) is stored in a Google Sheet through a Google Apps Script web app (`directory-apps-script.gs`).
- The Word and Excel libraries (`docx`, `exceljs`) load from cdn.jsdelivr.net, so an internet connection is needed to generate those files.
- A content security policy limits the page to its own code, those two libraries and the Google Apps Script address. Each library link carries an integrity hash, so a changed file will not run.
- Drafts and settings are kept in the browser's local storage. The saved draft is cleared on log out.

## Use

1. Open the deployed page (or `index.html`) in Chrome or Edge.
2. Log in with your UA name and password.
3. Pick a tool in the tool bar. For letters, choose a letter type, fill in the details, and check the preview.
4. Press **Download Word (.docx)** and choose where to save it.

## Deploy

The tool is a static page. It can be hosted on any static host, such as Netlify (Netlify Drop) or Cloudflare Pages. Upload `index.html` (and `directory.json` if you use the offline directory backup).

To change the shared data connection, set up the Google Sheet and Apps Script from `directory-apps-script.gs`, then place the web app address in the `DIR_API` setting in `index.html`.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole tool |
| `directory-apps-script.gs` | Google Apps Script for the shared Google Sheet |
| `directory.json` | Optional directory backup |
| `README.md` | This file |

## Adding a new tool

1. Add a section to `index.html` next to `<div id="nsApp" class="tool-off">`, with its own id and the class `tool-off` (hidden until chosen).
2. Add one line to the `TOOLS` list in the tool bar script (`{id, label, el}`). It appears in the Underwriting Tools list by itself. Keep the label in title case (for example, Letter Generator) to match the other tools.
3. Add the new section's id to the `shell` list in the login script so it is locked before login, and hide it in print if needed.
4. Use only the libraries already loaded (`docx`, `exceljs`), or add a new library link with an integrity hash and allow its host in the content security policy.

## Changing the tool

Each change bumps the version number, which is set in one place in `index.html` (`APP_VER`, used for the page title and the login box). There is no change log inside the page.

## Notes

This is an internal tool. Keep the repository private, because the page contains the Apps Script web app address and staff contact details.

Layout (v3.0.178): every tool page uses the full page width. Matrix of Commission and Underwriting FAQ show two columns on wide screens and one on narrow screens.
Letter Generator (v3.0.179): on screens wider than 1280 px the form takes half the page and the preview the other half.
Premium calculator (v3.0.180): on screens wider than 1100 px the boxes sit side by side (Rates and settings next to Summary).
Letter form (v3.0.181): on screens wider than 1280 px the single-field boxes sit in two columns; checkboxes, text areas and sections stay full width, and an odd field out takes the full row.

- **Loading note:** while the page waits for Google Sheets, a plain text note ("Loading from Google Sheets…") shows in the Summary Reports, Matrix of Commission, Premium calculator and Administrator panel. Nothing shows at the top of the page.

**v3.0.232:** Late remittance tables: last header is always "A.R." (S.I. only in the first column).

**v3.0.233:** Late remittance "No. of days": filled automatically when the reference is A.R. (effectivity to A.R. date); S.I. / C.R. stay manual.

**v3.0.234:** Late remittance tables: A.R. no./date auto-fills when the reference is A.R. (typed by hand for S.I. / C.R.); No. of days is always calculated from the row's A.R. date and effectivity date.

**v3.0.235:** Late remittance "No. of days" is the gap between the A.R. date and effectivity date, never negative.
