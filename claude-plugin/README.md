# Warren Buffett Brain

**Source-linked Buffett and Berkshire research, with optional ValuEdge stock tools in Claude.**

Warren Buffett Brain is an independent open-source research assistant for documented Berkshire Hathaway investment decisions, business quality, competitive moats, owner-like cash flow, stewardship, and the difference between a good business and an attractively priced share.

The plugin bundles **55 independently written historical research notes**, **60 links to original source materials** and **eight original detailed case studies**. Historical links are not complete copies of copyrighted shareholder letters, books or meeting recordings. Facts, interpretation and uncertainty must remain distinct.

## What this plugin provides

- A reproducible Buffett-inspired research process and source-linked historical research on Berkshire's decisions and mistakes.
- Research on a company's economic moat, cash generation, management, valuation uncertainty, and strongest counterarguments.
- An **optional ValuEdge remote MCP connector** for public stock fundamentals, model-based fair values, comparisons and bounded screening. Its data may be dated, incomplete, or subject to coverage limitations.
- When the user deliberately connects their own authorized ValuEdge account and has an eligible subscription, tools to read their own portfolio, watchlist and alerts. The skill uses read-only research tools and does not place trades.

## Connect ValuEdge (optional)

Add or connect ValuEdge from the plugin’s Connectors tab if you want current stock research. Claude Code uses the declared connection when the plugin is enabled. Public stock research tools can work without a ValuEdge account. Private account tools require explicit authorization. No private token or credential is included in this repository.

Historical research works without a live MCP connection. When a ValuEdge tool is called, the server receives relevant ticker symbols, comparison inputs or screening terms; with your authorization and explicit request it may also return personal account research. See the project's [privacy](https://kkfir13.github.io/warren-buffett-brain/privacy/) and [terms](https://kkfir13.github.io/warren-buffett-brain/terms/).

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

