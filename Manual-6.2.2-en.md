# FJConcilIA 6.2.2 · Windows x64

The PDF footer now uses a more legible font on every page, including transaction details. Calculations and Excel formatting are unchanged. Back up your profile before upgrading.

Executive reports separate credits, debits and net amounts. Excel links totals across both sheets and PDF page numbers continue through transaction details. Back up your profile before upgrading. Blank identity fields display as “Not specified”. Review alerts even when the difference is zero.

## Previous closing items and import checks

Select your company, bank and account. Choose **OTHER BANKS** to enter an institution outside the Chilean list. Keep the same account details and currency when continuing a previous month.

1. Load the ledger and bank statement. Review the mapped journal and operation numbers. Two-digit years are interpreted as 2000–2099.
2. The optional **Previous closing items** file replaces automatic carryover. Include Type, Document, Date, Description and signed Amount. For the ledger use Outstanding check with a negative amount or Deposit in transit with a positive amount.
3. The application blocks outstanding-item layouts in the statement slot and statements with at least 80% of entries outside the ledger months. Confirm warnings for fewer than five transactions or both balances missing only after review. A missing opening or closing balance leaves the control unverified.
4. Review the opening balance and carried items, especially deposits with different references. Check proposed fees, duplicates and date warnings. Open prior checks appear in Schedule 1.


