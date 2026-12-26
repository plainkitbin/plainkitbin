# Sample bank statement files

All data in these files is invented: the names, companies, amounts and account numbers belong to nobody. The IBAN in the camt.053 file is a widely used example IBAN.

| File | Format | What it shows |
| --- | --- | --- |
| mt940.sta | SWIFT MT940 | One statement with an opening balance, two transactions (one debit, one credit) and a closing balance |
| camt053.xml | ISO 20022 camt.053 | One statement with an opening balance (OPBD), one incoming and one outgoing entry and a closing balance (CLBD) |
| bai2.bai | BAI2 | A file header, one group, one account with opening and closing ledger balance, two detail records and the trailers |

Open a file in the converter for its format: the opening balance plus the transactions equals the closing balance.

The files are under the licence of this repository (MIT, see LICENSE).
