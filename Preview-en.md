# FJConcilIA 5.0 Preview 6 · Windows x64

1. Back up before updating. Use sample data. Internal version 5.0.5 upgrades earlier previews and can coexist with 4.1.2.
2. Choose one package from [Downloads](https://flackbull.github.io/FJConcilIA-Descargas/en.html). Verify SHA-256. Packages are unsigned. Keep Windows protections enabled if execution is blocked.
3. Select English or Spanish in the EXE or MSI. For portable use, extract the whole ZIP into a new private folder and open FJConcilIA.exe.
4. Create a local user and select your company, account and period. Import the ledger and bank statements in CLP. Check dates, columns and signs before matching.
5. Set the date tolerance. Matching documents can be paired up to ten days apart. Duplicates are ranked by similarity with row order breaking ties. Groups of two to five entries are checked in both directions within two days.
6. Check matches, especially ties, pending items and draft accounts before booking adjustments. Export your report and make a separate backup. Reports cannot restore profiles.
7. Close the app and uninstall via Windows Settings → Apps. The installed profile is retained. For portable use, back up Datos before removing the folder.

[Security and privacy](SECURITY.md)

## Importing in Preview 6

Excel and CSV imports now map “Descripción Movimiento” to the description field. Header comparisons tolerate differences in accents, spacing and capitalization across statements with the same column order. Transaction text retains accents and ñ.

If an earlier import left descriptions blank, back up your account and import the originals into a new reconciliation. Check the bank descriptions before matching. Updating the app does not fill in previously saved rows.

### Balances and totals

Excel and CSV imports retain payments such as PAGO TOTAL FACTURA and Abono saldo anterior. Summary labels such as TOTAL GENERAL and SALDO ANTERIOR ACUMULADO are still excluded.

**If you used Preview 4**, back up your data and import the original files again in a new reconciliation. Updating does not automatically recover previously skipped rows. Check transaction counts and amounts against both originals before approving adjustments.

## Session and settings

- At sign-in, **Remember password** stores credentials protected by your Windows profile after successful authentication. Anyone using your Windows session may gain access. To remove the saved password, clear the checkbox and sign in successfully. Idle sign-out requires typing your password again.
- **New window** starts with a blank workspace. Windows share one account and history. Signing out affects all windows.
- Use **Settings** to change your password or choose **Automatic**, **Light** or **Dark**. Automatic follows the Windows theme. **Delete data** retains deletion controls and the activity log.
