# ROSTU MCP server

Public [Model Context Protocol](https://modelcontextprotocol.io) server of **[ROSTU](https://rostu.com.tr)**, an Istanbul-based business services company for foreign founders and companies in Türkiye.

Ask an AI assistant about company formation, corporate bank accounts, cross-border payments and document requirements in Türkiye. Answers come from the ROSTU guide library (English, Turkish, Russian, Arabic) and link to official sources.

## Connect

| | |
|---|---|
| Server URL | `https://rostu.com.tr/mcp` |
| Transport | Streamable HTTP |
| Authentication | none |
| Server card | https://rostu.com.tr/.well-known/mcp/server-card.json |

Claude: Settings → Connectors → Add custom connector → paste the server URL.

ChatGPT: Settings → Connectors → Create → MCP server URL, authentication none.

## Tools

| Tool | What it does |
|---|---|
| `ask_rostu` | Answers a question about paperwork in Türkiye from ROSTU's own assistant, with links |
| `find_guide` | Finds guide articles by topic |
| `search` / `fetch` | Searches the guide library and returns an article |
| `get_contacts` | Returns ROSTU contact details |
| `send_request` | Sends a contact request to ROSTU, only with the user's explicit consent |

## Guides

[Company registration in Türkiye, step by step](https://rostu.com.tr/en/guide/company-registration-step-by-step-mersis/) · [Corporate bank account with a foreign shareholder](https://rostu.com.tr/en/guide/corporate-bank-account-foreign-shareholder/) · [SWIFT fees and correspondent banks](https://rostu.com.tr/en/guide/swift-fees-correspondent-banks-turkey/) · [All guides](https://rostu.com.tr/en/guide/)

## About ROSTU

ROSTU prepares and coordinates paperwork for four things: launching a company, opening and keeping a corporate bank account, documenting international payments, and import and export operations.

ROSTU is a private company. It is not a notary, a law firm or a bank, and it does not file residence permit applications.

Website: https://rostu.com.tr · E-mail: info@rostu.com.tr
