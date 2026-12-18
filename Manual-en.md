# FJConcilIA 4.1 for Windows x64

## Start safely

Choose the MSI for a per-user installation or extract the entire portable ZIP into a private writable folder. Select English in the installer. The selector next to Back up changes language while keeping your session, tab and selections. Never run a portable copy directly inside a ZIP.

The installed edition keeps data under %LOCALAPPDATA%\FJConcilIA\Datos. Portable data lives in Datos next to the executable. Do not share a used portable installation. Keep an external encrypted backup and close the program before removing storage.

Create a user with a unique password of at least 14 characters. Save the recovery code separately. Select Recover access if necessary. Without the password or recovery key, recovery may be impossible. Five failed attempts temporarily block local login. Sign out and lock the computer when unattended.

## Match and review

1. Choose New reconciliation, enter the account and period, and select a calendar-day tolerance.
2. Load the ledger on the left and bank statements on the right. With the included Mayor.csv and Banco.csv and a one-day tolerance, expect three groups and two pending transactions.
3. Ctrl-select files with identical layouts, sheet positions and header rows. Avoid overlapping periods. Review header mapping. Use whole CLP with a signed amount or separate positive inflows and outflows. Ledger debit and bank credit are positive. Use numeric dates in day/month/year or year-month-day order.
4. Opening balances, repeated headers and recognized summaries are skipped. Review all remaining rows. Use CSV, TSV, TXT, XLS, XLSX, XLSM or supported CLP OFX/QFX statements. For very large files prefer CSV and allow sufficient memory.
5. Exact non-empty document IDs and equal signed amounts are matched first within 10 days. Then equal signed amounts within the selected tolerance are ranked by document, shared description words and row order. Finally 2–5 entries may match a single opposite-side entry of the same sign within 2 days. Review matched groups by double-clicking. Compare references and evidence before accepting results. Ctrl-select one or several pending rows on each side to link equal totals. Manual links ignore dates and identifiers. Unlink returns the rows to Pending.
6. Draft entries are suggestions for outstanding bank rows. The application never posts to an ERP. Net movement is not a closing balance.

## Export, backup and deletion

Export PDF, Word, Excel, CSV or JSON. Password-protected reports use .fjreport. Use Open protected report at sign-in to create an unencrypted copy. Reports cannot restore an account.

Back up saves an encrypted .fj4 file. Restore as a new user using the original backup password. Earlier .caja backups are supported. Verify totals after migration. The application keeps up to three automatic local copies in Datos\Backups. Changing credentials or deleting a reconciliation retires previous automatic copies for that user. Separate manual backups keep their original credentials.

Security & deletion lets you rotate credentials, view activity or remove a reconciliation or history. Type DELETE to confirm. The user, activity log, original input files and independent copies remain. This is not forensic disk erasure. See [Privacy](../PRIVACY.md).
