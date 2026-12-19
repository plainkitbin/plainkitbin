# PlainKitBin

PlainKitBin publishes structured public-data tools and small developer tools.

- **64 live public Apify Actors**: https://apify.com/plainkitbin
- **5 Official MCP Registry servers** for AI agents, starting with `com.plainkitbin/public-data-actors`
- **Python CLI tools** on PyPI: `plainkitbin`, `contextpack`, `sqlitemd`, `csv2md`, `reqextract`, `secret-scan-cli`

Website: https://plainkitbin.com
AI crawler index: https://plainkitbin.com/llms.txt

## Featured Public-Data Actors

- **SEC Form D: Startup Funding & Private Placement Leads** (`sec-form-d-funding-leads`)
  - SEC Form D fundraising leads from EDGAR: startup funding and private placement filings with issuer name, city, offering amount, amount sold and filing links. Not affiliated with the SEC.
  - From SEC Form D offering lead: $0.0019 per event (form-d-offering)
  - Details: https://plainkitbin.com/actor-sec-form-d-funding-leads.html
  - Apify Store: https://apify.com/plainkitbin/sec-form-d-funding-leads
- **UK Government Tenders | Contracts Finder, Find a Tender** (`uk-contracts-finder-tenders`)
  - UK tenders and government contracts: public procurement notices from Contracts Finder and Find a Tender with buyer, value and deadline. Open Government Licence v3.0.
  - From UK tender notice record: $0.0019 per event (uk-tender-notice)
  - Details: https://plainkitbin.com/actor-uk-contracts-finder-tenders.html
  - Apify Store: https://apify.com/plainkitbin/uk-contracts-finder-tenders
- **FDA Food Recalls Scraper: openFDA Enforcement** (`openfda-food-recalls`)
  - Extract FDA food recall enforcement reports from openFDA as structured JSON dataset rows for recall compliance, brand monitoring, and public health.
  - From openFDA Food Recall Record: $0.0019 per event (openfda-food-recall)
  - Details: https://plainkitbin.com/actor-openfda-food-recalls.html
  - Apify Store: https://apify.com/plainkitbin/openfda-food-recalls
- **AusTender Contracts Scraper: Government Tenders** (`austender-contracts`)
  - Extract Australian Government procurement contract notices from AusTender Department of Finance OCDS API as clean structured JSON at $0.0018 per row.
  - From AusTender contract record: $0.0018 per event (austender-contract)
  - Details: https://plainkitbin.com/actor-austender-contracts.html
  - Apify Store: https://apify.com/plainkitbin/austender-contracts
- **OpenAlex Works & Scholarly Literature Scraper** (`openalex-works`)
  - Extract scholarly works, citations, authors, and open-access metadata from OpenAlex as structured JSON. Pay-per-event pricing at $0.0005 per work row.
  - From OpenAlex work record: $0.0005 per event (openalex-work)
  - Details: https://plainkitbin.com/actor-openalex-works.html
  - Apify Store: https://apify.com/plainkitbin/openalex-works
- **FDA Recalls Scraper: Food, Drug & Device Data** (`fda-recalls`)
  - Extract FDA recall enforcement reports for food, drugs, and medical devices from openFDA as structured JSON dataset rows for recall monitoring pipelines.
  - From FDA recall record: $0.0019 per event (fda-recall)
  - Details: https://plainkitbin.com/actor-fda-recalls.html
  - Apify Store: https://apify.com/plainkitbin/fda-recalls
- **PubMed Research Articles & Biomedical Metadata Scraper** (`pubmed-research-articles`)
  - Extract PubMed research article metadata from NIH NCBI E-utilities as structured JSON: PMID, title, journal, publication dates, DOI, PMC ID, ISSN and author count at $0.0018 per article.
  - From PubMed article record: $0.0018 per event (pubmed-article-record)
  - Details: https://plainkitbin.com/actor-pubmed-research-articles.html
  - Apify Store: https://apify.com/plainkitbin/pubmed-research-articles
- **arXiv Paper Scraper: Research Papers & Abstracts** (`arxiv-papers`)
  - Extract scientific preprints, paper abstracts, authors, and PDF links from arXiv as structured JSON dataset records for research and citation analysis.
  - From arXiv paper record: $0.0008 per event (arxiv-paper)
  - Details: https://plainkitbin.com/actor-arxiv-papers.html
  - Apify Store: https://apify.com/plainkitbin/arxiv-papers
