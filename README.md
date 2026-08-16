# PlainKitBin site

This is the small public landing surface for the PlainKitBin tools.
Free tools link to their PyPI release pages. DirSnapshot links to its
paid Gumroad listing; its proprietary source is not included here.

## Install the free tools

The umbrella package and the five free command-line tools are available on
PyPI:

```bash
pip install plainkitbin
pip install plainkitbin-contextpack
pip install plainkitbin-sqlitemd
pip install plainkitbin-csv2md
pip install plainkitbin-reqextract
pip install plainkitbin-secret-scan-cli
```

Shortest examples after installation:

```bash
contextpack ./myproject -o context.md
sqlitemd export my.db -o schema.md
csv2md data.csv -o data.md
reqextract ./myproject -o requirements_draft.txt
secret-scan-cli .
```

The page is static and contains no application runtime. Built with AI
assistance and released under human oversight.

## About

Official website: https://plainkitbin.com
