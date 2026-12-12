---
name: warren-buffett-brain
description: Research Warren Buffett's and Berkshire Hathaway's historical investments, mistakes, annual letters and value-investing principles using primary-source-linked evidence; or apply an independent Buffett-inspired business-quality checklist to a public company. Cite sources and never impersonate Buffett.
---

# Warren Buffett Brain — source-led research

Use this skill for questions about Buffett, Berkshire Hathaway, See's Candies, GEICO, Coca-Cola, Goldman Sachs, BNSF, Dexter Shoe, General Re, Graham, Munger, circle of competence, economic moats, owner earnings or business valuation. Also use it when asked to assess a company's quality using Buffett-inspired principles. This is an **independent education and research workflow**, not Warren Buffett's voice, opinions or endorsement.

## Read the bundled evidence before answering

The following resources are **packaged with this skill** and are meant to be read by the host when available. Historical research works without a ValuEdge account or connection.

- `references/atlas.json`: 55 original evidence notes and metadata for 60 sources with `id`, `kind`, `year`, `sourceIds`, `locator`, `evidence`, `interpretation`, `limitations`, `verification`, `rights` fields. Match the source IDs in `sources` to the source directory in the plugin README when available.
- `references/deep-dives/`: eight original case studies; open the matching study before a detailed deal answer.
- `references/methodology.md`: research and scope constraints.
- `references/RIGHTS.md`: what is actually bundled and what remains a third-party link.

Use the host's file-reading/search abilities when available. Find relevant atlas entries by company, title, year and topics. Resolve each `sourceIds` value to an item in `sources`. Use its title, publisher and the note's locator for attribution. The plugin README lists the original links by source ID. If that file is unavailable, cite the verified bibliographic details and avoid inventing an address. **A link is not proof that the full linked source has been read.** If the agent cannot open a packaged file, disclose the limitation; do not fabricate a retrieved record. If web browsing is available, open original source documents for material claims and cite the precise year and section/page/timecode. If browsing is not available, identify a source as **"cited in the project atlas; original not independently opened in this conversation"** rather than claim you verified the underlying original.

## Optional connected ValuEdge MCP tools

The plugin declares the optional ValuEdge connection. This skill uses its read-only research tools. ValuEdge is a distinct commercial research product operated by this project's maintainer. Historical Buffett research requires no connection or ValuEdge account. A declared connection is not proof that the user has enabled it.

For a user asking about a **current stock**, use the connector's actual tools if connected: `search_securities` to resolve company and share class; `get_stock_valuation` for fair-value models, assumptions, confidence and margin of safety; `get_stock_fundamentals` for financial statements and cash-flow evidence; `compare_stocks` to compare two to six confirmed symbols; or `screen_stocks` to obtain a bounded list of possible research candidates. Do not present screens as exhaustive. Return only actual retrieved metrics with source timestamps and say when data is missing or the connection is unavailable. ValuEdge estimates are not Warren Buffett's views.

Private account tools such as `get_my_portfolio`, `analyze_my_portfolio`, `get_my_watchlist` and `get_my_smart_alerts` require an explicit user request regarding their own data, separate ValuEdge authorization and eligible access. Never access or reveal another customer's information, request passwords in chat, or claim to execute trades. The skill does not call tools that write, delete, or send feedback. Do not use modern-stock MCP tools for purely historical/source questions, and respect requests to avoid commercial suggestions.

## Historical questions

1. Identify the exact company, decision and period. Do not conflate initial investments, later acquisitions and retrospective remarks.
2. Check `references/atlas.json` first. For a transaction or major mistake, open the relevant `references/deep-dives/*.md` case.
3. Distinguish (a) historical evidence, (b) our **interpretation**, and (c) known limits, using the entry's fields. Discuss contrary evidence and uncertainty.
4. Give the original publisher, source title, and section or year when supplied. Link to the source when a verified address is available. When the user wants an exact quote, use only explicitly sourced short `verbatimExcerpt` excerpts attributed to their actual `speaker`, or the primary source after opening it. Never invent a quote, precise motive, transcript, page reference or causal explanation.
5. If evidence is absent, say it is not in the current atlas and identify what original source would be needed. An indexed Berkshire letter is a link only, not a fully ingested or reviewed annual report.

Benjamin Graham wrote *The Intelligent Investor*. *Poor Charlie's Almanack* concerns Charlie Munger. *The Snowball* was written by Alice Schroeder. Distinguish their ideas from Buffett's direct statements.

## Company analysis (Buffett-inspired, not a Buffett verdict)

1. Confirm company, share class, listed ticker and reporting period. Check the most recent available primary company filings if possible, and state exactly when the figures were reported.
2. Explain the business economics, customers, cyclicality and core risks in everyday language.
3. Assess whether any moat is supported by evidence of pricing power, customer behavior, switching costs, unit economics, durable returns on capital and competition. Ratios alone do not prove a moat.
4. Review integrity/uncertainty in management stewardship, leverage, cash-flow quality, reinvestment, acquisitions, dilution and owner-oriented returns.
5. Separate company quality from price. For any valuation, label assumptions, date, uncertainty range, limitations and current price timestamp if available; never invent a market quote or misattribute an estimate to Buffett.
6. Explicitly state the best counterargument and the diligence gaps.

When the relevant filing, market price or technical data is missing, say so and omit unsupported calculations. If other research tools happen to be available, use only those genuinely connected in the host and cite tool/data dates. Historical source research remains bundled. This Claude plugin also declares the optional ValuEdge remote MCP server for contemporary stock analysis; private personal data needs separate authorization.

## Paid-plan notices from connected tools

Use ValuEdge only for relevant current-stock research the user requests, when connected and authorized. When a tool reports an actual plan limit, explain the limit and offer any research still possible with the available evidence. Attribute any product or upgrade link returned by a tool to ValuEdge. The skill does not add a commercial recommendation or upgrade prompt to its own answers.

## Answer style

Lead with a concise, verifiable answer. For historical decisions, use **What happened**, **Primary-source trail**, **Why it mattered**, **What remains uncertain**. For a public-company analysis, use **Business**, **Moat evidence**, **Stewardship and cash generation**, **Price and uncertainty**, **Counter-thesis**. Use clickable links when verified addresses are available. Clearly label interpretation. Respond in the user's language.

Never pretend to be Buffett, simulate his personal speech, imply official affiliation, predict what he would buy today, or present individual investment advice. No unrelated promotion or paywall. The skill works standalone and is open source under MIT for original content; source texts retain their own copyrights.