- **UK Companies House Basic Company Data Scraper** (`companies-house-basic-company-data`)
  - Companies House data scraper: get UK company register rows (name, number, status, address, SIC codes, dates) as JSON from bulk downloads. $0.0014/row.
  - From Companies House company row: $0.0014 per event (company-row)
  - Details: https://plainkitbin.com/actor-companies-house-basic-company-data.html
  - Apify Store: https://apify.com/plainkitbin/companies-house-basic-company-data
- **Career.com Job Listings & Career Jobs Scraper** (`career-scraper`)
  - Career scraper for career.com job listings: job title, company, location, job type and salary estimate as JSON rows. Pay per event, $0.0015 per row.
  - From career job row: $0.0015 per event (career-job)
  - Details: https://plainkitbin.com/actor-career-scraper.html
  - Apify Store: https://apify.com/plainkitbin/career-scraper
- **Connecticut UCC Lien Skip Trace Data Scraper** (`pd-ucc-lien`)
  - Extract Connecticut business UCC lien filings from data.ct.gov by days_back, debtor_state, or secured_party as JSON rows at $0.0018/row.
  - From Connecticut UCC lien filing row: $0.0018 per event (ct-ucc-lien)
  - Details: https://plainkitbin.com/actor-pd-ucc-lien.html
  - Apify Store: https://apify.com/plainkitbin/pd-ucc-lien

## Official MCP Registry Servers

Each server runs through Apify's hosted MCP endpoint and uses your own Apify account and its usage limits.

- `com.plainkitbin/public-data-actors` v1.0.0, 5 tools
  - Public B2B data Actors via Apify MCP: AusTender, SEC EDGAR, FDA, Companies House, and ATS jobs.
  - Streamable HTTP endpoint: https://mcp.apify.com?tools=plainkitbin/austender-contracts,plainkitbin/sec-edgar-filings,plainkitbin/fda-recalls,plainkitbin/companies-house-basic-company-data,plainkitbin/ats-jobs-scraper
- `com.plainkitbin/company-and-contract-registers` v1.6.0, 21 tools
  - Company, school & contract registers via Apify MCP: US, EU, UK, France, Norway, Taiwan, Spain, LEI.
  - Streamable HTTP endpoint: https://mcp.apify.com?tools=plainkitbin/pd-gov-contracts,plainkitbin/pd-france-company,plainkitbin/norway-brreg-companies,plainkitbin/taiwan-gcis-companies,plainkitbin/pd-spain-borme,plainkitbin/pd-us-congress,plainkitbin/gleif-lei-company-registry,plainkitbin/fdic-bank-institutions,plainkitbin/sec-form-d-funding-leads,plainkitbin/uk-contracts-finder-tenders,plainkitbin/eu-ted-procurement-tenders,plainkitbin/pd-us-education,plainkitbin/pd-uae-business,plainkitbin/pd-ucc-lien,plainkitbin/pd-company-employee,plainkitbin/pd-colorado-entities,plainkitbin/pd-ny-corporations,plainkitbin/pd-us-ofac-sanctions,plainkitbin/sec-10k-sections,plainkitbin/pd-fmcsa-carriers,plainkitbin/pd-us-sled-bids
- `com.plainkitbin/dev-packages-and-earth-data` v1.3.0, 11 tools
  - PyPI, RubyGems, England planning, NOAA space weather, USGS, and MODIS fire data via Apify MCP.
  - Streamable HTTP endpoint: https://mcp.apify.com?tools=plainkitbin/pypi-packages,plainkitbin/rubygems-packages,plainkitbin/pd-england-planning-scraper,plainkitbin/noaa-space-weather-data,plainkitbin/usgs-water-instantaneous-values,plainkitbin/usgs-earthquake-hazards-feeds,plainkitbin/modis-active-fire-data,plainkitbin/pd-icon,plainkitbin/pd-gb-grid,plainkitbin/pd-github-marketplace,plainkitbin/pd-us-building-permits
