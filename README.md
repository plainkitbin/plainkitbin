# PlainKitBin

PlainKitBin publishes structured public-data tools and small developer tools.

- **Apify Actors** for public data and developer tasks: https://apify.com/plainkitbin
- **MCP Server** for AI agents: `com.plainkitbin/public-data-actors` v1.0.0
- **Python CLI tools** on PyPI: `plainkitbin`, `contextpack`, `sqlitemd`, `csv2md`, `reqextract`, `secret-scan-cli`

Website: https://plainkitbin.com
AI crawler index: https://plainkitbin.com/llms.txt

## MCP Server (AI Agents)

The `com.plainkitbin/public-data-actors` server exposes five public-data Actors
to any MCP client through Apify's hosted MCP endpoint.

- MCP Registry lookup: https://registry.modelcontextprotocol.io/v0.1/servers?search=plainkitbin
- Glama directory listing: https://glama.ai/mcp/connectors/com.plainkitbin/public-data-actors
- Streamable HTTP endpoint:

  ```text
  https://mcp.apify.com?tools=plainkitbin/austender-contracts,plainkitbin/sec-edgar-filings,plainkitbin/fda-recalls,plainkitbin/companies-house-basic-company-data,plainkitbin/ats-jobs-scraper
  ```

- Minimal MCP client configuration (replace the placeholder with your own Apify token):

  ```json
  {
    "mcpServers": {
      "plainkitbin": {
        "url": "https://mcp.apify.com?tools=plainkitbin/austender-contracts,plainkitbin/sec-edgar-filings,plainkitbin/fda-recalls,plainkitbin/companies-house-basic-company-data,plainkitbin/ats-jobs-scraper",
        "headers": {
          "Authorization": "Bearer <YOUR_APIFY_TOKEN>"
        }
      }
    }
  }
  ```

Running the Actors through Apify uses your Apify account and its usage limits.

## Public Apify Actors

Browse all public Actors at https://apify.com/plainkitbin. Details and
catalog pages are at https://plainkitbin.com/.

- **Government Contracts & Filings**: AusTender contracts, SEC EDGAR filings
- **Company Registers**: UK Companies House basic company data
- **Healthcare & Regulatory**: FDA recalls
- **Jobs & Web/SEO Tools**: ATS job listings scraper, web and SEO helpers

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
