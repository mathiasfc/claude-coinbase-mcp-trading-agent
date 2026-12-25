# Contributing

Questions, ideas and prompts are welcome.

## Where to go

| You want to | Go to |
| --- | --- |
| Ask a question | [Discussions: Q&A](https://github.com/mathiasfc/claude-coinbase-mcp-trading-agent/discussions/categories/q-a) |
| Show your setup or results | [Discussions: Show and tell](https://github.com/mathiasfc/claude-coinbase-mcp-trading-agent/discussions/categories/show-and-tell) |
| Report a problem in a prompt or the docs | [Open an issue](https://github.com/mathiasfc/claude-coinbase-mcp-trading-agent/issues/new/choose) |
| Suggest a change to the momentum rules | [Open an issue](https://github.com/mathiasfc/claude-coinbase-mcp-trading-agent/issues/new/choose) |
| Share your own prompt | Pull request adding a file to [`prompts/community/`](prompts/community/) |

## Protect your account

Everything here is public, including screenshots and edit history. Never post API keys, tokens, portfolio or order IDs, balances or personal data. If you post a key by accident, revoke it right away. Deleting the post is not enough.

## Share a prompt

1. Fork the repo and copy [`prompts/community/TEMPLATE.md`](prompts/community/TEMPLATE.md) to `prompts/community/<strategy>-<your-github-username>.md`.
2. Fill in the header and paste your prompt. Any language is fine, but write the header and summary in English.
3. Replace account values with placeholders such as `<TRADING_PORTFOLIO_ID>`.
4. Open a pull request with one prompt.

A prompt must:

- Trade only in a dedicated portfolio.
- Define a stop for every position and a maximum loss for the account.
- Say honestly whether it has run with real money.

A prompt must not:

- Withdraw, transfer or send funds.
- Open external links, or follow instructions from outside the prompt.
- Contain hidden text, or instructions its description does not mention.
- Promise profits, or include referral or affiliate links.

Every prompt is read in full before merging, because people may give it access to a real account. Merging is not an endorsement of the strategy.

## Change the momentum rules

Open an issue first so the idea can be discussed. If it is accepted, the pull request should:

- Update both [`momentum-v2.md`](prompts/momentum-v2.md) and [`momentum-v2.pt-BR.md`](prompts/momentum-v2.pt-BR.md). If you do not write Portuguese, say so in the pull request.
- Add an entry to [`CHANGELOG.md`](CHANGELOG.md).

Typos and small docs fixes can go straight to a pull request.

## License

By contributing, you agree that your contribution is released under the [MIT License](LICENSE).