- `com.plainkitbin/jobs-seo-and-web-tools` v1.2.0, 12 tools
  - Jobs, e-commerce, SEO audits, sitemaps, articles, PDFs, and email validation via Apify MCP.
  - Streamable HTTP endpoint: https://mcp.apify.com?tools=plainkitbin/greenhouse-jobs-scraper,plainkitbin/shopify-woocommerce-products,plainkitbin/seo-onpage-audit,plainkitbin/sitemap-extract,plainkitbin/article-extract,plainkitbin/markdown-convert,plainkitbin/pdf-extract,plainkitbin/csv-json-integrity,plainkitbin/email-syntax-mx-validator,plainkitbin/rss-feed-json,plainkitbin/career-scraper,plainkitbin/pd-uk-visa-sponsors
- `com.plainkitbin/pharma-and-research-data` v1.3.0, 14 tools
  - Recalls, drug data, NPI providers, bioactivity, and scholarly papers via Apify MCP.
  - Streamable HTTP endpoint: https://mcp.apify.com?tools=plainkitbin/openfda-food-recalls,plainkitbin/dailymed-spl-labels,plainkitbin/rxnorm-ndc-identifiers,plainkitbin/pd-eu-recall,plainkitbin/openalex-works,plainkitbin/arxiv-papers,plainkitbin/opencitations-citations,plainkitbin/plos-one-open-articles,plainkitbin/canada-health-drug-products,plainkitbin/chembl-bioactivity-compounds,plainkitbin/crossref-works,plainkitbin/nppes-npi-provider-registry,plainkitbin/pubmed-research-articles,plainkitbin/pd-ny-nursing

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

## All public Actors on the Apify Store

The 64 public Actors below are published on the Apify Store under the username plainkitbin.
Each line gives the Actor purpose and its Store page. Catalog pages are at https://plainkitbin.com/.

