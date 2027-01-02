# PlainKitBin: free bank statement converters and sample files

Free browser converters for MT940, camt.053, BAI2, OFX/QFX, QIF, QBO, Norma 43 and CODA bank statement files.
The file stays in your browser and is not uploaded.
For MT940, camt.053, BAI2, Norma 43 and CODA the converter checks that opening balance + transactions = closing balance, when the file states both balances.
OFX states no opening balance, so the page says that completeness was not checked.
A .qbo file is read as OFX and states no opening balance either, and a QIF file names no balance, so their pages say the same.
The first 50 transactions can be downloaded as CSV.
The French CFONB 120 page has a reader of its own: it checks the balances and exports every movement as CSV.

| Format | Converter | Code lookup | Sample file |
| --- | --- | --- | --- |
| MT940 | [MT940 to Excel](https://plainkitbin.com/mt940-to-excel.html?d=github) | [MT940 codes](https://plainkitbin.com/mt940-transaction-codes.html?d=github) | [mt940.sta](https://github.com/plainkitbin/plainkitbin/blob/main/mt940.sta) |
| camt.053 | [camt.053 to Excel](https://plainkitbin.com/camt053-to-excel.html?d=github) | [camt.053 codes](https://plainkitbin.com/camt053-transaction-codes.html?d=github) | [camt053.xml](https://github.com/plainkitbin/plainkitbin/blob/main/camt053.xml) |
| BAI2 | [BAI2 to Excel](https://plainkitbin.com/bai2-to-excel.html?d=github) | [BAI2 codes](https://plainkitbin.com/bai2-code-list.html?d=github) | [bai2.bai](https://github.com/plainkitbin/plainkitbin/blob/main/bai2.bai) |
| OFX, QFX | [OFX to Excel](https://plainkitbin.com/ofx-to-excel.html?d=github) | none | [on the sample page](https://plainkitbin.com/bank-statement-sample-files.html?d=github) |
| QIF | [QIF to CSV](https://plainkitbin.com/qif-to-csv.html?d=github) | none | [on the sample page](https://plainkitbin.com/bank-statement-sample-files.html?d=github) |
| QBO | [QBO to CSV](https://plainkitbin.com/qbo-to-csv.html?d=github) | none | [on the sample page](https://plainkitbin.com/bank-statement-sample-files.html?d=github) |
| Norma 43 | [Norma 43 a Excel](https://plainkitbin.com/norma-43-a-excel.html?d=github) | [Norma 43 codes (Spanish)](https://plainkitbin.com/norma-43-conceptos.html?d=github) | [on the sample page](https://plainkitbin.com/bank-statement-sample-files.html?d=github) |
| CODA | [CODA naar Excel](https://plainkitbin.com/coda-naar-excel.html?d=github) | [CODA codes (Dutch)](https://plainkitbin.com/coda-transactiecodes.html?d=github) · [CODA codes (French)](https://plainkitbin.com/coda-codes-operations.html?d=github) | [on the sample page](https://plainkitbin.com/bank-statement-sample-files.html?d=github) |
| CFONB 120 | [Relevé CFONB 120 vers Excel](https://plainkitbin.com/cfonb-120-en-excel.html?d=github) | none | [button on the page](https://plainkitbin.com/cfonb-120-en-excel.html?d=github) |
| Zengin (全銀) | [全銀フォーマットをExcelに変換](https://plainkitbin.com/zengin-excel-henkan.html?d=github) | none | [button on the page](https://plainkitbin.com/zengin-excel-henkan.html?d=github) |
| camt.054 | [camt.054 in Excel](https://plainkitbin.com/camt054-in-excel-umwandeln.html?d=github) | none | [button on the page](https://plainkitbin.com/camt054-in-excel-umwandeln.html?d=github) |
| MT940 (Polish) | [MT940 do Excela](https://plainkitbin.com/mt940-do-excela.html?d=github) | [MT940 codes](https://plainkitbin.com/mt940-transaction-codes.html?d=github) | [button on the page](https://plainkitbin.com/mt940-do-excela.html?d=github) |

All data in the sample files is invented. The repository is under the MIT licence (see LICENSE).

[What each sample file shows](https://github.com/plainkitbin/plainkitbin/blob/main/sample-files.md)

All samples, including the harder ones: [Sample bank statement files](https://plainkitbin.com/bank-statement-sample-files.html?d=github)

In German, Dutch and French: [MT940 in Excel (Deutsch)](https://plainkitbin.com/mt940-in-excel-umwandeln.html?d=github) · [camt.053 in Excel (Deutsch)](https://plainkitbin.com/camt053-in-excel-umwandeln.html?d=github) · [MT940 naar Excel (Nederlands)](https://plainkitbin.com/mt940-naar-excel.html?d=github) · [CAMT.053 naar Excel (Nederlands)](https://plainkitbin.com/camt053-naar-excel.html?d=github) · [CODA vers Excel (Français)](https://plainkitbin.com/coda-vers-excel.html?d=github)

By bank: [ING (Nederlands)](https://plainkitbin.com/ing-mt940-excel.html?d=github) · [Rabobank (Nederlands)](https://plainkitbin.com/rabobank-mt940-excel.html?d=github) · [ABN AMRO (Nederlands)](https://plainkitbin.com/abn-amro-mt940-excel.html?d=github) · [bunq (English)](https://plainkitbin.com/bunq-mt940-excel.html?d=github) · [Sparkasse (Deutsch)](https://plainkitbin.com/sparkasse-camt053-excel.html?d=github) · [Bank Millennium (Polski)](https://plainkitbin.com/millennium-mt940-excel.html?d=github) · [PKO BP (Polski)](https://plainkitbin.com/pko-bp-mt940-excel.html?d=github) · [PKO BP (Slovensko) (Slovenčina)](https://plainkitbin.com/pko-bp-slovensko-mt940-excel.html?d=github) · [BNP Paribas (Polski)](https://plainkitbin.com/bnp-paribas-mt940-excel.html?d=github) · [mBank MT940 (Polski)](https://plainkitbin.com/mbank-mt940-excel.html?d=github) · [Citi Handlowy (Polski)](https://plainkitbin.com/citi-handlowy-mt940-excel.html?d=github) · [Alior Bank (Polski)](https://plainkitbin.com/alior-mt940-excel.html?d=github) · [ČSOB (SWIFT) (Slovenčina)](https://plainkitbin.com/csob-mt940-excel.html?d=github) · [ČSOB MultiCash (Slovenčina)](https://plainkitbin.com/csob-multicash-mt940-excel.html?d=github) · [VÚB (Slovenčina)](https://plainkitbin.com/vub-mt940-excel.html?d=github) · [Raiffeisenbank (Čeština)](https://plainkitbin.com/raiffeisenbank-mt940-excel.html?d=github) · [Komerční banka (Čeština)](https://plainkitbin.com/komercni-banka-mt940-excel.html?d=github) · [PPF banka (Čeština)](https://plainkitbin.com/ppf-banka-mt940-excel.html?d=github) · [OTP Bank (Magyar)](https://plainkitbin.com/otp-mt940-excel.html?d=github) · [SEB (Eesti)](https://plainkitbin.com/seb-baltic-camt053-excel.html?d=github) · [East West Bank (English)](https://plainkitbin.com/east-west-bank-bai2-excel.html?d=github) · [Danske Bank (English)](https://plainkitbin.com/danske-bank-camt053-excel.html?d=github) · [Nordea (English)](https://plainkitbin.com/nordea-camt053-excel.html?d=github)

From a table or statement to an import file: [CSV to OFX (English)](https://plainkitbin.com/csv-to-ofx.html?d=github) · [CSV to QBO (English)](https://plainkitbin.com/csv-to-qbo.html?d=github) · [CSV to QFX (English)](https://plainkitbin.com/csv-to-qfx.html?d=github) · [CSV to QIF (English)](https://plainkitbin.com/csv-to-qif.html?d=github) · [Excel to OFX (English)](https://plainkitbin.com/excel-to-ofx.html?d=github) · [Excel to QBO (English)](https://plainkitbin.com/excel-to-qbo.html?d=github) · [MT940 to OFX (English)](https://plainkitbin.com/mt940-to-ofx.html?d=github) · [camt.053 to OFX (English)](https://plainkitbin.com/camt053-to-ofx.html?d=github) · [Lexware Office CSV-Import (Deutsch)](https://plainkitbin.com/lexware-office-csv-import.html?d=github) · [KashFlow bank import CSV (English)](https://plainkitbin.com/kashflow-bank-import-csv.html?d=github) · [Chase CSV to QBO (English)](https://plainkitbin.com/chase-csv-to-qbo.html?d=github) · [Bank of America CSV to QBO (English)](https://plainkitbin.com/bank-of-america-csv-to-qbo.html?d=github) · [Wells Fargo CSV to QBO (English)](https://plainkitbin.com/wells-fargo-csv-to-qbo.html?d=github) · [US Bank CSV to QBO (English)](https://plainkitbin.com/us-bank-csv-to-qbo.html?d=github) · [Capital One CSV to QBO (English)](https://plainkitbin.com/capital-one-csv-to-qbo.html?d=github) · [Apple Card CSV to QBO (English)](https://plainkitbin.com/apple-card-csv-to-qbo.html?d=github)

[Paid edition of the converter](https://plainkitbin.gumroad.com/l/owvrei)

## Public-data Actors and developer tools

[Catalogue of public-data Actors](https://plainkitbin.com/actors.html?d=github)

Website: https://plainkitbin.com/?d=github
AI crawler index: https://plainkitbin.com/llms.txt

## PyPI CLI Tools

The umbrella package and six command-line tools install from PyPI:

```bash
pip install plainkitbin-statements
pip install plainkitbin
pip install plainkitbin-contextpack
pip install plainkitbin-sqlitemd
pip install plainkitbin-csv2md
pip install plainkitbin-reqextract
pip install plainkitbin-secret-scan-cli
```

Shortest examples after installation:

```bash
plainkitbin-statements march.sta -o march.csv
contextpack ./myproject -o context.md
sqlitemd export my.db -o schema.md
csv2md data.csv -o data.md
reqextract ./myproject -o requirements_draft.txt
secret-scan-cli .
```

## About

The site consists of generated static HTML documentation. It was built with AI
assistance and is released under human oversight.
