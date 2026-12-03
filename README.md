# StockPortfolio.pro Research Skills, for Claude

Ask Claude about a US company's reported numbers and get the filing they came from.

This plugin connects Claude to the [StockPortfolio.pro](https://www.stockportfolio.pro)
MCP server and adds a skill that teaches it how to use the data honestly: every
figure keeps its fiscal period and the SEC filing it was read from, and a figure the
company has not filed comes back as missing rather than as a plausible estimate.

## Install

Add the marketplace once, then install the plugin:

```
claude plugin marketplace add avisre/stockportfolio-claude-plugin
claude plugin install stockportfolio@stockportfolio
```

Or both in one step from inside a session:

```
/plugin install stockportfolio --marketplace avisre/stockportfolio-claude-plugin
```

To try it without installing anything, load it straight from a checkout:

```
claude --plugin-dir /path/to/stockportfolio-claude-plugin
```

On first use Claude opens a sign-in window to connect the server — there is no API
key to paste, here or anywhere else. **A new StockPortfolio.pro account gets a 7-day
free trial, no card needed, that includes this connector and 5 AI questions; after the
trial the data needs a paid plan.** A caller who is not signed in is asked to sign in,
and an account without a trial or paid plan is told so and gets no data. Plans and
prices are on [the setup page](https://www.stockportfolio.pro/docs/api-mcp).

This plugin and the StockPortfolio.pro connector in Claude's directory use the same
server and the same account. The plugin adds the research skill and the `/filed-brief`
command.

## What you can ask

- *"What were NVDA's revenue and free cash flow in its latest filed year?"*
- *"How has AAPL's share count moved over the filings you can see?"*
- *"Compare MSFT and GOOGL on filed margins — keep the periods separate."*
- *"What has TSLA filed in the last few months?"*
- *"What did management say about margins in the latest 10-Q?"*

## The tools

The ones the skill uses most:

| Tool | What it returns |
| --- | --- |
| `search_companies` | A company name or ticker resolved to one US-listed company, with its SEC CIK. |
| `get_company_fundamentals` | Filed figures by fiscal period — revenue, gross profit, operating income, net income, diluted EPS, free cash flow, cash, debt and shares outstanding |
| `search_filings` | The 10-K / 10-Q / 8-K / 20-F / proxy timeline, by form and date, with EDGAR links |
| `get_filing` | The text of one filing — a named section such as Risk Factors or MD&A, or a search within it |
| `ask_filings` | A filing-grounded written answer, with the pulls behind it, so the figures can be checked. Metered — it costs far more than a lookup. |
| `sp_health` | Server version and tool count — the connection check. Uses no allowance. |

The server also has recent filings, filing comparisons, research dossiers and your
saved portfolio. Claude reads the full list when it connects. The screener and red-flag
scans are on [the website](https://www.stockportfolio.pro) only.

The skill is the part that matters day to day: it holds Claude to the period, the
citation, and the missing value. Without it a model will happily smooth a `null` into
a number.

## Coverage — read this before relying on it

**US-listed companies that report in USD to the SEC.** No international listings, no
analyst estimates, no forward data. A figure the company did not file is returned as
`null` and is never estimated or annualised.

That limit is stated up front because a tool that quietly returns nothing for a
company it does not cover is worse than one that says so.

Fund data — ETF and mutual-fund costs, holdings and allocation — is deliberately not
part of this connector: it is third-party fund data, not SEC company data. It is
available on the [REST API](https://www.stockportfolio.pro/docs/api-mcp) instead.

## Data handling

The skills and commands in this plugin send nothing anywhere on their own. Their
only destination is the connector declared in `.mcp.json` — this service — and no
file, contact or conversation history is read from your machine. Connecting an
account opens a sign-in window on our own site; nothing here asks for or shows your
name, email address or address.

What happens after a call reaches the connector:

- **The text of your questions and of the answers is not kept.** A question is
  recorded only as a topic category and a length. `ask_filings` runs with an empty
  conversation history and no portfolio context.
- **Tools that write text use a third-party language-model provider.** `ask_filings`
  and `ask_portfolio` send your question, and `ask_portfolio` also sends the holdings it
  is asked about. `draft_research_copy` sends the text you give it. Company summaries,
  research dossiers and filing change reports send company and filing data. The other
  tools are served from our own database and the SEC's. Our
  [privacy policy](https://www.stockportfolio.pro/privacy) discloses this processing.
- **A usage record of each call is kept for 90 days.** It holds the tool used, its
  research inputs (tickers, metric names, filing types and sections, and company
  search terms), the outcome, response size and latency, and a pseudonymous caller
  identifier. The [privacy policy](https://www.stockportfolio.pro/privacy) is the full
  statement.

## Links

- Setup and pricing for every client: <https://www.stockportfolio.pro/docs/api-mcp>
- Support: support@stockportfolio.pro

## License

MIT — see [LICENSE](LICENSE).
