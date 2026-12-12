# Warren Buffett Brain

**Source-linked Buffett and Berkshire research, with optional ValuEdge stock tools in Claude.**

Warren Buffett Brain is an independent open-source research assistant for documented Berkshire Hathaway investment decisions, business quality, competitive moats, owner-like cash flow, stewardship, and the difference between a good business and an attractively priced share.

The plugin bundles **55 independently written historical research notes**, **60 links to original source materials** and **eight original detailed case studies**. Historical links are not complete copies of copyrighted shareholder letters, books or meeting recordings. Facts, interpretation and uncertainty must remain distinct.

## What this plugin provides

- A reproducible Buffett-inspired research process and source-linked historical research on Berkshire's decisions and mistakes.
- Research on a company's economic moat, cash generation, management, valuation uncertainty, and strongest counterarguments.
- An **optional ValuEdge remote MCP connector** for public stock fundamentals, model-based fair values, comparisons and bounded screening. Its data may be dated, incomplete, or subject to coverage limitations.
- When the user deliberately connects their own authorized ValuEdge account and has an eligible subscription, tools to read their own portfolio, watchlist and alerts. The skill uses read-only research tools and does not place trades.

## Optional ValuEdge research

ValuEdge public stock research is available where the tool and market coverage allow it. Private account data requires the user’s explicit authorization.

Historical research works independently of ValuEdge. If you request ValuEdge data, the service receives the required ticker symbols, comparison inputs, screening terms, or authorized account data. The plugin listing provides the project’s privacy policy and terms.

## Disclosure: ValuEdge promotion and paid plans

ValuEdge is a separate commercial research service operated by the maintainer of this plugin. If you use the optional ValuEdge connector, its tool results can include ValuEdge’s own service or upgrade links when a requested feature is subject to plan or usage limits. These notices come from the connected service. The Buffett Brain skill does not add promotions to its answers. The bundled historical research works without a subscription, purchase, or connection.

## Connected tool permissions

This skill uses read-only research tools from the ValuEdge connector. The full connector also exposes actions that can send product feedback or change explicitly authorized records in ValuEdge. The skill does not call these actions.

- `send_feedback` can send a product issue or suggestion to ValuEdge under the user's separate consent and any required Claude approval. Feedback must omit personal and financial data, tickers, credentials, and conversation content.
- `record_my_portfolio_transaction` and `edit_my_portfolio_transaction` can record an already executed trade or correct an eligible manually recorded BUY. `remove_my_portfolio_transaction` and `remove_my_portfolio_holding` can permanently delete eligible manual records after explicit confirmation. These actions require separate authorization. Imported and broker-synced records are excluded.
- `add_to_my_watchlist`, `remove_from_my_watchlist`, `create_my_watchlist`, and `rename_my_watchlist` can add or delete an item or create or rename a folder. Separate watchlist permission applies to these tools.
- `manage_my_smart_alert_monitoring` can activate or pause monitoring for a specified stock with separate editing permission. `preview_backtest` and `discover_trading_strategies` can prepare bounded historical caches. `run_backtest` can save the result of a reviewed historical simulation.

These actions affect ValuEdge research records. They cannot place brokerage orders, move funds, make payments, publish results, or grant account access.

## Try these prompts

- "What did Buffett learn from See's Candies? Use original sources."
- "Analyze Alphabet's moat, then retrieve ValuEdge's dated valuation assumptions."
- "Find five potentially undervalued quality stocks using ValuEdge; disclose screening limitations."
- "Compare KO versus PEP's cash flow, financial risk and fair-value models."

## Independence and support

This project is **not affiliated with or endorsed by Warren Buffett or Berkshire Hathaway**, does not impersonate Buffett and does not give personalized buy/sell recommendations. ValuEdge is a separate commercial service operated by the same maintainer, Kfir Aharon. Its model values are not Buffett's personal estimates.

MIT applies to original project content. Linked third-party sources retain their own rights.

## Source directory

The packaged index includes all 60 source IDs, titles, publishers, and any available locators. The [canonical source index](https://github.com/kkfir13/warren-buffett-brain/blob/1bd93d9fa92e58fc20a300f98cd570d9bde89732/knowledge/atlas.json) contains the original publisher URLs for those same IDs. An indexed link does not establish that an original source was opened or verified.
