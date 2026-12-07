# treg vs monid: which is cheaper, can you bring your own API keys, and which one works inside your own accounts? (pricing tables and the billing traps most comparisons skip)

Both treg and Monid sell the same shape of product: one prepaid balance, thousands of paid APIs behind it, a price shown before each call, $1 of credit to start, no subscription and no seats. Choosing between them comes down to three questions. Does the agent need to work inside accounts you already own? Do you want to spend your own provider keys? Does the agent need an identity of its own, meaning an inbox, a phone number and a way to pay per run in stablecoins?

On price, treg writes 0% markup on every tool into its terms. Monid applies a 0 markup label to most endpoints, and endpoints without the label may include a platform fee. That difference matters, but it's rarely the one that decides your monthly bill.

> **Quick pick:** pick treg if your agent has to read or write inside your own Google, Meta, TikTok, LinkedIn, Slack or YouTube accounts, or if your team already pays for provider keys you want used first and never metered. A verified account starts with $1.00 of credit, no card. 👉 [Start with the $1 credit and see treg's per-call pricing](https://go.treg.to/frvps)
>
> Monid fits the other direction: an agent that needs its own email inbox or phone number, per-run USDC payments, and no OAuth grant into your accounts at all.

## Neither one sells plans, so compare these instead

As of late 2026 there is no Starter, Pro or Business tier on either side. You top up a balance and each tool carries its own price. The useful comparison is billing rules and capabilities, not plan names. Every figure below was read on the vendors' own pages or in third-party checks from November 2026, with the date noted wherever the pages disagree with each other.

**Billing and payments**

|  | treg | Monid |
| --- | --- | --- |
| Billing model | Prepaid team balance, metered per call at the provider's rate. No subscription, no seats. | Prepaid wallet, per call or per result. No subscription, no seats. |
| Free credit | $1.00 once per new verified account, no card | $1 once per new account, no card (homepage figure) |
| Markup | 0% on every tool, written into the terms. No top-up fee. | 0 markup label on most endpoints. Unlabeled endpoints may carry a platform fee. |
| Minimum top-up | Not stated on the pricing page | $5 by card, a figure that comes from its skill file rather than its pricing page |
| Bring your own provider keys | Yes, on every account. Your key wins and those calls are never metered. | Not published for the hosted service. The open-source engine runs locally with your own vendor key. |
| On-chain payment | Public pages conflict, see below | Yes: x402 in USDC on Base or Monad, $0.01 minimum per run, timeouts not billed |
| Where to start | [Open a treg account with the $1 credit](https://go.treg.to/frvps) | — |

**Capabilities**

|  | treg | Monid |
| --- | --- | --- |
| Catalog size, vendor's own numbers (Nov 2026) | 4,200+ endpoints across 136 providers (third-party check, 19 Nov) and 4,300+ tools across 140+ providers (own page, 6 Nov) | Pages range from 2,900+ tools across 90+ providers (6 Nov) to 4,300+ endpoints across 110+ providers (17 Nov), with 3,000+/100+ and 3,400+/105+ in between |
| Your own accounts | OAuth into Google Analytics, Search Console, Google Ads, Business Profile, Tag Manager, Meta Ads, TikTok Ads, Microsoft Advertising, Pinterest Ads, Snapchat Ads, YouTube, LinkedIn, Slack, X, TikTok, Instagram, Facebook Pages. Connected calls aren't metered, X excepted. | None. It never signs in to your Google, Meta, Slack or other accounts, so there's nothing of yours to grant or revoke. |
| What the agent can write | Ad changes, Slack messages, social posts, plus any API or CLI your team registers | Agent email and agent phone: one call provisions an inbox or number the agent sends from |
| MCP, API, CLI | Remote MCP server (OAuth or token header), HTTP API, CLI, agent skill. No SDK. | Remote MCP server (OAuth), REST API with OpenAPI, CLI, agent skill |
| Licence | Apache 2.0 plus additional terms (~8,500 GitHub stars). Self-host for your own team; hosting it for others needs written permission. | MIT for connectors and engine (~6,200 stars). The hosted platform isn't published. |
| Team controls | Owner, admin, member and viewer roles, per-member tool access and daily call caps, a team daily ceiling, a per-call ceiling | Workspace daily budget, per-run cap, stoppable runs, dispute process. Roles aren't published. |

Catalog numbers on both sides moved by hundreds of endpoints inside two weeks in November 2026, and "tools" and "endpoints" aren't the same unit. Check the live catalog for the specific tool you need rather than the headline count.

## What a call actually costs

Single-call prices are small enough that the gaps between the two catalogs rarely matter on their own. treg's pricing page quotes $0.0018 per keyword for search volume, $0.00018 per row for backlinks and $0.01 per call for funding data. Monid's homepage quotes $0.011 for a competitor comparison call, $0.01 for an Exa search and $0.10 per match for People Data Labs company enrichment. Those are different tools doing different jobs, so the numbers don't compare to each other.

Same-job comparisons do exist. Monid's own comparison page, with rates read on 17 November 2026, puts a Google Flights lookup at $0.010 charged on Monid against treg's listed $0.015 per successful call on `serpapi.x.google-flights`, and an Amazon product lookup at $0.00015 against treg's listed rate from $0.00135. That's 50% more and about 9x more on treg's side. The numbers come from Monid's page, and treg's side wasn't re-run independently, so use them as a reason to price your own endpoints on both catalogs rather than as a verdict.

## Per-call versus per-success is the setting that moves your bill

treg publishes receipts from a lead-generation run that show the trap clearly. Hunter, Kitt and LeadMagic settled every miss at $0.00 because they bill per success. Findymail billed all 27 calls at list rate, including 7 that returned nothing. Same catalog, same run, and a 27-call bill for 20 usable records.

Keyword data behaves the same way. A five-keyword SE Ranking lookup through treg cost $0.00895 because SE Ranking bills keywords it has no data for. If your agent fires broad queries and drops the empties, a per-call tool turns your filtering into a cost.

A few more rules from treg's operating notes that don't appear on a price list:

- a 4xx or 5xx error relayed from the provider costs nothing, though a per-call tool can bill a 4xx caused by your own bad input
- a routed tool bills the provider that answered, plus any provider tried before it that bills misses
- an answer served from treg's archive after your team's first call on the same question bills at a tenth of the price, and a team can opt out
- a retry sent with the same Idempotency-Key returns the stored answer and charges nothing

👉 [Check whether the treg tools you plan to use bill per call or per success](https://go.treg.to/frvps)

Monid handles the same risk at a different point in the flow. Prices appear in its discover, inspect and run responses. A run's estimated cost is held against your balance and then settled to the actual amount. A run that would break the workspace budget comes back `BLOCKED` instead of being charged, and runs can be stopped midway. A `maxCost` field refuses a call whose estimate is higher, although per-result endpoints bill actual usage and can finish above the cap.

## Where the two markup promises differ

The 0% is written into treg's terms: every metered tool bills at the provider's own rate, with no top-up fee on the balance. Monid's label covers most endpoints, and where the label is missing a platform fee may be folded into the price. None of that makes Monid expensive across the board. It means you can't assume every endpoint matches the provider's rate, and on a steady high-volume scraping job the provider's direct price can beat a marked-up endpoint.

The way to settle it is to take the three to five endpoints you'll actually call in a week and get both prices for those, comparing billing units as well as numbers. A per-call tool that's 30% cheaper per call can lose to a per-success tool at list price once a third of your queries come back empty.

## Can the agent work inside the accounts you already own?

Yes on treg, through OAuth, and the list is long: Google Analytics, Search Console, Google Ads, Business Profile, Tag Manager, Meta Ads, TikTok Ads, Microsoft Advertising, Pinterest Ads, Snapchat Ads, YouTube, LinkedIn, Slack, X, TikTok, Instagram and Facebook Pages. Connected calls aren't metered, which means an agent can adjust ad campaigns, post to a Page or send a Slack message without spending balance. The one published exception is X. Calls that go through treg's own X app are billed by X per use.

Monid takes the opposite stance by design. It never signs in to your Google, Meta or Slack accounts, so there's no authorization to grant and none to revoke. What it gives the agent instead is its own address: one call provisions an email inbox or a phone number the agent sends from and calls from. If your workflow is "the agent should have a mailbox", that's a feature treg doesn't offer. If your workflow is "the agent should pause my worst-performing ad set", only one of these can do it.

### And can you bring your own provider keys?

treg supports your own provider keys on every account. Your team's key wins over the shared one and those calls are never metered, though the receipt still shows the shared-key rate so you can see what the call would have cost. Anyone already paying Semrush, Ahrefs, Apify or a data vendor directly can route through the catalog and keep their existing contract rates.

Monid's hosted service holds the keys and brokers calls on the agent's behalf. A bring-your-own-key option isn't listed in its documentation. Its open-source engine does run locally with your own vendor key, which is a different setup from pointing your agent at the hosted catalog.

👉 [See how treg handles your own keys and connected accounts](https://go.treg.to/frvps)

## What the licences allow

treg's code is Apache 2.0 with additional terms that take precedence, around 8,500 GitHub stars. You can self-host it for your own team. Offering it to others as a hosted, managed or embedded service needs written permission from the licensor, which makes the "100% open source" line on the homepage a simplification worth reading past. Monid publishes its connector definitions and local engine under MIT, around 6,200 stars, while the hosted platform code isn't public. Neither hosted service can be run end to end by a customer, so plan on hosting the catalog yourself only if internal use is the goal.

## Two clauses worth reading before you build on either one

treg's terms treat the agent as you: "an agent acting under your token is you, as far as these Terms are concerned." Using the hosted API inside a product you sell is allowed when you bring your own billing layer and pass-through attribution, which the terms describe as calling their API rather than reselling it. Availability is "free, and offered as-is" with no uptime commitment and no support commitment. Liability is capped at the greater of 12 months' fees or US$100, and while the service is free that means US$100. Reasonable for a side project, worth a conversation before a revenue pipeline depends on it.

Monid's terms, in the text verified in early November 2026, grant access "solely for your personal, non-commercial use or internal business purpose", state that the services may not be used with commercial endeavors that Monid hasn't approved, and have users represent they won't access the services "through automated or non-human means, whether through a bot, script or otherwise". Prohibited activities in that text include using a buying agent or purchasing agent on the services.

That language sits awkwardly with a product built for AI agents, and the honest reading is that the terms as they stood in early November 2026 are narrower than the marketing. Read the current version before you build a business on it. Terms get revised, and the clause you're held to is the one live when you sign up, not the one quoted in a comparison article.

## How each side handles a provider that breaks mid-run

Monid puts health on the tool card: healthy, stable, degraded or outage, plus a typical run time. Discovery ranks candidates by fit and measured reliability rather than price alone, and a public rankings page shows what agents actually ran over the last 7 and 30 days. Runs can be stopped and bad results disputed. For an agent hitting twenty sources in a single task, that visibility is what keeps one flaky provider from burning the whole run.

treg approaches the same problem through routing. `catalog_search` finds tools by job, `catalog_get` returns parameters, exact price and alternative providers, and `call` runs the thing. Routed tools such as `treg.google.keywords.volume` pick a provider and fall back when one fails. A search for "keyword search volume" returned 25 matches, five of them Google keyword volume providers, each with a price and a success score. treg's own numbers put the routed option at 84% over roughly 17,800 samples, against 99 to 100% for the direct Serpstat and SE Ranking routes. That's an argument for naming your provider when the job repeats every day.

On independent evidence, Monid cites The Prompting Company's Data API Bench (16 to 18 November 2026), where six AI coding agents ran identical jobs against both catalogs. Pricing pages matched 91.7% of the time on Monid against 85.7% on treg, and 15 of 18 social listening runs passed against 12 of 18. The benchmark repository is public and re-runnable, but the write-up appears on Monid's own site, so treat it as a vendor-cited result rather than a neutral review.

## Running both at once

Both are remote MCP servers, so one agent can hold two connections and route by task. A workable split is treg for SEO and SERP data, ad libraries, people and company enrichment, and anything that touches your own ad or analytics accounts, with Monid for high-volume scraping, on-chain and DeFi data, and an agent inbox when the agent needs to send something rather than read something. The $1 credit on each side makes the experiment cheap, and neither charges a subscription for the privilege of testing.

## Which one to pick

- Reads or writes inside your own Google, Meta, TikTok, LinkedIn, Slack or YouTube accounts → treg
- Your team's provider keys should be used first and never metered → treg
- A 0% markup promise you can point to in the terms, plus per-member roles and daily call caps → treg
- Self-hosting the catalog for an internal team → treg, with the licensing caveat above
- The agent needs its own inbox or phone number → Monid
- Per-run USDC payment with no balance held → Monid
- You don't want to grant OAuth access to your accounts at all → Monid
- Run-level health signals, stoppable runs and a dispute path → Monid

Before you top up either balance, confirm four things on the live pages: the catalog count for the specific tool you need, the minimum top-up on the page you're actually buying from, whether treg's x402 support is live (its own pages disagreed in November 2026, one saying card only and another describing stablecoin payments for agents), and whether the terms permit the way you plan to use it.

👉 [Compare treg's live per-tool prices before you commit a balance](https://go.treg.to/frvps)
