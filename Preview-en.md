# FJConcilIA 5.0 Preview 4 · Windows x64

1. Back up before updating. Use sample data. Internal version 5.0.3 upgrades earlier previews and can coexist with 4.1.2.
2. Choose one package from [Downloads](https://flackbull.github.io/FJConcilIA-Descargas/en.html). Verify SHA-256. Packages are unsigned. Keep Windows protections enabled if execution is blocked.
3. Select English or Spanish in the EXE or MSI. For portable use, extract the whole ZIP into a new private folder and open FJConcilIA.exe.
4. Create a local user and select your company, account and period. Import the ledger and bank statements in CLP. Check dates, columns and signs before matching.
5. Set the date tolerance. Matching documents can be paired up to ten days apart. Duplicates are ranked by similarity with row order breaking ties. Groups of two to five entries are checked in both directions within two days.
6. Check matches, especially ties, pending items and draft accounts before booking adjustments. Export your report and make a separate backup. Reports cannot restore profiles.
7. Close the app and uninstall via Windows Settings → Apps. The installed profile is retained. For portable use, back up Datos before removing the folder.

[Security and privacy](SECURITY.md)

## Importing in Preview 4

Excel and CSV imports now skip opening balances, totals and summaries in Spanish before checking dates and amounts. This includes SALDO ANTERIOR ACUMULADO on row 6. Rows without a date and with empty or zero amounts are skipped as well.

**Before reconciling**, compare transaction counts and amounts against the originals. Summary labels anywhere in a description can exclude real payments such as PAGO TOTAL FACTURA. If this happens, clarify the description in a copy without the reserved word and keep the original.

## Session and settings

- At sign-in, **Remember password** stores credentials protected by your Windows profile after successful authentication. Anyone using your Windows session may gain access. To remove the saved password, clear the checkbox and sign in successfully. Idle sign-out requires typing your password again.
- **New window** starts with a blank workspace. Windows share one account and history. Signing out affects all windows.
- Use **Settings** to change your password or choose **Automatic**, **Light** or **Dark**. Automatic follows the Windows theme. **Delete data** retains deletion controls and the activity log.
