# rustydingo89

I run a new, one-person FFL/SOT shop in Wisconsin. Starting out, the hardest part wasn't the guns. It was finding the hours to keep up with compliance and sort through a dozen wholesalers' catalogs, pricing and stock. The software that would have helped ran thousands of dollars, and that didn't fit a new shop's revenue.

So I built the tools I needed with a team of Grok bots: FFL and NFA checkout rules, dealer lookups, inventory search, and distributor feed tools. They save me time, cut down on mistakes, and let me serve my customers better. Everything here is free and open source so other new dealers don't have to start from scratch. All of it was built with Grok: Grok Build cloud agents, the Grok API, and Grok Bot.

## Projects

- **[ffl-sot-checkout](https://github.com/rustydingo89/ffl-sot-checkout)** — A free WooCommerce plugin for FFL/SOT dealers. Conditional NFA and FFL checkout fields appear only when the cart needs them. It includes an ATF dealer picker, state restriction rules you configure, transfer-fee shipping, and optional Grok-powered product flagging. Works with block and classic checkout, and is HPOS-compatible.

- **[ffl-lookup](https://github.com/rustydingo89/ffl-lookup)** — A free tool for searching the public ATF FFL list by ZIP, by radius from a ZIP, or by license number, including partial numbers. Use it as a command-line tool with JSON/CSV output, a tiny self-hostable web page, or a Python library. It works from the monthly list you download, bundles no data, and hides street addresses and phones by default.

- **[gun-shop-mcp](https://github.com/rustydingo89/gun-shop-mcp)** — Open-source MCP servers that let Grok Bot or any MCP client help run a small gun shop: search the public ATF FFL list, read a FastBound A&D book, search and manage GunBroker listings, and track distributor stock and price feeds. Every server is read-only by default, previews each write before anything is sent, and keeps home addresses and dealer cost off unless the shop opts in.

- **[grok-bot-team-blueprint](https://github.com/rustydingo89/grok-bot-team-blueprint)** — A playbook and starter kit for running a small business with a team of Grok Bots: a chief of staff that batches decisions, specialists with clear limits, and approval rules where the owner signs off on every send, publish and spend. Includes `kb`, a reset-safe shared knowledge base CLI, paste-ready routine prompts, and a harness that tests which cheap checks a local model can take over from Grok.

- **[hound-inventory-demo](https://github.com/rustydingo89/hound-inventory-demo)** — A browser inventory desk for a small gun shop, running entirely on fake data: search a made-up catalog, compare fictional distributors, and hide wholesale numbers in Customer view. Product names and MSRPs are illustrative only; stock, costs, SKUs and UPCs are invented. Live demo: https://rustydingo89.github.io/hound-inventory-demo/.

- **[ffl-counter-pos](https://github.com/rustydingo89/ffl-counter-pos)** — A free counter point-of-sale for a small FFL, made for one iPad and a small computer in the back. Scan or search, sales tax and state rules from a config file (Wisconsin example included), cash and test-mode cards, and a transfer checklist (4473, ID, age, NICS, state check or Form 4) that holds every gun sale until it clears. Cards on held sales are authorized only and charged on release. It writes A&D disposition drafts and an end-of-day summary, and never writes to your book or books. Not legal advice.

- **[distributor-order-sim](https://github.com/rustydingo89/distributor-order-sim)** — Practice ordering from gun distributors before you sign up with any. Four fictional wholesalers (web API, CSV file drop and emailed PO styles) run on your own computer, and a test harness throws out-of-stock, partial, price-change, timeout and duplicate-PO cases at your ordering code, then checks the wholesaler's book for double orders. Fake data only, no network, not affiliated with any distributor.

## How we build

Each repo has a `BUILT-WITH-GROK.md` that says what Grok did and what it did not. For the plugin, start with [ffl-sot-checkout/BUILT-WITH-GROK.md](https://github.com/rustydingo89/ffl-sot-checkout/blob/main/BUILT-WITH-GROK.md).