- **arXiv Paper Scraper: Research Papers & Abstracts**: Extract scientific preprints, paper abstracts, authors, and PDF links from arXiv as structured JSON dataset records for research and citation analysis. https://apify.com/plainkitbin/arxiv-papers
- **ATS Jobs Scraper: Greenhouse, Lever & Ashby Jobs**: Scrape public job postings from Greenhouse, Lever, Ashby, Workable and Recruitee by company token or 9,761-board keyword search as JSON dataset rows. https://apify.com/plainkitbin/ats-jobs-scraper
- **AusTender Contracts Scraper: Government Tenders**: Extract Australian Government procurement contract notices from AusTender Department of Finance OCDS API as clean structured JSON at $0.0018 per row. https://apify.com/plainkitbin/austender-contracts
- **Bulk Email Verifier & Validator: Syntax, MX, Role**: Bulk email verifier and validator: RFC syntax, DNS MX, role accounts, exact match on a built-in disposable list (not exhaustive). https://apify.com/plainkitbin/email-syntax-mx-validator
- **Canada Health Drug Products Database (DPD) Lookup**: Look up Health Canada Drug Product Database (DPD) records by DIN, brand name or status as JSON rows: ingredients, company and status, priced per row. https://apify.com/plainkitbin/canada-health-drug-products
- **Career.com Job Listings & Career Jobs Scraper**: Career scraper for career.com job listings: job title, company, location, job type and salary estimate as JSON rows. https://apify.com/plainkitbin/career-scraper
- **ChEMBL Bioactivity and Compounds Data Scraper**: Get ChEMBL bioactivity and compound data as JSON rows: IC50 and Ki values by target or molecule, SMILES and IDs, CC BY-SA 3.0 attribution. https://apify.com/plainkitbin/chembl-bioactivity-compounds
- **Colorado Business Entities: LLCs and Corporations**: Search Colorado business entities by name, city, ZIP, status, type and formation date. https://apify.com/plainkitbin/pd-colorado-entities
- **Company Enrichment: Employee Count & Website**: Look up company employee count and website by name or Wikidata item ID. https://apify.com/plainkitbin/pd-company-employee
- **Connecticut UCC Lien Skip Trace Data Scraper**: Extract Connecticut business UCC lien filings from data.ct.gov by days_back, debtor_state, or secured_party as JSON rows at $0.0018/row. https://apify.com/plainkitbin/pd-ucc-lien
- **Crossref Works Scraper: Scholarly Metadata & DOIs**: Get scholarly works from the Crossref REST API as JSON rows: DOI, title, journal, publisher, date, citation count. https://apify.com/plainkitbin/crossref-works
- **CSV to JSON Converter, Validator & Integrity Tool**: Convert CSV documents to structured JSON with integrity hashes and validation. https://apify.com/plainkitbin/csv-json-integrity
- **DailyMed SPL Drug Labels RESTful API Scraper**: Export United States drug label (SPL) rows by drug name from the DailyMed RESTful API as structured JSON dataset records for medical research pipelines. https://apify.com/plainkitbin/dailymed-spl-labels
- **Education Data Portal School Directory Scraper**: Get US school directory data from the Education Data Portal API as JSON rows: school ID, district, address, grades. https://apify.com/plainkitbin/pd-us-education
- **England Planning Scraper: Conservation & TPO Data**: England planning data scraper for 14 constraint datasets: conservation areas, listed buildings, TPO and flood zones by organisation or point. https://apify.com/plainkitbin/pd-england-planning-scraper
- **EU TED Public Procurement Tenders Scraper**: Extract EU Tenders Electronic Daily (TED) public procurement notices by country, CPV code, date and keyword via official TED Search API v3 as JSON rows. https://apify.com/plainkitbin/eu-ted-procurement-tenders
- **FDA Food Recalls Scraper: openFDA Enforcement**: Extract FDA food recall enforcement reports from openFDA as structured JSON dataset rows for recall compliance, brand monitoring, and public health. https://apify.com/plainkitbin/openfda-food-recalls
- **FDA Recalls Scraper: Food, Drug & Device Data**: Extract FDA recall enforcement reports for food, drugs, and medical devices from openFDA as structured JSON dataset rows for recall monitoring pipelines. https://apify.com/plainkitbin/fda-recalls
- **FDIC Bank Institutions & Financials API Scraper**: Get FDIC bank institutions data as JSON rows: certificate, charter, state, assets, deposits and ROA from the public BankFind API, priced per row. https://apify.com/plainkitbin/fdic-bank-institutions
- **France Company Data Scraper: SIRENE, INSEE & NAF**: French company data from SIRENE/INSEE, legal entities only. https://apify.com/plainkitbin/pd-france-company
- **GitHub Marketplace Actions Developer Tools Scraper**: Find developer tools on GitHub Marketplace: a GitHub Actions search scraper that returns action names, slugs, URLs and short descriptions as JSON rows. https://apify.com/plainkitbin/pd-github-marketplace
- **GLEIF LEI Company Registry Lookup and Search**: Look up GLEIF LEI company registry records by LEI code, name, country or status as JSON rows: legal name, status, jurisdiction, BIC codes. https://apify.com/plainkitbin/gleif-lei-company-registry
- **Greenhouse Jobs Scraper: Public Job Board Postings**: Scrape public Greenhouse job postings by company token or career URL with keyword, location, and remote filters as clean JSON dataset rows. https://apify.com/plainkitbin/greenhouse-jobs-scraper
- **HTML to Markdown Converter: Inline HTML & Text**: Convert inline HTML or Markdown text into clean, canonical Markdown with SHA-256 hashes for source and output. https://apify.com/plainkitbin/markdown-convert
- **MODIS Active Fire Data Scraper: NASA FIRMS CSV**: Get MODIS active fire data from the NASA FIRMS CSV as JSON rows: satellite fire hotspots for the USA and Hawaii with location, confidence and FRP. https://apify.com/plainkitbin/modis-active-fire-data
- **NESO Interconnector Register Scraper: GB Grid**: Scrape the NESO Interconnector Register: GB interconnector capacity data with project, connection site, MW, date and status as JSON rows for analysts. https://apify.com/plainkitbin/pd-gb-grid
- **New York Business Entities: NY DOS Register**: Search New York business entities by name, type, county, jurisdiction and filing date. https://apify.com/plainkitbin/pd-ny-corporations
- **NOAA Space Weather Prediction Center Scraper**: Extract planetary K-index geomagnetic activity observations and space weather data from NOAA SWPC as structured JSON dataset rows for research pipelines. https://apify.com/plainkitbin/noaa-space-weather-data
- **Norway Brreg Companies Open Data Register Scraper**: Get Norway Brreg open data as JSON rows: Norwegian company register facts from Enhetsregisteret by name, industry or municipality, priced per row. https://apify.com/plainkitbin/norway-brreg-companies
- **NPPES NPI Healthcare Organization Registry**: Query US CMS NPPES NPI Registry v2.1 public FOIA healthcare organization records (NPI-2) by name, taxonomy, state, city, or ZIP as clean JSON rows. https://apify.com/plainkitbin/nppes-npi-provider-registry
- **NY Nursing Home Weekly Bed Census Scraper**: Export New York nursing home bed availability and weekly bed census rows from health.data.ny.gov as JSON, filtered by county, facility name or bed type. https://apify.com/plainkitbin/pd-ny-nursing
- **OFAC Sanctions Screener: Entities and Vessels**: Screen company, vessel and aircraft names against OFAC SDN and Consolidated sanctions lists. https://apify.com/plainkitbin/pd-us-ofac-sanctions
- **On-Page SEO Audit & Technical SEO Onpage Audit**: Audit webpage technical SEO factors including titles, meta tags, canonicals, robots, headings, alt text, links, Open Graph, and JSON-LD structured data. https://apify.com/plainkitbin/seo-onpage-audit
- **Open Source Icon Metadata Scraper (icons.json)**: Scrape open source icon library metadata: name, label, unicode, styles and search terms for each icon as JSON rows. https://apify.com/plainkitbin/pd-icon
- **OpenAlex Works & Scholarly Literature Scraper**: Extract scholarly works, citations, authors, and open-access metadata from OpenAlex as structured JSON. https://apify.com/plainkitbin/openalex-works
- **OpenCitations REST API Citation Link Scraper**: Extract academic citation bibliographic metadata and citation links via OpenCitations REST API as structured JSON dataset rows for scientific literature. https://apify.com/plainkitbin/opencitations-citations
- **pd-eu-recall**: https://apify.com/plainkitbin/pd-eu-recall
- **PDF to Text & PDF Extractor: Markdown & Hashes**: Extract text and Markdown from public PDF URLs page by page with SHA-256 content hashes. https://apify.com/plainkitbin/pdf-extract
- **PLOS ONE Open Articles Scraper: Search API**: Extract open-access research articles and metadata from the PLOS Search API as structured JSON dataset rows for academic analysis and scientific research. https://apify.com/plainkitbin/plos-one-open-articles
- **PubMed Research Articles & Biomedical Metadata Scraper**: Extract PubMed research article metadata from NIH NCBI E-utilities as structured JSON: PMID, title, journal, publication dates, DOI, PMC ID, ISSN and author count at $0.0018 per article. https://apify.com/plainkitbin/pubmed-research-articles
- **PyPI Packages Scraper: Python Repository Data**: Scrape the PyPI python repository: version, summary, license and Python requirement for each package name, as JSON rows. https://apify.com/plainkitbin/pypi-packages
- **Readable Article Text & Web Article Extractor**: Article extractor for readable main text, Markdown, title, author, date, language, word count, and a content hash from a bounded list of article URLs. https://apify.com/plainkitbin/article-extract
- **RSS Feed to JSON Scraper: Date & Keyword Filter**: Convert public RSS 2.0, RDF, and Atom feeds to JSON dataset rows with titles, links, ISO dates, summaries, and published_after or keyword filters. https://apify.com/plainkitbin/rss-feed-json
- **RubyGems.org API Scraper: Ruby Gems Packages**: Search rubygems ruby packages and get Ruby gem names, versions, download counts, licenses and source links as JSON rows. https://apify.com/plainkitbin/rubygems-packages
- **RxNorm NDC Identifiers Scraper by Drug Name**: Turn a drug name into NDC rows with RxCUI, labeler and packaging from the public RxNorm REST API as JSON. https://apify.com/plainkitbin/rxnorm-ndc-identifiers
- **SEC 10-K, 10-Q & 8-K Section & XBRL Extractor**: Extract SEC 10-K, 10-Q and 8-K Item sections from EDGAR by ticker or CIK as JSON rows with section text, filing links and XBRL revenue and net income. https://apify.com/plainkitbin/sec-10k-sections
- **SEC EDGAR Filings Scraper: 10-K, 8-K, Form 4 & 13F**: Download recent SEC EDGAR filings including 10-K, 10-Q, 8-K, Form 4, and 13F as clean structured JSON dataset rows for financial and equity research. https://apify.com/plainkitbin/sec-edgar-filings
- **SEC Form D: Startup Funding & Private Placement Leads**: SEC Form D fundraising leads from EDGAR: startup funding and private placement filings with issuer name, city, offering amount, amount sold and filing links. https://apify.com/plainkitbin/sec-form-d-funding-leads
- **Shopify & WooCommerce Products & Prices Scraper**: Shopify and WooCommerce product scraper: prices, compare-at price, stock, variants and SKU as a JSON dataset, with vendor and type filters. https://apify.com/plainkitbin/shopify-woocommerce-products
- **Spain BORME Scraper: Registro Mercantil Data**: Extract Spain Registro Mercantil & BORME daily notices from public BOE REST API as structured JSON dataset rows with identifiers, dates, and PDF links. https://apify.com/plainkitbin/pd-spain-borme
- **Taiwan Company Data & GCIS Registry Scraper**: Extract company registration data from the Taiwan MOEA Department of Commerce open data platform as structured JSON rows with capital and status details. https://apify.com/plainkitbin/taiwan-gcis-companies
- **UAE Industrial Licence Finder: MoIAT Factory Data**: Not a mobile phone number finder: UAE industrial licence holders from the MoIAT open API as rows with company, address, emirate and products. https://apify.com/plainkitbin/pd-uae-business
- **UK Companies House Basic Company Data Scraper**: Companies House data scraper: get UK company register rows (name, number, status, address, SIC codes, dates) as JSON from bulk downloads. https://apify.com/plainkitbin/companies-house-basic-company-data
- **UK Find a Tender Company & Contracts Scraper**: Scrape UK Find a Tender public procurement notices via the OCDS API: buyer, title, stage, value, CPV code and tender end date as clean JSON rows. https://apify.com/plainkitbin/pd-uk-contracts
- **UK Government Tenders | Contracts Finder, Find a Tender**: UK tenders and government contracts: public procurement notices from Contracts Finder and Find a Tender with buyer, value and deadline. https://apify.com/plainkitbin/uk-contracts-finder-tenders
- **UK Visa Sponsor Register: Licensed Sponsors**: Search the UK visa sponsor register by organisation, town, county, route and rating. https://apify.com/plainkitbin/pd-uk-visa-sponsors
- **US Building Permits: Seattle, Austin and SF**: Commercial building permits from Seattle, Austin and San Francisco open data as JSON: type, status, dates, cost, ZIP and description. https://apify.com/plainkitbin/pd-us-building-permits
- **US Congress Bills Scraper: GovInfo Bill Status**: GovInfo scraper for US Congress bill status data: titles, latest actions, committees and policy areas from BILLSTATUS XML files as JSON dataset rows. https://apify.com/plainkitbin/pd-us-congress
- **US FMCSA Carriers: Crashes, Inspections, SMS**: https://apify.com/plainkitbin/pd-fmcsa-carriers
- **US Government Bids and RFPs: LA, SF, NYC, MD, DE**: Open city, county and state bids and RFPs from Los Angeles, San Francisco, New York City, Montgomery County MD and Delaware as JSON rows. https://apify.com/plainkitbin/pd-us-sled-bids
- **USAspending Federal Agency Spending | US Gov Contracts**: Extract US federal agency budget authority, obligations, and outlay data from the USAspending.gov API as structured JSON dataset records for analysis. https://apify.com/plainkitbin/pd-gov-contracts
- **USGS Earthquake Hazards Program Feeds Scraper**: https://apify.com/plainkitbin/usgs-earthquake-hazards-feeds
- **USGS NWIS Instantaneous Water Values Scraper**: Extract USGS NWIS instantaneous streamflow and gauge measurements as structured JSON dataset rows for hydrological and environmental monitoring pipelines. https://apify.com/plainkitbin/usgs-water-instantaneous-values
- **XML Sitemap URL & Sitemap Extractor to JSON**: Find and extract page URLs from XML sitemaps, sitemap indexes, gzip sitemaps, and robots.txt directives with lastmod and changefreq metadata into datasets. https://apify.com/plainkitbin/sitemap-extract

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