[Source and support](https://github.com/kkfir13/warren-buffett-brain). MIT applies to original project content. Linked third-party sources retain their own rights.

## Source directory

Match these source IDs to the historical records in the packaged research index. An indexed link does not establish that a source was opened or verified.

- `letter-1977` — [Berkshire Hathaway shareholder letter — 1977 reporting year](https://www.berkshirehathaway.com/letters/1977.html), Berkshire Hathaway.
- `letter-1978` — [Berkshire Hathaway shareholder letter — 1978 reporting year](https://www.berkshirehathaway.com/letters/1978.html), Berkshire Hathaway.
- `letter-1979` — [Berkshire Hathaway shareholder letter — 1979 reporting year](https://www.berkshirehathaway.com/letters/1979.html), Berkshire Hathaway.
- `letter-1980` — [Berkshire Hathaway shareholder letter — 1980 reporting year](https://www.berkshirehathaway.com/letters/1980.html), Berkshire Hathaway.
- `letter-1981` — [Berkshire Hathaway shareholder letter — 1981 reporting year](https://www.berkshirehathaway.com/letters/1981.html), Berkshire Hathaway.
- `letter-1982` — [Berkshire Hathaway shareholder letter — 1982 reporting year](https://www.berkshirehathaway.com/letters/1982.html), Berkshire Hathaway.
- `letter-1983` — [Berkshire Hathaway shareholder letter — 1983 reporting year](https://www.berkshirehathaway.com/letters/1983.html), Berkshire Hathaway.
- `letter-1984` — [Berkshire Hathaway shareholder letter — 1984 reporting year](https://www.berkshirehathaway.com/letters/1984.html), Berkshire Hathaway.
- `letter-1985` — [Berkshire Hathaway shareholder letter — 1985 reporting year](https://www.berkshirehathaway.com/letters/1985.html), Berkshire Hathaway.
- `letter-1986` — [Berkshire Hathaway shareholder letter — 1986 reporting year](https://www.berkshirehathaway.com/letters/1986.html), Berkshire Hathaway.
- `letter-1987` — [Berkshire Hathaway shareholder letter — 1987 reporting year](https://www.berkshirehathaway.com/letters/1987.html), Berkshire Hathaway.
- `letter-1988` — [Berkshire Hathaway shareholder letter — 1988 reporting year](https://www.berkshirehathaway.com/letters/1988.html), Berkshire Hathaway.
- `letter-1989` — [Berkshire Hathaway shareholder letter — 1989 reporting year](https://www.berkshirehathaway.com/letters/1989.html), Berkshire Hathaway.
- `letter-1990` — [Berkshire Hathaway shareholder letter — 1990 reporting year](https://www.berkshirehathaway.com/letters/1990.html), Berkshire Hathaway.
- `letter-1991` — [Berkshire Hathaway shareholder letter — 1991 reporting year](https://www.berkshirehathaway.com/letters/1991.html), Berkshire Hathaway.
- `letter-1992` — [Berkshire Hathaway shareholder letter — 1992 reporting year](https://www.berkshirehathaway.com/letters/1992.html), Berkshire Hathaway.
- `letter-1993` — [Berkshire Hathaway shareholder letter — 1993 reporting year](https://www.berkshirehathaway.com/letters/1993.html), Berkshire Hathaway.
- `letter-1994` — [Berkshire Hathaway shareholder letter — 1994 reporting year](https://www.berkshirehathaway.com/letters/1994.html), Berkshire Hathaway.
- `letter-1995` — [Berkshire Hathaway shareholder letter — 1995 reporting year](https://www.berkshirehathaway.com/letters/1995.html), Berkshire Hathaway.
- `letter-1996` — [Berkshire Hathaway shareholder letter — 1996 reporting year](https://www.berkshirehathaway.com/letters/1996.html), Berkshire Hathaway.
- `letter-1997` — [Berkshire Hathaway shareholder letter — 1997 reporting year](https://www.berkshirehathaway.com/letters/1997.html), Berkshire Hathaway.
- `letter-1998` — [Berkshire Hathaway shareholder letter — 1998 reporting year](https://www.berkshirehathaway.com/letters/1998.html), Berkshire Hathaway.
- `letter-1999` — [Berkshire Hathaway shareholder letter — 1999 reporting year](https://www.berkshirehathaway.com/letters/1999.html), Berkshire Hathaway.
- `letter-2000` — [Berkshire Hathaway shareholder letter — 2000 reporting year](https://www.berkshirehathaway.com/letters/2000.html), Berkshire Hathaway.
- `letter-2001` — [Berkshire Hathaway shareholder letter — 2001 reporting year](https://www.berkshirehathaway.com/letters/2001.html), Berkshire Hathaway.
- `letter-2002` — [Berkshire Hathaway shareholder letter — 2002 reporting year](https://www.berkshirehathaway.com/letters/2002pdf.pdf), Berkshire Hathaway.
- `letter-2003` — [Berkshire Hathaway shareholder letter — 2003 reporting year](https://www.berkshirehathaway.com/letters/2003ltr.pdf), Berkshire Hathaway.
- `letter-2004` — [Berkshire Hathaway shareholder letter — 2004 reporting year](https://www.berkshirehathaway.com/letters/2004ltr.pdf), Berkshire Hathaway.
- `letter-2005` — [Berkshire Hathaway shareholder letter — 2005 reporting year](https://www.berkshirehathaway.com/letters/2005ltr.pdf), Berkshire Hathaway.
- `letter-2006` — [Berkshire Hathaway shareholder letter — 2006 reporting year](https://www.berkshirehathaway.com/letters/2006ltr.pdf), Berkshire Hathaway.
- `letter-2007` — [Berkshire Hathaway shareholder letter — 2007 reporting year](https://www.berkshirehathaway.com/letters/2007ltr.pdf), Berkshire Hathaway.
- `letter-2008` — [Berkshire Hathaway shareholder letter — 2008 reporting year](https://www.berkshirehathaway.com/letters/2008ltr.pdf), Berkshire Hathaway.
- `letter-2009` — [Berkshire Hathaway shareholder letter — 2009 reporting year](https://www.berkshirehathaway.com/letters/2009ltr.pdf), Berkshire Hathaway.
- `letter-2010` — [Berkshire Hathaway shareholder letter — 2010 reporting year](https://www.berkshirehathaway.com/letters/2010ltr.pdf), Berkshire Hathaway.
- `letter-2011` — [Berkshire Hathaway shareholder letter — 2011 reporting year](https://www.berkshirehathaway.com/letters/2011ltr.pdf), Berkshire Hathaway.
- `letter-2012` — [Berkshire Hathaway shareholder letter — 2012 reporting year](https://www.berkshirehathaway.com/letters/2012ltr.pdf), Berkshire Hathaway.
- `letter-2013` — [Berkshire Hathaway shareholder letter — 2013 reporting year](https://www.berkshirehathaway.com/letters/2013ltr.pdf), Berkshire Hathaway.
- `letter-2014` — [Berkshire Hathaway shareholder letter — 2014 reporting year](https://www.berkshirehathaway.com/letters/2014ltr.pdf), Berkshire Hathaway.
- `letter-2015` — [Berkshire Hathaway shareholder letter — 2015 reporting year](https://www.berkshirehathaway.com/letters/2015ltr.pdf), Berkshire Hathaway.
- `letter-2016` — [Berkshire Hathaway shareholder letter — 2016 reporting year](https://www.berkshirehathaway.com/letters/2016ltr.pdf), Berkshire Hathaway.
- `letter-2017` — [Berkshire Hathaway shareholder letter — 2017 reporting year](https://www.berkshirehathaway.com/letters/2017ltr.pdf), Berkshire Hathaway.
- `letter-2018` — [Berkshire Hathaway shareholder letter — 2018 reporting year](https://www.berkshirehathaway.com/letters/2018ltr.pdf), Berkshire Hathaway.
- `letter-2019` — [Berkshire Hathaway shareholder letter — 2019 reporting year](https://www.berkshirehathaway.com/letters/2019ltr.pdf), Berkshire Hathaway.
- `letter-2020` — [Berkshire Hathaway shareholder letter — 2020 reporting year](https://www.berkshirehathaway.com/letters/2020ltr.pdf), Berkshire Hathaway.
- `letter-2021` — [Berkshire Hathaway shareholder letter — 2021 reporting year](https://www.berkshirehathaway.com/letters/2021ltr.pdf), Berkshire Hathaway.
- `letter-2022` — [Berkshire Hathaway shareholder letter — 2022 reporting year](https://www.berkshirehathaway.com/letters/2022ltr.pdf), Berkshire Hathaway.
- `letter-2023` — [Berkshire Hathaway shareholder letter — 2023 reporting year](https://www.berkshirehathaway.com/letters/2023ltr.pdf), Berkshire Hathaway.
- `letter-2024` — [Berkshire Hathaway shareholder letter — 2024 reporting year](https://www.berkshirehathaway.com/letters/2024ltr.pdf), Berkshire Hathaway.
- `owners-manual` — [Berkshire Hathaway: An Owner’s Manual](https://www.berkshirehathaway.com/1996ar/manual.html), Berkshire Hathaway.
- `berkshire-gen-re-1998` — [Berkshire Hathaway and General Re merger announcement](https://www.berkshirehathaway.com/news/jun1998.html), Berkshire Hathaway.
- `sec-goldman-2008` — [Goldman Sachs Form 8-K: Berkshire preferred stock and warrants](https://www.sec.gov/Archives/edgar/data/886982/000095012308011720/y71480e8vk.htm), U.S. SEC.
- `sec-goldman-release-2008` — [Goldman Sachs: September 23, 2008 transaction announcement](https://www.sec.gov/Archives/edgar/data/886982/000095012308011720/y71480exv3w1.htm), U.S. SEC.
- `sec-bnsf-2009` — [Berkshire Hathaway / BNSF November 2009 acquisition announcement](https://www.sec.gov/Archives/edgar/data/934612/000095015709000806/ex99-1.htm), U.S. SEC.
- `cnbc-archive` — [Warren Buffett Archive — original annual-meeting footage and interviews](https://buffett.cnbc.com/warren-buffett-archive/), CNBC.
- `cnbc-meetings` — [Berkshire Hathaway Annual Meetings (1994 onward)](https://buffett.cnbc.com/annual-meetings/), CNBC.
- `cnbc-1994` — [1994 Berkshire Hathaway Annual Meeting](https://buffett.cnbc.com/1994-berkshire-hathaway-annual-meeting/), CNBC.
- `graham-intelligent` — [The Intelligent Investor — Benjamin Graham (original edition 1949)](https://jasonzweig.com/books/the-intelligent-investor/), Jason Zweig / HarperBusiness.
- `munger-almanack` — [Poor Charlie’s Almanack — Charlie Munger, edited by Peter D. Kaufman](https://press.stripe.com/), Stripe Press.
- `schroeder-snowball` — [The Snowball — Alice Schroeder](https://www.penguinrandomhouse.com/books/162310/the-snowball-by-alice-schroeder/), Penguin Random House.
- `cunningham-essays` — [The Essays of Warren Buffett — edited by Lawrence A. Cunningham](https://scholarship.law.gwu.edu/faculty_publications/507/), George Washington University.

### Publisher catalogs and additional references

- [Berkshire Hathaway shareholder letters index](https://www.berkshirehathaway.com/letters/letters.html)
- [Berkshire Hathaway Owner’s Manual](https://www.berkshirehathaway.com/1996ar/manual.html)
- [CNBC Warren Buffett Archive](https://buffett.cnbc.com/)
