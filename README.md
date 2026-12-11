# Is Windsor.ai worth it? What the $19 plan really covers, what counts as a data source, and how it compares with Supermetrics

Windsor.ai is worth paying for if your marketing data sits in four or more platforms and someone rebuilds the same report every week. It is a bad buy if you report on one or two sources, or if you need marketing numbers sitting next to finance data in the same warehouse. Pricing starts at **$19/month billed yearly** ($23 month to month) for three data sources, and the whole plan ladder is built around how many platforms you connect, not how many people log in.

The rest of this page is about which plan your stack lands on, what the annual commitment actually costs, and where the tool stops being the right answer.

> Most small teams belong on Basic. Count your platforms before you pay: three is the cap, and the fourth pushes you to Standard at **$99/month billed yearly**. Meta alone can use up all three slots.
>
> 👉 [Check the current Windsor.ai plans and prices](https://windsor.ai/?fpr=li-353182)

## What Windsor.ai does, in one paragraph

It is a no-code connector layer. You authorize a marketing platform, pick the fields and date range, and Windsor pushes that table into Google Sheets, Excel, Looker Studio, Power BI, Tableau, BigQuery, Snowflake, Redshift, Databricks, PostgreSQL, MySQL or S3 on a schedule. It also exposes the same data to Claude, ChatGPT, Copilot, Gemini, Perplexity and Cursor through Windsor MCP.

The connector count is quoted as 350+ on the company's own pages; two 2026 reviews put it at 325+. Either way, every connector is available on every paid plan. What changes between tiers is how many you can switch on at once.

## All Windsor.ai plans and prices

Prices below were checked against the pricing page in November 2026 and cross-checked against a second review from October 2026. They match on every tier. Confirm on the site before you subscribe.

| Plan | Yearly billing | Monthly billing | Data sources | Accounts | Sign up |
| --- | --- | --- | --- | --- | --- |
| Free trial (30 days) | $0 | — | 10 | 15 | [Start the trial](https://windsor.ai/?fpr=li-353182) |
| Forever Free | $0 | — | 1 | 1 | [Open a free account](https://windsor.ai/?fpr=li-353182) |
| Basic | $19/mo | $23/mo | 3 | 75 | [Get Basic](https://windsor.ai/?fpr=li-353182) |
| Standard | $99/mo | $118/mo | 7 | 75 | [Get Standard](https://windsor.ai/?fpr=li-353182) |
| Plus | $249/mo | $299/mo | 10 | 200 | [Get Plus](https://windsor.ai/?fpr=li-353182) |
| Professional | $499/mo | $598/mo | 14 | 500 | [Get Professional](https://windsor.ai/?fpr=li-353182) |
| Enterprise | Quote | — | up to 200 | up to 50,000 | [Request an Enterprise quote](https://windsor.ai/?fpr=li-353182) |

Users are unlimited on every paid plan, so adding colleagues costs nothing. The parameters that actually separate the tiers:

- **Sync frequency:** daily on Basic; daily or hourly from Standard; every 15 minutes on Professional and Enterprise.
- **Destination tasks:** 5 on Basic, where each table counts as one task and a historical backfill counts as another. Unlimited from Standard up.
- **History:** the trial reaches back 30 days. Paid plans can backfill up to 10 years, according to a single October 2026 review.
- **SSO, white-labeling, custom connectors, dedicated account manager:** Enterprise only.
- **Row allowances:** monthly active row caps exist and overages are billed per million rows, with a lower overage rate on Standard. No public per-million price is listed, so budget for a conversation rather than a number.

## How many data sources do you actually have?

This is where most buyers get the plan wrong, because "data source" does not mean what people assume. The counting rules from Windsor's own documentation:

- One connector equals one source, no matter how many accounts, clients or reports use it.
- Ads and organic data come from different connectors. Facebook Ads and Facebook Pages are two sources. Instagram organic (posts, reels, followers) is a third. Instagram ads run through the Facebook Ads connector.
- A destination never counts. Sending Google Ads to both Claude and Looker Studio is still one source.
- Accounts are counted separately: each ad account, GA4 property, Search Console site, Facebook page, Instagram profile, Shopify store and Amazon marketplace is one. A Google Ads manager account is not one account; every client account you select inside it is. Each selected tab in a Google Sheets source is one account.

Three real setups, priced from the table above:

**A freelancer running Google Ads and Meta Ads.** Two sources, two accounts. Basic at $19/month yearly covers it, with 73 accounts and four destination tasks to spare. If the same person also reports Facebook page and Instagram organic performance, that is four sources, and the bill becomes $99/month.

**An agency with 20 clients under one Google Ads manager account, each client also on Facebook Ads and GA4.** Three sources and 60 accounts. Basic still fits, because the account cap is 75 and every MCC client account counts individually. The constraint here is destination tasks: five tables is not much if each client needs a separate sheet.

**A team advertising on Google, Meta, LinkedIn, TikTok and GA4.** Five sources, so Standard at $99/month. That tier holds up to seven sources, so Search Console and HubSpot can join without another jump. The eighth platform moves you to Plus at $249.

## Why the fourth platform costs $80 more per month

Basic to Standard is $19 to $99 on yearly billing, an $80 monthly increase, or **$960 more per year** ($228 versus $1,188). On monthly billing it is $23 to $118, a $95 gap and $1,140 across twelve months. Nothing about the feature set justifies that step: both tiers allow 75 accounts and both include every connector, every destination and Windsor MCP. The fourth source is the entire trigger.

Basic has two other ceilings that push people up. Five destination tasks means five tables, and a backfill counts against that number, so loading six BigQuery tables puts you on Standard regardless of source count. Daily refresh is fine for weekly client reporting and useless for intraday budget pacing.

The next cliff is the 76th account, not the eighth source. Basic and Standard share the same 75-account cap, so an agency with three platforms and 76 ad accounts jumps straight to Plus at $249/month. Account-heavy structures, not channel-heavy ones, are where budgets break.

Windsor does soften the landing: downgrades take effect immediately and unused time becomes account credit toward future invoices, not a cash refund.

## Free trial versus Forever Free

They are different products and the names hide it.

The **30-day trial** gives you 10 data sources, 15 accounts, 5 destination tasks and 30 days of history, with no credit card. That is enough to wire up your real accounts, build two or three reports and watch whether the numbers match what you see in the ad platforms.

After day 30, sources and accounts above the free limit are **paused, not deleted**, and you choose which ones stay active. The **Forever Free** plan is one source, one account, five destination tasks and no backfills for scheduled syncs. For a solo operator tracking a single Google Ads account, that is a genuinely usable free tier. For anyone else it is a holding pattern.

👉 [Run the 30-day trial on your own ad accounts](https://windsor.ai/?fpr=li-353182)

## What it does well, and where it stops

Strengths worth paying for:

- **AI access is not an upsell.** Windsor MCP ships on every plan, including the free tiers, and reaches Claude, ChatGPT, Copilot, Gemini, Perplexity and Cursor. At this price bracket that is unusual.
- **Attribution is built in.** Windsor started as an attribution tool, and the models include Markov rather than only last-touch, which most connectors at $19/month do not offer.
- **Unlimited users and unlimited connectors.** You are never charged per seat and never blocked from a connector because of your tier.

Where it is weaker:

- **Light data modelling.** Cross-account naming, currency normalization and custom metrics happen in your sheet, BI tool or warehouse, not inside Windsor. Plan for that work.
- **Thin on finance and operations sources.** It is a marketing connector, not a general ETL platform. If marketing spend needs to reconcile against accounting data in one pipeline, Fivetran or Airbyte are the architectural fit.
- **Sync speed and data accuracy are untested by third parties.** The most detailed 2026 review states plainly that it did not test accuracy or sync latency, and its scaling-cost score was the lowest of its five criteria. Treat the daily and hourly labels as vendor claims until your own trial confirms them.
- **Write access needs supervision.** Windsor says read and write actions are available on every plan, including pausing campaigns, adjusting budgets and pushing negative keywords in Google Ads, plus pause and budget changes on TikTok, LinkedIn and Microsoft Ads. A November 2026 review noted that Windsor's server-side instructions tell the AI to confirm intent before writing, while its Claude setup guide still suggests "Always allow." Grant write permissions deliberately, not by default.

## How it compares with Supermetrics, Funnel.io, Coupler.io and Whatagraph

| Tool | Starting price | Connectors | Free plan | Best fit |
| --- | --- | --- | --- | --- |
| Windsor.ai | $19/mo yearly | 350+ (325+ per some reviews) | Yes, 1 source forever | Low entry price, MCP, built-in attribution |
| Supermetrics | ~$39/mo, annual billing only | 150+ | Trial only | Deeper ad connectors and more mature add-ons |
| Funnel.io | $300/mo (other sources list custom enterprise pricing) | 500+ | No | Large advertisers needing storage and data normalization |
| Coupler.io | $24/mo | 400+ | Yes | Marketing plus finance and RevOps sources, all platforms on every paid tier |
| Whatagraph | $812/mo | 55+ | Trial only | Agencies shipping branded client reports instead of dashboards |

Against Supermetrics, Windsor is cheaper, bills monthly and does not charge per user, and it includes attribution. Supermetrics counters with a deeper marketing connector library and more mature add-ons, but annual billing only and a steeper price as you scale. Coupler.io is the one to check if your source list keeps growing, because its paid plans do not cap platforms.

## FAQ

**Can I get a refund on an annual plan?** No. Annual plans are not refunded or paused if you cancel mid-term, and the published terms state all sales are final, including prepaid monthly fees. Downgrades convert unused time into account credit rather than money back.

**Can the AI actually change my campaigns?** Windsor says yes on every plan, including budget and status changes and negative keywords in Google Ads. Review permissions before you connect a production account, and keep human confirmation on anything that spends money.

**Does the free plan include historical data?** Thirty days only, on both the trial and Forever Free. Backfills up to 10 years are a paid-plan feature.

**Do I need technical skills?** No coding, but you do need to understand sources, accounts, destinations and permissions. The Google Sheets path is authorize the source, open the Windsor extension, paste the API key, build a query, pull the data, set the refresh schedule.

**What is the actual difference from Supermetrics?** Price and billing flexibility favor Windsor; connector depth and add-on maturity favor Supermetrics. Count your sources first, then compare what each charges for that exact count.

## Which plan to buy

- One platform, solo reporting: Forever Free.
- Two or three platforms, no organic social: Basic at $19/month yearly, $23 monthly.
- Four to seven platforms, or more than five destination tables, or hourly refresh: Standard at $99/month yearly.
- More than 75 ad accounts, or up to 10 platforms: Plus at $249.
- 15-minute syncs across up to 14 platforms: Professional at $499.
- SSO, white-labeling or custom connectors: Enterprise, quote only.

Two things to do before you pay. First, run the 30-day trial against the exact accounts, destinations and tables you intend to fund, because that is the only way to check whether the connector behaves on your data. Second, decide on billing with the cancellation rules in view: yearly saves $48 on Basic, $228 on Standard, $600 on Plus and $1,188 on Professional, but that money does not come back if you stop using the tool in month four.

👉 [Compare the plans and start with the tier your source count justifies](https://windsor.ai/?fpr=li-353182)
