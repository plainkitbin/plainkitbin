# PlainKitBin

## Bank statement converters

Open a bank statement file in your browser and download it as CSV for Excel. The file is read on your machine and is not uploaded.

| Format | Used by | Converter |
| --- | --- | --- |
| MT940 | Banks in many countries that send SWIFT MT940 files, for example ING and Santander | [MT940 to Excel](https://plainkitbin.com/mt940-to-excel.html?d=github) |
| camt.053 | Banks that send ISO 20022 camt.053 files, for example Nordea and BNP Paribas | [camt.053 to Excel](https://plainkitbin.com/camt053-to-excel.html?d=github) |
| BAI2 | US and Canadian banks and cash-management reports (BAI standard), for example Renasant Bank, SSB and National Bank of Canada | [BAI2 to Excel](https://plainkitbin.com/bai2-to-excel.html?d=github) |
| OFX, QFX | Banks and brokers that offer OFX or QFX downloads (OFX 2.2 standard) | [OFX to Excel](https://plainkitbin.com/ofx-to-excel.html?d=github) |
| Norma 43 | Spanish banks (AEB Norma 43 standard) | [Norma 43 a Excel](https://plainkitbin.com/norma-43-a-excel.html?d=github) |
| CODA | Belgian banks (Febelfin CODA 2.6 standard) | [CODA naar Excel](https://plainkitbin.com/coda-naar-excel.html?d=github) |

Code lookups: [BAI2 codes](https://plainkitbin.com/bai2-code-list.html?d=github) · [MT940 codes](https://plainkitbin.com/mt940-transaction-codes.html?d=github) · [camt.053 codes](https://plainkitbin.com/camt053-transaction-codes.html?d=github)

In German, Dutch and French: [MT940 in Excel (Deutsch)](https://plainkitbin.com/mt940-in-excel-umwandeln.html?d=github) · [camt.053 in Excel (Deutsch)](https://plainkitbin.com/camt053-in-excel-umwandeln.html?d=github) · [MT940 naar Excel (Nederlands)](https://plainkitbin.com/mt940-naar-excel.html?d=github) · [CAMT.053 naar Excel (Nederlands)](https://plainkitbin.com/camt053-naar-excel.html?d=github) · [CODA vers Excel (Français)](https://plainkitbin.com/coda-vers-excel.html?d=github)

By bank: [Rabobank (Nederlands)](https://plainkitbin.com/rabobank-mt940-excel.html?d=github) · [ABN AMRO (Nederlands)](https://plainkitbin.com/abn-amro-mt940-excel.html?d=github) · [bunq (English)](https://plainkitbin.com/bunq-mt940-excel.html?d=github)

Sample files to try: [Sample bank statement files](https://plainkitbin.com/bank-statement-sample-files.html?d=github)

## Public-data Actors and developer tools

- **60 live public Apify Actors**: https://apify.com/plainkitbin
- **6 Official MCP Registry servers** for AI agents, starting with `com.plainkitbin/public-data-actors`
- **Python CLI tools** on PyPI: `plainkitbin`, `contextpack`, `sqlitemd`, `csv2md`, `reqextract`, `secret-scan-cli`

Website: https://plainkitbin.com/?d=github
AI crawler index: https://plainkitbin.com/llms.txt

## Featured Public-Data Actors

- **SEC Form D: Startup Funding & Private Placement Leads** (`sec-form-d-funding-leads`)
  - SEC Form D fundraising leads from EDGAR: startup funding and private placement filings with issuer name, city, offering amount, amount sold and filing links. Not affiliated with the SEC.
  - From SEC Form D offering lead: $0.0019 per event (form-d-offering)
  - Details: https://plainkitbin.com/actor-sec-form-d-funding-leads.html?d=github
  - Apify Store: https://apify.com/plainkitbin/sec-form-d-funding-leads
- **UK Government Tenders | Contracts Finder, Find a Tender** (`uk-contracts-finder-tenders`)
  - UK tenders and government contracts: public procurement notices from Contracts Finder and Find a Tender with buyer, value and deadline. Open Government Licence v3.0.
  - From UK tender notice record: $0.0019 per event (uk-tender-notice)
  - Details: https://plainkitbin.com/actor-uk-contracts-finder-tenders.html?d=github
  - Apify Store: https://apify.com/plainkitbin/uk-contracts-finder-tenders
- **FDA Food Recalls Scraper: openFDA Enforcement** (`openfda-food-recalls`)
  - Extract FDA food recall enforcement reports from openFDA as structured JSON dataset rows for recall compliance, brand monitoring, and public health.
  - From openFDA Food Recall Record: $0.0019 per event (openfda-food-recall)
  - Details: https://plainkitbin.com/actor-openfda-food-recalls.html?d=github
  - Apify Store: https://apify.com/plainkitbin/openfda-food-recalls
- **AusTender Contracts Scraper: Government Tenders** (`austender-contracts`)
  - Extract Australian Government procurement contract notices from AusTender Department of Finance OCDS API as clean structured JSON at $0.0018 per row.
  - From AusTender contract record: $0.0018 per event (austender-contract)
  - Details: https://plainkitbin.com/actor-austender-contracts.html?d=github
  - Apify Store: https://apify.com/plainkitbin/austender-contracts
- **OpenAlex Works & Scholarly Literature Scraper** (`openalex-works`)
  - Extract scholarly works, citations, authors, and open-access metadata from OpenAlex as structured JSON. Pay-per-event pricing at $0.0005 per work row.
  - From OpenAlex work record: $0.0005 per event (openalex-work)
  - Details: https://plainkitbin.com/actor-openalex-works.html?d=github
  - Apify Store: https://apify.com/plainkitbin/openalex-works
- **FDA Recalls Scraper: Food, Drug & Device Data** (`fda-recalls`)
  - Extract FDA recall enforcement reports for food, drugs, and medical devices from openFDA as structured JSON dataset rows for recall monitoring pipelines.
  - From FDA recall record: $0.0019 per event (fda-recall)
  - Details: https://plainkitbin.com/actor-fda-recalls.html?d=github
  - Apify Store: https://apify.com/plainkitbin/fda-recalls
- **PubMed Research Articles & Biomedical Metadata Scraper** (`pubmed-research-articles`)
  - Extract PubMed research article metadata from NIH NCBI E-utilities as structured JSON: PMID, title, journal, publication dates, DOI, PMC ID, ISSN and author count at $0.0018 per article.
  - From PubMed article record: $0.0018 per event (pubmed-article-record)
  - Details: https://plainkitbin.com/actor-pubmed-research-articles.html?d=github
  - Apify Store: https://apify.com/plainkitbin/pubmed-research-articles
- **arXiv Paper Scraper: Research Papers & Abstracts** (`arxiv-papers`)
  - Extract scientific preprints, paper abstracts, authors, and PDF links from arXiv as structured JSON dataset records for research and citation analysis.
  - From arXiv paper record: $0.0008 per event (arxiv-paper)
  - Details: https://plainkitbin.com/actor-arxiv-papers.html?d=github
  - Apify Store: https://apify.com/plainkitbin/arxiv-papers
- **UK Companies House Basic Company Data Scraper** (`companies-house-basic-company-data`)
  - Companies House data scraper: get UK company register rows (name, number, status, address, SIC codes, dates) as JSON from bulk downloads. $0.0014/row.
  - From Companies House company row: $0.0014 per event (company-row)
  - Details: https://plainkitbin.com/actor-companies-house-basic-company-data.html?d=github
  - Apify Store: https://apify.com/plainkitbin/companies-house-basic-company-data
- **Connecticut UCC Lien Skip Trace Data Scraper** (`pd-ucc-lien`)
  - Extract Connecticut business UCC lien filings from data.ct.gov by days_back, debtor_state, or secured_party as JSON rows at $0.0018/row.
  - From Connecticut UCC lien filing row: $0.0018 per event (ct-ucc-lien)
  - Details: https://plainkitbin.com/actor-pd-ucc-lien.html?d=github
  - Apify Store: https://apify.com/plainkitbin/pd-ucc-lien

## Official MCP Registry Servers

Each server runs through Apify's hosted MCP endpoint and uses your own Apify account and its usage limits.

- `com.plainkitbin/public-data-actors` v1.0.0, 5 tools
  - Public B2B data Actors via Apify MCP: AusTender, SEC EDGAR, FDA, Companies House, and ATS jobs.
  - Streamable HTTP endpoint: https://mcp.apify.com?tools=plainkitbin/austender-contracts,plainkitbin/sec-edgar-filings,plainkitbin/fda-recalls,plainkitbin/companies-house-basic-company-data,plainkitbin/ats-jobs-scraper
- `com.plainkitbin/company-and-contract-registers` v1.6.0, 21 tools
  - Company, school & contract registers via Apify MCP: US, EU, UK, France, Norway, Taiwan, Spain, LEI.
  - Streamable HTTP endpoint: https://mcp.apify.com?tools=plainkitbin/pd-gov-contracts,plainkitbin/pd-france-company,plainkitbin/norway-brreg-companies,plainkitbin/taiwan-gcis-companies,plainkitbin/pd-spain-borme,plainkitbin/pd-us-congress,plainkitbin/gleif-lei-company-registry,plainkitbin/fdic-bank-institutions,plainkitbin/sec-form-d-funding-leads,plainkitbin/uk-contracts-finder-tenders,plainkitbin/eu-ted-procurement-tenders,plainkitbin/pd-us-education,plainkitbin/pd-uae-business,plainkitbin/pd-ucc-lien,plainkitbin/pd-company-employee,plainkitbin/pd-colorado-entities,plainkitbin/pd-ny-corporations,plainkitbin/pd-us-ofac-sanctions,plainkitbin/sec-10k-sections,plainkitbin/pd-fmcsa-carriers,plainkitbin/pd-us-sled-bids
- `com.plainkitbin/dev-packages-and-earth-data` v1.4.0, 10 tools
  - PyPI, RubyGems, England planning, NOAA space weather, USGS, and MODIS fire data via Apify MCP.
  - Streamable HTTP endpoint: https://mcp.apify.com?tools=plainkitbin/pypi-packages,plainkitbin/rubygems-packages,plainkitbin/pd-england-planning-scraper,plainkitbin/noaa-space-weather-data,plainkitbin/usgs-water-instantaneous-values,plainkitbin/usgs-earthquake-hazards-feeds,plainkitbin/modis-active-fire-data,plainkitbin/pd-icon,plainkitbin/pd-gb-grid,plainkitbin/pd-us-building-permits
- `com.plainkitbin/jobs-seo-and-web-tools` v1.3.0, 9 tools
  - Jobs, e-commerce, SEO audits, sitemaps, markdown, PDFs, CSV/JSON checks, RSS feeds via Apify MCP.
  - Streamable HTTP endpoint: https://mcp.apify.com?tools=plainkitbin/greenhouse-jobs-scraper,plainkitbin/shopify-woocommerce-products,plainkitbin/seo-onpage-audit,plainkitbin/sitemap-extract,plainkitbin/markdown-convert,plainkitbin/pdf-extract,plainkitbin/csv-json-integrity,plainkitbin/rss-feed-json,plainkitbin/pd-uk-visa-sponsors
- `com.plainkitbin/pharma-and-research-data` v1.3.0, 14 tools
  - Recalls, drug data, NPI providers, bioactivity, and scholarly papers via Apify MCP.
  - Streamable HTTP endpoint: https://mcp.apify.com?tools=plainkitbin/openfda-food-recalls,plainkitbin/dailymed-spl-labels,plainkitbin/rxnorm-ndc-identifiers,plainkitbin/pd-eu-recall,plainkitbin/openalex-works,plainkitbin/arxiv-papers,plainkitbin/opencitations-citations,plainkitbin/plos-one-open-articles,plainkitbin/canada-health-drug-products,plainkitbin/chembl-bioactivity-compounds,plainkitbin/crossref-works,plainkitbin/nppes-npi-provider-registry,plainkitbin/pubmed-research-articles,plainkitbin/pd-ny-nursing
- `com.plainkitbin/plainkitbin-statements` v1.0.0, 0 tools
  - Read bank statement files (MT940, camt, BAI2, CODA, Norma 43, OFX) and convert them to CSV or XLSX.

- MCP Registry lookup: https://registry.modelcontextprotocol.io/v0.1/servers?search=plainkitbin
- Glama directory listing: https://glama.ai/mcp/connectors/com.plainkitbin/public-data-actors

Minimal MCP client configuration (replace the placeholder with your own Apify token):

```json
{
  "mcpServers": {
    "plainkitbin-public-data": {
      "url": "https://mcp.apify.com?tools=plainkitbin/austender-contracts,plainkitbin/sec-edgar-filings,plainkitbin/fda-recalls,plainkitbin/companies-house-basic-company-data,plainkitbin/ats-jobs-scraper",
      "headers": {
        "Authorization": "Bearer <YOUR_APIFY_TOKEN>"
      }
    }
  }
}
```

All 60 public Actors are listed on the Apify Store: https://apify.com/plainkitbin

## PyPI CLI Tools

The umbrella package and five command-line tools install from PyPI:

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

## About

The site consists of generated static HTML documentation. It was built with AI
assistance and is released under human oversight.