1. Back up your profile before updating from 6.0.1. Close all windows. Keep the backup for rollback.
2. Choose one package from [Downloads](https://flackbull.github.io/FJConcilIA-Descargas/en.html). Verify SHA-256. Packages are unsigned. Keep Windows protections enabled if execution is blocked.
3. Select English or Spanish in the EXE or MSI. For portable use, extract the whole ZIP into a new private folder and open FJConcilIA.exe.
4. Create a local user and select your company, account and period. Import the ledger and bank statements in the same currency. Check dates, columns and signs before matching.
5. Set the date tolerance. Matching documents allow ten days. Matching check numbers have no date limit. Review reused numbers.
6. Check matches, especially ties, pending items and draft accounts before booking adjustments. Export your report and make a separate backup. Reports cannot restore profiles.
7. Close the app and uninstall via Windows Settings → Apps. The installed profile is retained. For portable use, back up Datos before removing the folder.

## New in 6.1.0

- New periods default to ±3 days. The amount difference must be below 5% by default. Set zero to disable this rule.
- For a saved period choose **Edit**, adjust the days, enable **Recalculate automatic matches** and save. Manual links are retained.
- Under **Export Executive Report**, choose **Reconstructed statement as text (.xlsx)**. Balances follow import order. Keep the original bank statement. Store any unencrypted Excel copy in a private location.

[Security and privacy](SECURITY.md)

## Currency and report language

- Choose the default currency in **Settings** or change it in **New reconciliation**. The preview uses a sample. Full validation checks the files from both sides.
- Use one currency per reconciliation. No exchange conversion is performed. If only one source identifies the currency, check the other inputs use that same unit. Automatic mode defaults to CLP without explicit markers. A dollar sign alone does not identify USD. Select USD manually when needed.
- CLP uses whole pesos. USD allows cents, such as 1,234.56 or 1.234,56. Avoid ambiguity by entering 1234 or 1234.00 instead of 1,234. Do not combine currencies.
- Select **Report language** at export. Choose installation language, Spanish or English. Portable defaults to the saved app language. Source descriptions and user-entered names are preserved. Excel uses local number separators.
- To downgrade, restore your prior backup. Confirm missing opening balances manually in older profiles.

## Bank and accounting details

In **New reconciliation** or **Edit**, enter a company or choose one from history. Select the frequent account if several exist. Enter the bank, account type and account number. The optional RUT is checked for its verification digit. Pick a chart entry or enter both the ERP code and name. Each period stores its own details. Older periods retain their previous reference. Add details by editing the period without replacing transactions or changing tolerance.

## Executive report

1. Select **Export Executive Report (Excel / PDF)** and choose the format. Excel includes a formula summary and filterable details. PDF works without Excel installed. Both include all transactions in the selected language and separate amounts from proposed entries.
2. Check closing balances and A − B. Duplicates are excluded from items in transit. The summary lists reversals and adjustments for differences. Review prior checks and Schedule 4 before approving entries.
3. Account numbers are masked by default, showing only the last four digits of longer numbers. Turn masking off in period settings to show the full number. Review free text separately for sensitive information.
4. Enable protection for an encrypted .fjreport or confirm unencrypted export. **Export** retains the technical CSV and other existing formats.

## Getting started with 6.1.0

1. Select **Create account**, enter a name and confirm the password. Keep the recovery code safe. After confirmation, **Sign in**.
2. Drag the divider and use **A−** or **A+** on each panel. Under **Settings**, disable **Show help on hover** if desired. Manage the 291 default accounts there. Back up and review pending entries before editing or deleting accounts.
3. Import UTF-8 or Windows-1252 CSV with semicolons or commas. Quote decimal values in comma-delimited files. Excel also recognises **Detalle Transacción**. Timestamps such as 01-03-2027 09:15:00 and 2027-03-01T14:20:00 retain the date only.
4. For CLP, complete debit and credit columns take priority. Both 450.000 and (450.000) are outflows in Haber or Cargos. In Monto ($), 890.000- is negative and $ 1.250.000 is positive. Whole CLP amounts can end in ,00. Correct fractional pesos at the source. They are never silently rounded.
5. Individual matches more than two days apart require a matching document, RUT or significant keyword. Check similar customer names before posting adjustments.

## Audit checks in 6.1.0

- Put the earliest statement first. Confirm opening balances from the first file on each side in the header. Missing values default to zero with a warning.
- Copies remain in source data. Pairs with differences only adjust the amount of the difference. Ties and searches exceeding the work budget need manual review.
- Column detection prioritizes Folio, Docto. or Documento and recognizes Referencia or Operación. Comprobante is only used when none of those identifiers are present. Check the selected fields before importing.
- For groups of two or more entries, each part must be within two days of the target and share at least one meaningful word with its description. Amounts must sum exactly and have the same sign. A global tolerance of ±15 days does not extend this limit. Generic words or numbers alone are insufficient.
- Updating leaves saved periods unchanged. If Comprobante was used instead of Docto., back up your account and test the originals in a new reconciliation. Check identifiers before reviewing earlier groups. Changing the tolerance and saving recalculates automatic matches and preserves manual links.

## Restore bank descriptions

Excel and CSV imports now map “Descripción Movimiento” to the description field. Header comparisons tolerate differences in accents, spacing and capitalization across statements with the same column order. Transaction text retains accents and ñ.

1. Back up the account and open the saved reconciliation. Under **Edit**, select **Reimport statements · Restore blank descriptions**.
2. Choose the original bank statements without changing their names, sheet or row order. Check the **Description** column and select **Review descriptions**.
3. Review the counts and sample. If they agree with the statement, select **Fill descriptions**. You can cancel without saving.

Only blank bank descriptions matching the file, row, date, signed amount and available identifiers are filled. Automatic and manual matches, outstanding entries, edits and existing descriptions are preserved. Ambiguous rows remain unchanged. **Replace transactions and matches for this period** is a separate action that replaces the reconciliation.

### Balances and totals

Excel and CSV imports retain payments such as PAGO TOTAL FACTURA and Abono saldo anterior. Summary labels such as TOTAL GENERAL and SALDO ANTERIOR ACUMULADO are still excluded.

**If you used Preview 4**, back up your data and import the original files again in a new reconciliation. Updating does not automatically recover previously skipped rows. Check transaction counts and amounts against both originals before approving adjustments.

## Session and settings

- At sign-in, **Remember password** stores credentials protected by your Windows profile after successful authentication. Anyone using your Windows session may gain access. To remove the saved password, clear the checkbox and sign in successfully. Idle sign-out requires typing your password again.
- **New window** starts with a blank workspace. Windows share one account and history. Signing out affects all windows.
- Use **Settings** to change your password or choose **Automatic**, **Light** or **Dark**. Automatic follows the Windows theme. **Delete data** retains deletion controls and the activity log.

## Audit changes in 6.1.1

- Direct coverage counts both rows of exact, date or check one-to-one matches across ledger and statement transactions. Opening balances are excluded. Groups, manual matches, reversals, differences, carryovers, duplicates and pending items are reported separately.
- Check input filenames and formats in PDF and technical CSV. Six audit fields follow the original eleven columns. Metrics refer to the full period.
- Check running balance mapping and choose a signed amount or separate inflow and outflow columns. Outstanding checks require no journal entry.
- If you installed a test build numbered 6.1.1, back up your profile and uninstall that test build before installing this release.

## Exporting in 6.1.2

- The technical CSV retains 17 semicolon-delimited columns. English direct coverage appears as 56.00%.
- Source details include filename, format and Excel worksheet when available. Older periods may lack worksheet information.
- PDF Schedule 2 widens descriptions. In Schedule 4, Δ = |Bank| − |Ledger|. A smaller bank debit produces a negative alert and a positive ledger adjustment. Do not post the alert as a second adjustment.

## PDF reports in 6.2.2

Executive and technical reports show “FJConcilIA/N” on every page. Numbering continues from the summary through schedules and details. View the title, author and subject in PDF properties. To apply the new layout to an existing period, open the reconciliation and export a new PDF. No recalculation is needed.
