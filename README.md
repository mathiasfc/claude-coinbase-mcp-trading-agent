<p align="center">
  <a href="https://claude.ai"><img src="https://cdn.simpleicons.org/claude" alt="Claude logo" height="72" align="middle"></a>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.coinbase.com"><img src="https://cdn.simpleicons.org/coinbase" alt="Coinbase logo" height="120" align="middle"></a>
</p>

# Claude Coinbase MCP Trading Agent

An AI crypto trading agent with no bot code: a versioned prompt that lets [Claude](https://claude.ai) trade spot crypto on Coinbase through the **Coinbase for Agents** MCP connector, on an hourly schedule.

Every run starts from zero. Claude rebuilds its state from the Coinbase account itself (balances, open orders, fills), protects open positions, looks for new entries, and ends with a two-line report.

> **Resumo em português:** prompt versionado para o Claude operar cripto spot na Coinbase via MCP, de hora em hora, com estratégia de momentum, trailing stop e kill switch. Copie [`prompts/momentum-v2.pt-BR.md`](prompts/momentum-v2.pt-BR.md), troque os marcadores `<...>` pelos seus valores e crie uma tarefa agendada no Claude.

## Strategy: momentum v2

| Area | Rule |
| --- | --- |
| Market | Spot only, USDC pairs, 24h volume of at least US$ 300k, no stablecoins |
| Market filter | No new entries if BTC fell more than 4% in the last 4h |
| Entry | Up 10% to 60% in 24h, volume at least 2x average, breakout of the 4h or 24h high |
| Size | Up to 45% of equity for A+ setups, about 25% for the rest, 3 positions at most |
| Exit | Two halves: one targets +25% to +30%, the other is a runner that exits on its stop |
| Initial stop | 8% to 12% below entry, attached to the buy order |
| Trailing stop | Moves up at +15%, +25% and +40%, never down |
| Time stop | Sells after 24h if the result is between -3% and +3% |
| Re-entry | 48h cooldown after a sale, unless the coin breaks its 24h high on strong volume |
| Kill switch | Level 1 blocks new entries. Level 2 sells everything and disables the task |

The full rules are in the prompt, available in two languages:

- **English:** [`prompts/momentum-v2.md`](prompts/momentum-v2.md)
- **Brazilian Portuguese:** [`prompts/momentum-v2.pt-BR.md`](prompts/momentum-v2.pt-BR.md)

The Portuguese version is the original and the one running live. The English version is a translation with the same trading rules and has not been run live yet.

## Setup

1. **Create a dedicated Coinbase portfolio** and fund it only with what the agent may trade. The prompt forbids touching your default portfolio.
2. **Connect Coinbase to Claude** using the Coinbase for Agents connector (`https://agents.coinbase.com/mcp`), and authorize only the dedicated portfolio.
3. **Get your portfolio IDs** by asking Claude to list your Coinbase portfolios.
4. **Copy the prompt** and replace the placeholders below.
5. **Create a scheduled task in Claude** with that prompt, the Coinbase connector enabled and an hourly schedule, for example `47 * * * *`.
6. **Watch the first runs** and check the orders in Coinbase.

### Placeholders

| Placeholder | Value |
| --- | --- |
| `<TRADING_PORTFOLIO_ID>` | ID of the dedicated portfolio |
| `<TRADING_PORTFOLIO_NAME>` | Name of the dedicated portfolio |
| `<DEFAULT_PORTFOLIO_ID>` | ID of your default portfolio, which the agent must never touch |
| `<INITIAL_EQUITY>` | Starting equity in USDC |
| `<START_DATE>` | Start date and time |
| `<KILL_SWITCH_1>` | Equity that blocks new entries, for example 85% of the start |
| `<KILL_SWITCH_2>` | Equity that sells everything and stops, for example 75% of the start |
| `<LANGUAGE>` | English prompt only. Language of the reports |
| `<TIMEZONE>` | English prompt only. Your time zone, for example `New York (UTC-5)` |
| `<SUMMARY_HOUR_UTC>` | English prompt only. UTC hour when it is 23:00 for you, for example `04` for UTC-5 |
| `<DAY_START_UTC>` | English prompt only. UTC time when it is midnight for you, for example `05:00` for UTC-5 |

UTC times do not follow daylight saving, so update the last two when your clock changes. The Portuguese prompt has Brazilian Portuguese and the Brasília time zone (UTC-3) built in.

## Good to know

- Trailing stops are updated only when the task runs. Between runs, the bracket orders already on Coinbase protect the position.
- The kill switch is also checked once per run, so losses can go past its levels between runs.
- A prompt is not a hard limit. Portfolio permissions on Coinbase are what actually restrict the agent.
- Never commit real portfolio IDs, order IDs or API keys to a fork.

## Contributing

- **Questions:** ask in [Discussions](https://github.com/mathiasfc/claude-coinbase-mcp-trading-agent/discussions).
- **Problems and rule ideas:** [open an issue](https://github.com/mathiasfc/claude-coinbase-mcp-trading-agent/issues/new/choose).
- **Your own prompt:** open a pull request adding it to [`prompts/community/`](prompts/community/).

Read [`CONTRIBUTING.md`](CONTRIBUTING.md) first. Never post keys, IDs or balances.

## Disclaimer

For educational purposes, not financial advice. The agent places real orders with real money, and you can lose all of it. Not affiliated with or endorsed by Coinbase or Anthropic. Their names and logos are trademarks of their respective owners.

## License

[MIT](LICENSE)
